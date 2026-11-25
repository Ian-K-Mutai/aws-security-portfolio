# Reviewing IAM Credentials and Last Accessed Data Without Breaking Workloads

*Use credential inventory, access telemetry and workload evidence to reduce unnecessary AWS permissions with a defensible rollback plan.*

An IAM review can uncover an active key with no recent use and a role with permissions for services that rarely appear in the logs. Both findings deserve attention. They also carry different risks. The key could belong to a retired integration or a recovery process that runs once a year. The role could hold broad permissions that expand the impact of a compromised session, or valid permissions for an emergency operation that the team has never had to invoke.

AWS gives reviewers two useful starting points. The IAM credential report describes the state of account credentials. IAM last accessed information describes observed attempts within the scope and coverage of its reports. The decision to retire a credential or narrow a policy depends on a third input, the workload’s requirements and the evidence that backs them up.

## Start with the decision you need to make

A credential review asks whether a means of authentication should still exist. A permissions review asks which actions an authenticated principal needs, on which resources and under what conditions. Some findings involve both. Migrating a service from an IAM user’s long-lived key to an IAM role changes its authentication path and usually changes how the team grants access.

| Evidence | Use it to answer | Check before acting |
| --- | --- | --- |
| IAM credential report | Which IAM users have an enabled password, active access keys or MFA recorded? | Report generation time, credential inventory gaps and documented owner |
| IAM last accessed information | When was an in-scope service or supported management action last attempted? | Tracking coverage, relevant policy types, success or denial and rare workflows |
| CloudTrail records | Which captured request used which principal or session, and what result did it report? | Account, Region, retention, event selectors and attribution limits |
| Workload design and runbooks | Which actions must succeed for normal and exceptional operation? | Deployments, rotation, rollback, recovery, cross-account dependencies and owner sign-off |

## What the credential report can establish

An account’s IAM credential report is a CSV for IAM users and the account root user. It provides flags and timestamps for attributes such as password state, MFA and access keys. Review the report’s generation time before drawing conclusions. AWS can return a report generated within the previous four hours. For automated collection, the permissions to generate and retrieve the report are `iam:GenerateCredentialReport` and `iam:GetCredentialReport`. Place the report in a restricted location because principal names, account identifiers and security configuration can be sensitive even without secret keys. [AWS credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)

A user with `password_enabled` set to true and `mfa_active` set to false is a candidate for investigation. Establish whether the password is needed, whether the identity is exempt under a documented procedure, and what compensating controls apply. Address the finding according to how the user actually signs in. A change to an IAM user’s password or MFA does not govern a separate IAM Identity Center session.

For access keys, read status and last-use fields together. A report value such as `N/A` or `no_information` is field-specific. It can reflect an absent credential, no observed use or missing tracked history, depending on the column. A blank or stale timestamp alone cannot determine whether a pipeline, vendor integration or recovery script still references the key. Verify ownership, compare available usage records and confirm where the credential is stored. The report omits service-specific credentials and is not an inventory of role sessions or federated users. Use the relevant IAM APIs and identity-provider records for those gaps. [AWS credential report format](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)

Review the root row as a separate governance control. In an organisation that centrally manages root access, account design determines the expected credential state. Compare the report with the root access model and approved recovery process. Operate the review using a delegated identity with appropriate permissions. [Centralised root access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)

## What last accessed information measures

IAM reports the most recent observed attempt to access in-scope AWS services and supported management actions. Service-level information can include denied requests, so a recent entry is a prompt to investigate what happened. Inspect available CloudTrail records for the API name, request context and any error. CloudTrail’s usefulness for this comparison depends on what was captured and retained. [IAM last accessed information](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html)

In the IAM console, open the user or role under review and select **Last Accessed**. Record whether each relevant entry has a date, shows no access in the tracking period or lacks action-level information. Keep those outcomes distinct in the review record so another engineer can reproduce the decision. [View last accessed information for IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed-view-data.html)

Coverage differs by service, action and Region. AWS documents service tracking of at least 400 days subject to regional coverage and says recent activity can take up to four hours to appear. Action-level reporting covers supported management actions. It excludes data-plane actions and `iam:PassRole`. A deployment role can therefore depend on actions that do not appear in that part of the report. For example, verify required role passing in deployment definitions and configuration. For S3 object operations, use the workload design and captured S3 data events where available. Event history alone only covers management events in its regional view. [IAM last accessed details](https://docs.aws.amazon.com/IAM/latest/APIReference/API_GenerateServiceLastAccessedDetails.html) · [CloudTrail S3 events](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html)

Policy scope matters as much as time coverage. The IAM report reflects services allowed by relevant identity-based policies. Resource policies, session policies, permissions boundaries and SCPs have separate roles in evaluation. An AWS Organizations last accessed report provides a different view based on services allowed by inherited SCPs. Review the relevant policy layers, including resource policies for cross-account access. Check for explicit denies and confirm that permissions needed by the workflow remain effective. [IAM last accessed information](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html) · [AWS policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

## A defensible review workflow

**1. Identify the principal and protect the evidence.** Record the AWS account, principal, credential type, workload or team owner and observation period. Look for identity reuse across pipelines or services. A shared principal amplifies the cost of a mistaken change because one adjustment can affect several workloads. Use a read-only review process where feasible and keep internal records out of public portfolio material.

**2. Compare the observation window with the workload calendar.** Include infrequent operations such as quarterly reporting, certificate renewal, image recovery and disaster recovery. A team can use a 90-day inactivity threshold to prioritise reviews, provided it treats the threshold as an organisational rule. Write down which Regions and event sources you checked and which scenarios remain unobserved.

**3. Resolve permissions to a concrete dependency.** Translate “used EC2” into the required operations, resource scope and conditions. Inspect infrastructure templates, pipeline definitions and runbooks for dependent actions. For broad policies shared across several workloads, identify other attachments and consider a dedicated role before narrowing a shared policy. IAM Access Analyzer policy generation can provide a starting policy from supported CloudTrail activity. Review its coverage gaps, including action-level data events and role passing. [IAM Access Analyzer policy generation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html)

**4. Test the intended behaviour.** Exercise a representative successful workflow with the proposed role in a non-production account. Include setup, deployment, ordinary operation and rollback. Add a negative test for an out-of-scope action or resource. The IAM policy simulator can support analysis, subject to its coverage limits. Compare the simulation with an authorised test of the actual environment and capture the outcome. [IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

**5. Roll out narrowly and document recovery.** Change one role or workload at a time where practical. Keep the previous approved policy definition available to the authorised recovery operator. For a planned credential retirement, switch consumers to the replacement identity and verify they are using it before deactivating the old key. Establish how long to keep the key inactive before deletion under your organisation’s policy. Define a rollback trigger and the person accountable for the decision. This workflow addresses planned clean-up. Suspected credential compromise belongs in the incident response process. [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

## Hypothetical scenario

A release team discovers an active IAM user key and a shared deployment role with a broad access policy. The key has an old last-use timestamp. IAM last accessed information shows recent EC2 activity for the role and no tracked activity for an access pattern the team believes it needs for recovery.

The team checks the source repositories and deployment system with the workload owner. It identifies two distinct dependencies. A release job already assumes the shared role, while a rarely used recovery job still reads the IAM user key. The normal deployment path offers little evidence about recovery because the two operations run under different identities.

The team can separate the changes. First it rehearses recovery with a dedicated temporary-credential role and confirms the authorised recovery path works. It then verifies that an unrelated resource is outside the recovery role’s scope. The credential retirement can proceed once the dependency is migrated and monitored. The shared deployment role receives its own review, including the resources the release job changes and any service roles it must pass. This approach gives each change its own owner, verification record and rollback decision.

## Common pitfalls and trade-offs

An aggressive inactivity threshold can reduce long-lived access quickly while increasing the chance of breaking infrequent or undocumented operations. A long observation window reduces some uncertainty but requires audit retention, investigation time and owner engagement. A reversible rollout limits operational impact, though it needs clearly documented responsibilities and a safe way to restore service without granting broader privileges than intended.

Avoid using last accessed data as the sole justification for replacing administrator access with a different broad policy. Determine what the workload needs and validate the smallest practical policy. For a multi-account estate, delegate collection, standardise the review record and make teams accountable for their own dependencies. A central dashboard can identify owners and overdue reviews. The owner still needs to explain and test exceptional workflows.

## Key takeaways

- Credential status, access attempts and authorised business requirements answer different questions.
- Missing telemetry can come from collection scope, unsupported actions or an infrequent workflow. Treat each possibility explicitly.
- Validate expected access and denied access before rolling out a narrower policy. Retain a controlled recovery path.

## Final thoughts

Least privilege is an operational decision with evidence, an owner and a testable outcome. The review is complete when the team can explain why the remaining access is needed, show that essential workflows still function and respond if an assumption turns out to be wrong.

## References and further reading

- [AWS IAM credential reports](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)
- [Refine permissions using last accessed information](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM policy evaluation testing](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
