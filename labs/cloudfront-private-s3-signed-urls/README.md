# Protecting Private S3 Content with CloudFront Origin Access and Signed URLs

*A team distributes restricted documents to approved recipients.*

A team distributes restricted documents to approved recipients. Demonstrate separate controls for viewer authorisation and direct origin access.

This is a hypothetical sandbox lab. The outcomes describe how to validate the configuration when you run it. Lab evidence has yet to be collected.

## Learning objectives

- Configure the controls in the sequence below and identify which identity or resource makes each decision.
- Compare an approved path with an intentionally out-of-scope or non-matching control and trace the result to the relevant telemetry.
- Record the result and return the sandbox to its established baseline.

## Architecture overview

The lab uses Amazon CloudFront, Amazon S3, AWS IAM. The diagram identifies the trusted operator or client, the enforcement or collection point and the destination used to verify the result.

```mermaid
flowchart LR
  V[Viewer with signed URL] -->|HTTPS and signature| C[CloudFront trusted key group]
  C -->|OAC signed origin request| S[Private S3 REST origin]
  D[Direct anonymous request] -.->|Denied| S
```

*Figure 1. Illustrative architecture diagram showing the lab components and where the security decision is recorded.*

## Prerequisites and cost

Use one sandbox S3 bucket with Block Public Access, CloudFront distribution permissions and a local trusted signing environment. Use the S3 REST origin, not the website endpoint. Use a disposable signing key stored outside the public repository. CloudFront delivery, requests, S3 and logging can incur charges.

Use temporary credentials in the intended AWS account. Confirm the Region for each regional control, pin scope to dedicated lab resources and record the original state for cleanup. Substitute every placeholder before running a command.

## Implementation

### 1. Build the private origin

Upload a harmless file under protected/. In CloudFront create a distribution for the S3 REST origin with origin access control using signing behaviour Always. Grant the CloudFront service principal s3:GetObject scoped to the protected objects with AWS:SourceArn set to the exact distribution ARN. Keep the bucket private.

**Expected outcome** The distribution can retrieve the lab object through its service identity.

### 2. Constrain viewers

Generate a lab RSA 2048 key pair using a supported local tool and store the private key securely. Import only the public key into CloudFront, add it to a trusted key group and associate that key group with the matching cache behaviour under Restrict viewer access. Require HTTPS and wait for the change to deploy.

**Expected outcome** Requests matching the behaviour require a valid signature.

### 3. Issue a short-lived URL

Sign the exact distribution HTTPS URL with the private key and CloudFront public key ID. Use a short UTC expiry comfortably in the future. Treat the signed URL as sensitive during its validity.

**Expected outcome** The signed URL succeeds for the approved object during the validity period.

### 4. Validate both boundaries

Try the unsigned CloudFront URL, the direct S3 object URL, and the signed URL after expiry using fresh requests. Capture status codes and keep the signature query string out of public evidence.

**Expected outcome** Signed viewer access works during validity. Unsigned viewer access, direct anonymous S3 access and expired viewer requests are denied.

### CLI or configuration example

```text
aws cloudfront sign --url https://<DISTRIBUTION_DOMAIN>/protected/sample.txt --key-pair-id <PUBLIC_KEY_ID> --private-key file://<PRIVATE_KEY_PATH> --date-less-than <UTC_EXPIRY>
```

Use the public key ID, not the key-group ID. The private key never belongs in a repo. If signed requests fail, check path, clock, configured viewer behaviour and key group. If CloudFront reports an origin access error, check the bucket policy, distribution ARN and origin endpoint.

## Security validation and troubleshooting

If signed and unsigned URLs both work, inspect the behaviour that actually matched the path. If neither works, check distribution deployment status, matching key group and expiry first. Then check the origin policy. Keep the viewer and origin tests independent so an origin error is not mistaken for viewer authorisation.

Document which URL and request path each test exercised. Direct-origin denial is a separate control from restricted viewer access, and cached content still passes through the CloudFront viewer authorisation check.

Write down the expected and observed results side by side. Record the UTC interval and test identity or target, verify that your comparison uses the same scope, and repeat a check if propagation has obscured the outcome.

## Resource cleanup

Disable the lab distribution and wait for distribution deployment before deleting it. Then delete unused lab-only OAC, key group and public key if unreferenced. Delete the test object and destroy the dedicated local private key according to your key-handling procedure.

## Production considerations and lessons learned

A signed URL is a short-lived bearer capability for matching content. Model how authorisation is decided before issuing it. Limit duration, protect signing material, monitor access and avoid leaking query signatures to logs and analytics. Use signed cookies when the application needs access to multiple restricted objects.

The sandbox uses one operator-controlled baseline. Production needs a named owner for the policy and a separate path to review the evidence. Record the approval criteria, how evidence is retained and who can restore a known configuration.

## Evidence status

This is a reproducible lab procedure. Live execution and sanitised screenshots are pending.

## References and further reading

- [AWS implementation reference](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [CloudFront signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)
- [AWS CLI CloudFront sign](https://docs.aws.amazon.com/cli/latest/reference/cloudfront/sign.html)

*This article draws on my professional learning, technical research and understanding of AWS cloud security. AI-assisted editorial tools may have been used to refine the structure, clarity and presentation of my thoughts. Any illustrative scenarios or architectures are identified where applicable.*
