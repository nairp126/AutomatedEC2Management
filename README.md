# Automated EC2 Management

Early Python scripts for learning AWS automation with boto3.

**Status: closed learning project.** Last developed in May 2025. See `aws-commander` for the later tool.

## Scripts

- `IAMCreation.py`: creates an IAM role
- `EC2Creation.py`: launches an EC2 instance and adds a CPU alarm
- `S3 Storage Management.py`: creates and configures an S3 bucket
- `lambda deployment.py`: deploys `lambda_function.py`

## Known issue

`lambda_function.py` returns before its cleanup logic, so it never removes any instances. **If you remove that early return, it will terminate instances that have been stopped for more than 24 hours.**

## Before you use it

The scripts use region `ap-south-1`, create real AWS resources and may incur charges. They were not run for this summary.

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE). It excludes Anthropic, PBC, so it is not an OSI-approved open source license.
