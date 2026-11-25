# Delegating Amazon S3 Access with Access Points

*Two internal teams share a private dataset.*

Two internal teams share a private dataset. Confirm that a role using an access point can read its approved prefix while another prefix remains inaccessible.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon S3, AWS IAM. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  R[Team reader role] -->|GetObject with access point| A[S3 access point policy]
  A -->|Bucket delegation| B[Private S3 bucket]
  B --> P[Approved prefix]
  B --- X[Other prefix]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use a private sandbox bucket with Block Public Access, an access point in the same account and Region, two harmless objects and a dedicated test role. Use S3-managed encryption to isolate the permissions experiment. Select internet network origin for this authenticated lab or arrange the required VPC path for a VPC-only point. S3 requests and storage may incur charges.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Prepare both objects

Create data objects at team-a/sample.txt and team-b/sample.txt. Use the lab administrator to confirm both exist. Record account ID, Region, bucket and access point names as private variables.

**Expected outcome** Both objects exist before the reader role is tested.

### 2. Set the policy boundaries

Create the access point with Block Public Access. In the bucket policy delegate access point permissions for s3:GetObject on the bucket’s object ARN using the s3:DataAccessPointArn condition for the exact point ARN. In the access point policy name the test role explicitly and allow s3:GetObject on the access point ARN followed by /object/team-a/*. Provide the matching IAM identity permission for this role and avoid broader policies or direct bucket grants.

**Expected outcome** The policy permits the reader’s approved access point path while direct object reads have no separate grant.

### 3. Run the access checks

Use the access point alias as the bucket parameter with s3api get-object. Retrieve team-a/sample.txt. Repeat for the existing team-b/sample.txt and then use the underlying bucket name for the approved object as a separate direct-path test.

**Expected outcome** The approved object downloads. Both the other prefix and direct-path requests are denied with the scoped test role.

### 4. Review the result

Verify the calling account and role. If an S3 request fails, review access point, bucket and identity policies and any explicit denies, then check object existence using the separate admin session. In cross-account variations, re-evaluate both accounts’ authorisation.

**Expected outcome** The three outcomes are backed by known inputs and explicit policy paths.

### CLI or configuration example

```text
aws s3api get-object --region <REGION> --profile <TEAM_ROLE_PROFILE> --bucket <ACCESS_POINT_ALIAS> --key team-a/sample.txt ./team-a-sample.txt
aws s3api get-object --region <REGION> --profile <TEAM_ROLE_PROFILE> --bucket <ACCESS_POINT_ALIAS> --key team-b/sample.txt ./team-b-sample.txt
```

Replace the example profile and alias. Authorise object resources using the access point ARN form arn:aws:s3:<REGION>:<ACCOUNT>:accesspoint/<ACCESS_POINT>/object/team-a/*. A point alias is used for requests, while policies use ARNs.

## Security validation and troubleshooting

An AccessDenied can arise from either the access point or the underlying bucket. Check the exact object ARN for each policy, including the /object/ component of the access point ARN. If a baseline object might be missing, verify it as administrator before treating the error as evidence of policy enforcement.

The prefix separation test establishes that one access point route is scoped as planned. It cannot establish that another role lacks a grant through a different access point. Review other entry points and direct bucket permissions as a separate design check.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Remove the dedicated bucket policy statement and delete the lab access point. Remove only the two disposable objects, temporary local downloads and dedicated IAM permissions.

## Production considerations and lessons learned

CORS controls browser access to responses. It does not grant S3 permissions. Multi-Region Access Points introduce distinct replication, routing, failover and authorisation design requirements.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-points-policies.html)
- [Using S3 access points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-access-points.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
