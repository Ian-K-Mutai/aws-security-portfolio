# Investigating Security Group Drift with AWS Config and CloudTrail

*Correlate a policy evaluation with the API action that caused it.*

Correlate a policy evaluation with the API action that caused it. Use an unattached security group so the lab can exercise the rule without creating a reachable SSH service.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses AWS Config, AWS CloudTrail, Amazon EC2. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  O[Lab operator] -->|Rule change| S[Unattached security group]
  S -.->|Configuration item| C[AWS Config]
  C -->|Evaluation| R[restricted-ssh]
  O -.->|EC2 API event| T[CloudTrail Event history]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

A sandbox Region, an unattached lab security group, permission to authorise and revoke ingress on that group, CloudTrail Event history access and an AWS Config recorder that records AWS::EC2::SecurityGroup. Confirm Config recording and rule evaluation charges. Reuse approved Config infrastructure when present.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Set an explicit baseline

Create a uniquely named security group with no ingress and leave it unattached. In AWS Config verify the recorder is running and recording security groups. Add or identify the managed restricted-ssh rule (INCOMING_SSH_DISABLED), using the existing rule if it covers the sandbox group.

**Expected outcome** Config discovers the group and evaluates the baseline as compliant after recording.

### 2. Generate and observe drift

On the unattached group only, add an inbound TCP 22 rule with an IPv4 source of 0.0.0.0/0. Make no changes to attachments. Record the UTC time, security group ID and rule ID. In Config open the resource timeline and examine the recorded ingress and rule assessment.

**Expected outcome** The Config timeline shows the change and records non-compliance after evaluation.

### 3. Identify the management request

Open CloudTrail Event history in the same Region and search for AuthorizeSecurityGroupIngress. Match the group ID, port, source and timestamp, and inspect session identity. If needed clear the default filter before selecting the event name.

**Expected outcome** The request record establishes the AWS session and input, while Config establishes the recorded resource state.

### 4. Remediate and verify

Remove just the test ingress rule by its ID. Confirm the group has no ingress again. Look for RevokeSecurityGroupIngress in Event history, wait for the next Config evaluation and record the compliant state.

**Expected outcome** The negative and positive states are visible in the resource history and the distinct API events are traceable.

### CLI or configuration example

```text
aws ec2 revoke-security-group-ingress --region <REGION> --group-id <LAB_GROUP_ID> --security-group-rule-ids <LAB_RULE_ID>
```

This command deletes only the identified inbound rule. Verify both IDs and the open SSH rule before executing. Keep the group unattached throughout.

## Security validation and troubleshooting

If recording succeeds but the rule stays unevaluated, verify the recorder includes the resource type, confirm the rule scope and look at the evaluation time. If Event history shows several similar API calls, use the group ID and exact request fields to narrow the result.

Build a timeline using distinct timestamps for the API action, recorded resource state and compliance decision. Evaluation lag matters when communicating how long a configuration was open. In this lab the group remains unattached, so non-compliance demonstrates a policy violation without demonstrating reachable SSH.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

After retaining redacted evidence, delete the unattached lab group and the rule only if it was created solely for this lab. Keep shared recorders, rules and retention policies in place.

## Production considerations and lessons learned

Config evaluation is asynchronous and reflects rule scope and recorded resources. Automatic remediation needs ownership, an approved execution role and safeguards against repeated or incorrect changes. Plan for Region-specific coverage and centrally owned audit retention.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/config/latest/developerguide/restricted-ssh.html)
- [CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
