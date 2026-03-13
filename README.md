# github-action-setup-aws

A composite GitHub Action that assumes an AWS role via OIDC, configures AWS CLI credentials, installs the AWS CLI, and logs into Amazon ECR.

## Usage

```yaml
- uses: asaphe/github-action-setup-aws@v1
  id: aws
  with:
    aws_role_arn: ${{ secrets.AWS_ROLE_ARN }}
    aws_region: us-east-1

- run: echo "ECR Registry: ${{ steps.aws.outputs.registry }}"
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `aws_role_arn` | AWS Role ARN to assume via OIDC | Yes | - |
| `aws_region` | AWS region to use | Yes | `us-east-1` |
| `role_session_name` | STS session name | No | `gha-{run_id}-{job}` |

## Outputs

| Name | Description |
|------|-------------|
| `registry` | Amazon ECR registry URI |

## What It Does

1. Assumes the provided IAM role using OIDC federation (`aws-actions/configure-aws-credentials`)
2. Logs into Amazon ECR (`aws-actions/amazon-ecr-login`)
3. Installs the AWS CLI v2 (supports x86_64 and aarch64)

## License

Apache 2.0 - See [LICENSE](LICENSE) for details.
