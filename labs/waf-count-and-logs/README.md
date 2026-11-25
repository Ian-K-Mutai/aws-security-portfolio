# Tuning AWS WAF Rules with Count Mode and Request Logs

*A team needs proof that a rule matches intended requests before enforcing it.*

A team needs proof that a rule matches intended requests before enforcing it. Use a harmless custom header and a disposable application to compare Count with Block.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses AWS WAF, Application Load Balancer, CloudWatch Logs. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  C[Authorised lab client] -->|HTTPS| W[Regional web ACL on ALB]
  W -->|Allowed requests| A[Lab application]
  W -->|Request records| L[CloudWatch Logs]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use an isolated ALB-backed lab endpoint and AWS WAF permissions for that Region. Confirm an unmodified baseline request returns success. Use a dedicated regional web ACL, log group prefixed aws-waf-logs- and a short retention. AWS WAF rules, requests, ALB and log ingestion can incur charges.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Create the observation rule

Create a regional web ACL with default Allow. Add a byte match rule on single header x-portfolio-lab, exact string lab-observe and text transformation None. Set action Count and enable metrics. Associate only the lab ALB. Enable logging to the lab log group and redact sensitive request fields.

**Expected outcome** The match is observable while the application response can still succeed.

### 2. Establish matched and unmatched controls

Send ordinary HTTPS requests to the lab URL with and without the test header. In logs compare the matching non-terminating rule entry with requests containing no marker. Confirm the matched request reaches the application.

**Expected outcome** The marker request is counted and allowed, while the unmarked request is allowed without that match.

### 3. Validate enforcement

Change this rule action to Block, wait for propagation and repeat the same requests. Confirm the marked request is blocked and that the unmarked control still receives its baseline response.

**Expected outcome** The marker now terminates evaluation with Block. The control remains unaffected.

### 4. Assess rule evidence

Use web ACL logs to identify the rule and action for each case. Check sampled requests or metrics as secondary evidence. Record expected differences and keep user-agent and IP data private unless explicitly approved for release.

**Expected outcome** The decision to enforce is traceable to reproducible inputs and observed actions.

### CLI or configuration example

```text
curl -i https://<LAB_ALB_HOSTNAME>/
curl -i -H "x-portfolio-lab: lab-observe" https://<LAB_ALB_HOSTNAME>/
```

Send requests only to the approved lab hostname. Logging filters may omit requests and metrics may lag. If a response is blocked before it reaches the expected rule, review rule priority and other terminating rules.

## Security validation and troubleshooting

If both requests behave identically, check header spelling, rule priority, target attachment and action propagation. In Count mode the application’s response code may look unchanged. Confirm the non-terminating match from logs. If logs are absent, verify log destination permissions and logging filters.

Record the baseline response and vary only the harmless marker header. This isolates the rule’s decision from an application deployment or a change in route. In production use representative traffic and structured log retention before deciding which matches justify enforcement.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Disassociate the WAF ACL from the disposable ALB, remove lab logging configuration and delete the ACL and dedicated log group when retention permits. Remove the ALB only if separately approved as disposable.

## Production considerations and lessons learned

Roll out enforcement after an observation window that represents production traffic and check narrowly scoped exceptions for false positives. Treat AWS Shield and application-layer filtering as distinct controls. Assign rule ownership and define a tested rollback to monitoring if requests are misclassified.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html)
- [AWS WAF logging to CloudWatch Logs](https://docs.aws.amazon.com/waf/latest/developerguide/logging-cw-logs.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
