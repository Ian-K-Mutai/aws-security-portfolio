# Investigating AWS API Activity with CloudTrail Event History

*Trace a reversible EC2 tag change to the AWS session that made it, and learn what Event history can establish during an investigation.*

An EC2 tag changes outside an approved maintenance window. If the tag controls backup coverage, cost allocation or access, the change can have consequences even when the instance keeps running. The immediate questions are specific. Which AWS session made the request? Which resource did it target? Did the request succeed? Is there separate evidence that the resource reached the expected state?

This hands-on guide answers those questions in a hypothetical sandbox. You add a dedicated tag to an existing EC2 instance, find the resulting management event and verify the instance state separately. All lab outcomes below are expected outcomes.

## What the lab covers

CloudTrail Event history exposes the past 90 days of recorded management events in the selected AWS account and Region. AWS provides Event history without a separate CloudTrail charge or a trail configuration for this lookup. It does not show data events such as S3 object accesses. A missing search result can indicate a scope, timing or coverage issue. Treat it as a reason to check those boundaries before drawing a conclusion. [AWS CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

The lab develops three skills. You will correlate a controlled write with its audit record, distinguish role-session identity from human attribution, and use both a positive and a negative check to validate the investigation.

## Architecture and prerequisites

The lab role calls the EC2 management API. CloudTrail records the management event, and an investigator reads it through Event history. A separate EC2 read verifies current tag state. In a sandbox one operator can perform both tasks using authorised profiles. A production design can assign mutation and investigation to separate roles.

**Figure 1.** A lab role sends an EC2 management request. CloudTrail provides the historical record, while EC2 confirms current state.

``mermaid
flowchart LR
  accTitle: EC2 tag change and CloudTrail investigation paths
  accDescr: Inside a sandbox account and Region, a lab session writes an EC2 tag. CloudTrail records the management event. An investigator uses event history for audit evidence and EC2 DescribeInstances to confirm the current tag.
  subgraph scope["AWS sandbox account and selected Region"]
    operator["Authorised lab session"]
    ec2["Amazon EC2 management API"]
    history["CloudTrail Event history"]
    investigator["Authorised investigator"]
    operator -->|CreateTags write| ec2
    ec2 -.->|Management event recorded| history
    investigator -->|LookupEvents read| history
    investigator -->|DescribeInstances read| ec2
  end
``

Use a dedicated AWS sandbox, an existing disposable instance with no automation or policy dependency on the proposed tag, and a non-root identity using temporary credentials. Check that the instance has no existing `CloudTrailAuditLab` tag. Choose the instance’s Region and record it for Event history. An administrator can scope the lab role’s `ec2:CreateTags` and `ec2:DeleteTags` permissions to the specific instance and restrict permitted tag keys to `CloudTrailAuditLab`. Use an authorised reader for `ec2:DescribeInstances` and `cloudtrail:LookupEvents`. Console navigation may require additional read permissions. For the CLI route, configure AWS CLI v2 with named profiles for the lab operator and investigator. The commands use PowerShell.

This exercise creates no instance, trail or log destination. Existing EC2 or storage charges can still apply. If the sandbox has no suitable instance, arrange one separately before running the walkthrough. [CloudTrail pricing](https://aws.amazon.com/cloudtrail/pricing/)

## 1. Verify the account, Region and initial state

Confirm that the mutation and investigation profiles address the same sandbox account. The commands below use placeholders for profile names, Region and instance ID. Replace all four before proceeding. In the console, verify the active role, Region and instance in the session header and EC2 instance list.

```powershell
$labProfile = '<LAB_PROFILE>'
$investigatorProfile = '<INVESTIGATOR_PROFILE>'
$labRegion = '<AWS_REGION>'
$labInstance = '<LAB_INSTANCE_ID>'
$labTagKey = 'CloudTrailAuditLab'

aws sts get-caller-identity --profile $labProfile
aws sts get-caller-identity --profile $investigatorProfile
aws ec2 describe-instances --profile $investigatorProfile --region $labRegion --instance-ids $labInstance --query 'Reservations[].Instances[].{InstanceId:InstanceId,State:State.Name,MatchingTags:Tags[?Key==`CloudTrailAuditLab`]}' --output json
```

Expect exactly one target and no matching tag. Stop if the instance ID or account differs from the approved lab scope, if the query fails, or if the key already exists. Adding a tag with an existing key replaces its value. Record the baseline without exporting the full AWS inventory. [EC2 CreateTags CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-tags.html)

## 2. Generate a reversible management event

Record the UTC time just before the change. Use a unique value so that you can distinguish your request from tag changes made by another operator.

```powershell
$labStartUtc = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
$labTagValue = "audit-$([guid]::NewGuid().ToString('N').Substring(0,8))"

aws ec2 create-tags --profile $labProfile --region $labRegion --resources $labInstance --tags "Key=$labTagKey,Value=$labTagValue"
```

Or, in the EC2 console, select the target instance, open **Tags** → **Manage tags**, and add the lab key and your unique value. Perform the change via one route. Expect a successful API response and the exact key-value pair in the instance’s Tags view after refreshing. A successful CLI command may produce no output. Check the exit status before proceeding. If the request fails, capture the error internally and check the role, resource and tag-key conditions.

## 3. Find the event in CloudTrail

Open **CloudTrail** → **Event history** in the instance’s Region. Set a recent time range that includes your UTC start time. Choose **Event name** and enter `CreateTags`. Clear the console’s default `Read only = false` filter if it is still selected, then use the event name filter. Open a candidate event and match the instance ID and unique tag value in its request details.

The equivalent CLI lookup filters by event name and uses the start time to reduce unrelated results.

```powershell
aws cloudtrail lookup-events --profile $investigatorProfile --region $labRegion --start-time $labStartUtc --lookup-attributes AttributeKey=EventName,AttributeValue=CreateTags --output json
```

Expect a matching management event after it becomes available. If several records match the action name, use the embedded `CloudTrailEvent` JSON to confirm the target and value. The outer lookup response contains summary fields. Inspect the underlying record for investigation. [LookupEvents CLI reference](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/lookup-events.html)


## 4. Interpret the record and validate the result

Inspect `eventSource`, `eventName`, `awsRegion` and `eventTime`. Use `requestParameters` to match the specific instance and submitted tag. Note `eventID` as the reference for the record and check for an `errorCode` or `errorMessage` before classifying the request. CloudTrail fields depend on the event. A null response field alone does not establish failure.

Inspect `userIdentity.type` and the available identity fields. For an assumed role, compare the session ARN and `sessionContext.sessionIssuer` with the approved role. The issuer identifies the role, while the session relates to the credentials used for the request. To attribute the request to a person, correlate available session identity fields with authenticated session records from your identity provider or IAM Identity Center. An IP address can be shared or represent an intermediary. [CloudTrail event record fields](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) · [CloudTrail identity fields](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)

Use the following checks to avoid mistaking an unrelated action for your lab result.

| Check | Expected outcome |
| --- | --- |
| Matching record | The action, Region, time, target and unique tag value agree with the test. |
| Mismatched candidate | A different instance or tag value is excluded even if the action and role look familiar. If no unrelated row is present, compare the actual record against an intentionally different expected lab value. |
| Resource state | The exact key and value appear on the approved EC2 instance. A subsequent change could alter that state while the earlier event remains visible. |
| Cleanup | The tag is absent afterwards. A separate `DeleteTags` event can be found by action and confirmed against the same resource. |


## Troubleshooting

- **No event appears.** Confirm account, Region, time window and event name. Allow time for the record to become available, then refresh. Verify that the EC2 change actually succeeded.
- **Lookup is denied.** Confirm that you are using the investigator profile and that it has `cloudtrail:LookupEvents`. If the permission is present, check relevant session policies and organisational controls with the account owner.
- **The actor is an assumed role.** Check the issuer and session fields. Use federation records where available before assigning individual responsibility.
- **The event is present but the tag is missing.** Inspect the event result and check for a later tag modification or deletion. Use EC2 to verify current state.

## 5. Remove the lab tag

Delete only the lab key and value from the original sandbox instance. Confirm that the current value matches the one you created. If it has changed, pause and reconcile the difference with the lab owner. For the console route, open **Tags** → **Manage tags**, remove the matching lab row and save. For the CLI route, reuse the variables from Steps 1 and 2.

```powershell
aws ec2 delete-tags --profile $labProfile --region $labRegion --resources $labInstance --tags "Key=$labTagKey,Value=$labTagValue"
```

This is a scoped deletion of the matching tag. Confirm its absence using the same EC2 read as Step 1. Optionally repeat Step 3 with `EventName=DeleteTags` and record its event ID. Leave the instance and any existing audit configuration in place. [EC2 DeleteTags CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/delete-tags.html)

## Applying the method in production

Event history is a starting point for targeted, recent investigation. For organisation-wide review or retention beyond 90 days, design a multi-Region organisation trail with delivery to a restricted S3 log archive. Define who owns event collection, retention, access reviews and alerts. Select data-event categories based on the resources and threats that matter. Broader collection brings storage, analysis and potentially event charges. Restrict investigator access to the logs they need and test that events arrive in the central archive. Consider log file integrity validation where chain of custody matters. [Creating an organisation trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html) · [CloudTrail log file integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)

## Lessons learned

A useful investigation connects the request, the authenticated session and the independently verified resource state. Record where the evidence came from and what it covers. That discipline matters for a low-risk tag change and becomes critical when investigating a change that affects production access or resilience.

## References and further reading

- [CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [Logging EC2 API calls with CloudTrail](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitor-with-cloudtrail.html)
- [CloudTrail user identity element](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
