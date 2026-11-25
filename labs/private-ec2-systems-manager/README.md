# Managing Private EC2 Instances with AWS Systems Manager

*A support team needs a reliable way to verify private Linux instances without inbound administration ports.*

A support team needs a reliable way to verify private Linux instances without inbound administration ports. Register a node and demonstrate a narrow, read-only operation.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon EC2, AWS Systems Manager, AWS IAM, AWS PrivateLink. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  O[Lab operator] -->|SendCommand| S[Systems Manager]
  subgraph V[Private VPC]
    N[EC2 with SSM Agent] -->|Outbound HTTPS| E[SSM interface endpoints]
  end
  E --> S
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use a sandbox Linux EC2 instance with a current SSM Agent, a lab instance profile, VPC DNS and either approved egress to Systems Manager or the required interface endpoints. For the endpoint route allow HTTPS from the instance security group to endpoint interfaces and enable private DNS. Check the Region’s endpoint requirements for ssm, ssmmessages and any legacy dependencies. EC2 and endpoint hours may incur charges.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Give the managed instance an identity

Attach an approved instance profile granting Systems Manager managed-instance permissions. Apply a unique administration tag to the target. Restrict the separate operator to the approved Run Command document and the lab node or lab tag. Control who can change the targeting tag.

**Expected outcome** The EC2 workload identity can register. The operator has narrowly bounded command permissions.

### 2. Confirm private registration

Open Systems Manager → Fleet Manager or Managed nodes in the instance Region. Verify the target is online. Confirm the instance has no public IP and the security group has no inbound administration rule. Inspect endpoint DNS and HTTPS reachability if registration fails.

**Expected outcome** The SSM Agent is online without opening inbound SSH.

### 3. Run a harmless verification command

Choose Run Command → Run command, choose AWS-RunShellScript and explicitly select the approved lab instance. Enter printf 'ssm-lab-ok\\n' in the command field. Use a short timeout. Open the invocation output after it reaches a terminal status.

**Expected outcome** This invocation returns Success and the expected marker for the single lab instance.

### 4. Validate target scope

With the scoped role, verify an approved IAM simulation or policy review excludes an otherwise managed out-of-scope instance. If a second disposable node and explicit testing approval exist, submit the same harmless marker with that target and confirm the request is denied.

**Expected outcome** The in-scope operation succeeds and the out-of-scope path is excluded or denied. Record which negative validation method was used.

### CLI or configuration example

```text
aws ssm list-command-invocations --region <REGION> --command-id <LAB_COMMAND_ID> --details
```

Use the returned command ID from the Run Command detail view. Review invocation state and output for each target. Parent command Success can hide some target-level outcomes in a larger run.

## Security validation and troubleshooting

If the node is offline, verify agent service state, instance identity, Region, DNS resolution and outbound connectivity. For endpoints, check private DNS and the endpoint security group independently from the instance security group. In invocation history, distinguish an expired delivery from a shell command failure.

Keep command output and the role policy review as separate evidence. The marker demonstrates one execution on one node. It does not establish who can modify the selection tag or whether a different SSM document can run. Review those privileges explicitly.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Remove the lab tag and any dedicated test role or instance profile attachment. Delete dedicated endpoints or log groups only if provisioned for this lab and unused by other workloads.

## Production considerations and lessons learned

Run Command can execute with elevated OS privileges. Keep operator and node permissions separate. Approve documents, tightly control targeting tags, and decide where command output is stored and retained. Avoid placing secrets in command parameters or output.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-setting-up-ec2.html)
- [Run Command setup and targeting](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command-setting-up.html)
- [Systems Manager VPC endpoints](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
