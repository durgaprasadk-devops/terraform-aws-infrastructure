# Terraform AWS Infrastructure

Sample Infrastructure as Code project by **Durga Prasad K** (DevOps Lead, Hyderabad).

## What this demonstrates

- AWS VPC with public/private subnets across Availability Zones
- EC2, S3, and IAM resources managed with Terraform
- Variables, outputs, and remote state (S3 + DynamoDB locking) patterns
- Tagging, naming conventions, and environment separation (dev/stage/prod)

## Usage

```bash
terraform init
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
```

> Sample/portfolio repository — review variables, CIDRs, and IAM policies before applying in a real AWS account.

## Author

- GitHub: https://github.com/durgaprasadk-devops
- LinkedIn: https://www.linkedin.com/in/durga-prasad-04406a20a
