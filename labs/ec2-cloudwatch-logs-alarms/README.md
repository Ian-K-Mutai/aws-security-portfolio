# Collecting EC2 Logs and Validating CloudWatch Alarms

*A private service needs searchable runtime logs and an alarm whose state transitions can be checked independently from the health of the workload..*

A private service needs searchable runtime logs and an alarm whose state transitions can be checked independently from the health of the workload.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon EC2, Amazon CloudWatch, AWS IAM. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  F[Private EC2 test log] --> G[CloudWatch agent]
  G -->|Log batches| L[CloudWatch Logs]
  E[EC2 CPUUtilization] -->|Metric evaluation| A[CloudWatch alarm]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use an existing sandbox Linux instance, authorised shell access, the CloudWatch agent package for its distribution, an instance role with approved publishing permissions, and HTTPS access to required services. Create a dedicated log group with short retention and use a dedicated alarm. Charges can include log ingestion/storage and alarms.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Set the log destination

Create a uniquely named log group in the same Region with retention, such as one day. Confirm role permissions to publish a stream to that group and confirm the instance can reach CloudWatch Logs. On the instance create a readable test log file at /var/log/portfolio-lab.log.

**Expected outcome** The destination exists before the agent starts and publishing is scoped to the lab.

### 2. Configure and start the agent

Install the distribution-appropriate CloudWatch agent package. Save the sample JSON locally and use amazon-cloudwatch-agent-ctl with -a fetch-config -m ec2 -c file:/path/to/lab.json -s. Append a unique neutral line to the log after startup.

**Expected outcome** An agent stream named after the instance ID contains the unique marker.

### 3. Create the alarm

In CloudWatch choose Alarms → Create alarm, select AWS/EC2 CPUUtilization for the exact InstanceId and set a clear test threshold using a period compatible with your monitoring setting. Use no alarm actions. Choose the treatment of missing data explicitly and record it.

**Expected outcome** The alarm targets the expected metric and has no production side effects.

### 4. Validate independently

Find the exact log marker with Logs Insights or the stream view. Check a deliberately different marker does not match the selected interval. Use SetAlarmState on this lab alarm once to verify state history, then inspect the recorded reason before metric evaluation replaces the temporary state.

**Expected outcome** The log query identifies the ingested marker and state history identifies the manual alarm test, separate from normal metric evaluation.

### CLI or configuration example

```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [{
          "file_path": "/var/log/portfolio-lab.log",
          "log_group_name": "<LAB_LOG_GROUP>",
          "log_stream_name": "{instance_id}"
        }]
      }
    }
  }
}
```

Replace the log group placeholder before starting the agent. If the marker is missing, check the agent status and log file, AWS Region, file permissions and publishing policy. Manual alarm state change tests history and any configured actions, not the CPU threshold evaluation.

## Security validation and troubleshooting

If the agent appears healthy but the stream is empty, append a fresh line to the configured file and verify the running agent loaded the intended JSON. An alarm showing INSUFFICIENT_DATA may be using the wrong dimension, an unsupported period for the monitoring frequency, or an interval before metric availability.

Label the forced alarm transition as an operational wiring check. To validate a real threshold, observe representative metric changes and confirm that the transition follows the configured evaluation window. This is a follow-up exercise because it requires an approved workload profile.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Remove the dedicated alarm and log group after evidence review. Stop or restore the agent configuration if this was its only lab purpose. Preserve unrelated agent inputs on shared instances.

## Production considerations and lessons learned

Separate application log ingestion from metric evaluation. Choose retention and access controls for content sensitivity. For production alarms, confirm the metric signal independently, wire an authorised notification destination and assign alert ownership.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [CloudWatch agent configuration file](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [Set alarm state](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html)
- [Companion Medium article on agent installation](https://medium.com/@mutaiiankorir/installing-the-amazon-cloudwatch-unified-agent-on-ec2-a-step-by-step-guide-74fd928e68cc)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
