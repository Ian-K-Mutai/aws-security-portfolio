# Building Reliable S3 Event Workflows with SQS and EventBridge

*An ingestion team needs observable delivery of object-creation events while keeping consumers idempotent.*

An ingestion team needs observable delivery of object-creation events while keeping consumers idempotent. Compare a direct notification and an EventBridge route using separate queues.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon S3, Amazon SQS, Amazon EventBridge. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  S[S3 sandbox bucket] -->|Direct notification| D[Standard SQS queue]
  S -->|EventBridge delivery| B[Default event bus]
  B -->|Filtered rule target| Q[Separate SQS queue]
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use a new private sandbox bucket, two standard SQS queues and the default EventBridge bus in one Region. Use a lab identity scoped to these resources. Use SQS-managed encryption for the example so a customer KMS policy is not a dependency. Budget for S3 requests, queue requests and any applicable EventBridge usage.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Prepare both queue policies

Allow s3.amazonaws.com to call sqs:SendMessage on the direct queue only, using ArnEquals on aws:SourceArn for the bucket and StringEquals on aws:SourceAccount for its owner. On the EventBridge queue allow events.amazonaws.com to send only for the new rule ARN via aws:SourceArn. Keep receive access restricted to the lab consumer.

**Expected outcome** The publishers have narrowly scoped access and the queues remain separate.

### 2. Configure the direct notification

In S3 bucket Properties add an Object creation notification for prefix direct/. Choose the direct queue ARN. Inspect the queue for the initial S3 test message and distinguish it from later object events.

**Expected outcome** The destination validates and the test message differs from an object-created message.

### 3. Create and scope the EventBridge route

Enable EventBridge delivery in S3, then create a rule on the default bus. Match source aws.s3, detail-type Object Created, detail.bucket.name for the lab bucket and a prefix match for detail.object.key of bus/. Set the second SQS queue as target. Confirm its queue policy and allow time for S3 delivery configuration to take effect.

**Expected outcome** Only matching bus/ object-created events are routed by the rule.

### 4. Verify delivery and filtering

Upload one harmless file under each prefix and a third under ignored/. Poll both queues. Match event IDs or object keys and examine the different message shapes. Avoid repeated polling that obscures visibility timeouts. Record the unmatched prefix test and the time window.

**Expected outcome** The direct and bus uploads appear on their intended queues. The ignored upload produces no matching delivery to either lab queue during the observation window.

### CLI or configuration example

```text
aws s3 cp ./lab.txt s3://<LAB_BUCKET>/direct/lab.txt
aws s3 cp ./lab.txt s3://<LAB_BUCKET>/bus/lab.txt
aws s3 cp ./lab.txt s3://<LAB_BUCKET>/ignored/lab.txt
```

Use a harmless text file. Compare event structure and key encoding before standardising a consumer schema. Deduplicate using a stable event identity appropriate to the operation and object, and account for retries and ordering limits.

## Security validation and troubleshooting

If S3 rejects the destination, inspect the destination ARN, Region and queue policy. If the rule is matching but SQS stays empty, check the rule target permission and any queue encryption requirements. Review the queue’s message visibility before attributing an absent message to delivery failure.

Store the direct and EventBridge payload structures as separate contract examples. A consumer that supports both must normalise them before applying a shared idempotency rule. Compare object key and metadata using the fields appropriate to each payload.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Disable the bucket notifications and remove the lab rule and target. Delete dedicated queues and the three test objects after retaining approved evidence. Remove the dedicated bucket only if empty and within cleanup scope.

## Production considerations and lessons learned

At-least-once delivery and possible reordering affect downstream processing. Set visibility timeout, retry policy, dead-letter handling and monitoring around the consumer. Do not use a short period with no result as proof of an indefinite delivery guarantee.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
- [Grant S3 notification destination permissions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html)
- [EventBridge event pattern operators](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern-operators.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
