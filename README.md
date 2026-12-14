![CI](https://github.com/tanayjdev/aws-automation/actions/workflows/basic-check.yml/badge.svg)

# AWS Automation Scripts

A collection of small Python and Boto3 exercises for AWS resource inventory, basic operational checks, S3 workflows, and website availability checks. These are learning utilities, not a production monitoring or remediation platform.

## Scripts

| Script | Purpose | Behaviour |
|---|---|---|
| `aws_report.py` | Reports EC2 instance IDs, states and types, plus S3 bucket names and creation dates. | Read-only AWS inventory |
| `ec2_list.py` | Lists EC2 instance IDs, states, types and launch times. | Read-only: EC2 inventory |
| `devops_monitor.py` | Summarizes running/stopped EC2 instances and S3 bucket count, then checks a fixed list of websites. | Read-only AWS inventory + HTTP checks |
| `health_checker.py` | Checks a fixed list of websites and reports status and response time. | HTTP requests; no AWS API calls |
| `cloudwatch_check.py` | Initializes a CloudWatch client and prints a connection message. | Client-initialization smoke check; does not yet retrieve metrics or alarms |
| `first_script.py` | Lists S3 buckets in the configured AWS credential context. | Read-only: S3 bucket listing |
| `s3_operations.py` | Attempts to create a bucket, generates a local test file, uploads it and lists objects. | Creates AWS resources and uploads an object |
| `s3_download.py` | Lists objects in the configured bucket and downloads them into `downloads/`. | Reads and downloads S3 objects |
| `s3_cleanup.py` | Deletes the objects returned by a listing call for its configured bucket. | **Destructive:** deletes S3 objects; does not delete the bucket |

## Requirements

- Python 3.10 or later.
- An AWS account for the AWS-backed scripts.
- AWS CLI credentials or an attached IAM role.
- Python packages `boto3` and `requests`.

## Setup

```bash
git clone https://github.com/tanayjdev/aws-automation.git
cd aws-automation

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install boto3 requests
```

Configure AWS credentials using an appropriate local profile or an attached IAM role. For local development, the AWS CLI credential setup can be checked with:

```bash
aws configure
aws sts get-caller-identity
```

Never commit access keys, secret keys, session tokens, or local `.env` files.

## Run the read-only checks

Run scripts individually:

```bash
python aws_report.py
python ec2_list.py
python devops_monitor.py
python health_checker.py
python cloudwatch_check.py
python first_script.py
```

Some EC2 and CloudWatch clients explicitly use `ap-south-1`. Review each script's region and AWS account before running it. S3 clients may use the configured default region.

## S3 workflow scripts — review before running

The S3 examples use the bucket name `tanay-devops-april-2026` and region `ap-south-1`. Bucket names are globally unique; change `BUCKET_NAME` in the scripts if the name is unavailable or unsuitable for your account.

```bash
python s3_operations.py
python s3_download.py
```

- `s3_operations.py` attempts to create the bucket, writes `test_file.txt` locally, uploads it as `my-first-upload.txt`, and lists the bucket objects.
- `s3_download.py` downloads the listed objects into the local `downloads/` directory.
- **Do not run `s3_cleanup.py` casually.** It deletes objects returned by its S3 listing call in the configured bucket. Verify the AWS account, region, bucket name and object list before running it. It does not delete the bucket itself.

The scripts need only the permissions relevant to the operations being run. Depending on the script, these may include `ec2:DescribeInstances`, `s3:ListAllMyBuckets`, `s3:CreateBucket`, `s3:ListBucket`, `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject`, and CloudWatch client access. Use least-privilege policies rather than broad administrator permissions.

## Notes and limitations

- These examples are account- and region-dependent; inspect hard-coded URLs, regions and bucket names before use.
- `cloudwatch_check.py` currently initializes a client but does not query metrics or alarms.
- Website checks use a small fixed URL list and simple HTTP status handling; they are not a full uptime-monitoring service.
- S3 cleanup is destructive. Review the target bucket and objects before execution.
- AWS operations may create billable resources or incur charges depending on the account and action.

## Author

**Tanay Jain**  
Cloud & DevOps Engineering

- GitHub: [@tanayjdev](https://github.com/tanayjdev)
- Portfolio: [folioV](https://www.foliov.com/u/tanayjain)
