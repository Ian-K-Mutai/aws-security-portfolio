# Investigating Network Reachability with VPC Flow Logs and Athena

*You need to explain why a private application became unreachable.*

You need to explain why a private application became unreachable. Compare two controlled flows to the same lab network interface and use the result to guide a review of packet filtering.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon VPC, Amazon S3, AWS Glue Data Catalog, Amazon Athena. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  C[Lab client] -->|TCP probes| T[Target ENI]
  T -.->|Flow metadata| S[S3 flow log prefix]
  A[Athena workgroup] -->|Reads| S
  A -->|Writes results| R[S3 results prefix]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Two disposable private EC2 instances with an approved access method, a reachability path through the same VPC, a target security group you can edit, S3 destinations for logs and Athena results, and an Athena workgroup. Authorise the flow log publisher separately from the read and query role. Flow log ingestion, S3 and Athena scans can incur charges.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Establish two test paths

Start a harmless HTTP listener on port 8080 on the target. In its security group permit TCP 8080 from the client’s security group. Leave TCP 8081 unpermitted. Ensure the subnet ACLs are consistent with the baseline and record the target ENI and both private addresses.

**Expected outcome** The client can reach port 8080 and the comparison port has a deliberate filtering difference.

### 2. Capture both outcomes

In VPC → Network interfaces, select the target ENI and create a flow log for **All** traffic with Amazon S3 as the destination. Use the default record format and note the destination and time partition. From the approved client, request both ports once with a short timeout. Record UTC times and wait for delivery.

**Expected outcome** A benign request reaches the listener while the comparison attempt times out. A delivered S3 batch covers that time window.

### 3. Create the query surface

Use the VPC Flow Logs Athena integration or the documented Athena DDL for the exact default format and S3 layout selected. If using the VPC-generated CloudFormation integration, enable a bounded date range and inspect the template, execution permissions and named queries before deploying to the lab. Select the intended Glue database and confirm the results location in Athena.

**Expected outcome** The table previews valid interface, address, destination port, action and log status values.

### 4. Correlate the captured records

Filter by the actual partition, target ENI, client address and test ports. Compare the two directions separately. Use the integration’s accepted/rejected named queries if your generated column names differ from the example.

**Expected outcome** A logged ACCEPT record supports the allowed path and a REJECT record supports the filtered path. Record timestamps and row counts rather than relying on an assumed immediate result.

### CLI or configuration example

```text
curl --connect-timeout 3 http://<TARGET_PRIVATE_IP>:8080/
curl --connect-timeout 3 http://<TARGET_PRIVATE_IP>:8081/
```

Filter first by date, then by target ENI, source IP and destination port. Evaluate rows with log status OK. Missing or SKIPDATA records limit what you can conclude. An ACCEPT record establishes a network decision even when an application responds with an error.

## Security validation and troubleshooting

If Athena returns zero rows, first confirm an object exists under the expected S3 prefix. Then check the workgroup, Glue partition and date in UTC. If the blocked probe yields no matching REJECT record, verify where the traffic stopped. A client-side route or ACL failure can prevent the probe from reaching the target ENI.

Compare the time bucket and network interface first, then the source, destination and port. Record ACCEPT and REJECT as decisions observed at that interface. If the connectivity issue persists despite accepted flows, check the application listener, the response path and the relevant load-balancer or service logs.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Stop the lab listener, remove its source-scoped security group rule and delete the lab flow log. Remove only the lab table, named queries or integration stack and the approved temporary prefixes if retention permits.

## Production considerations and lessons learned

Flow logs record metadata. They cannot tell you which specific rule caused a rejection or reconstruct payloads. Delivery lag and skipped records affect investigations. In production, use date partitions, restricted log access and query limits to manage cost and exposure.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-athena.html)
- [Flow log records](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html)
- [Run predefined Athena queries](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-run-athena-query.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
