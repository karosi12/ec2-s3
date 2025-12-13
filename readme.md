## Provision EC2 and S3 Without Internet Access to the S3 Bucket


## About this infrastructure
This infrastructure creates an EC2 instance and a secure S3 bucket that is only accessible within the VPC using a VPC Endpoint. Access is restricted to the private subnet CIDR block.

## Technologies Used
- Terraform (Iac) to provision the infrastructure
- Core AWS resources: VPC, Subnet, EC2, S3, VPC Endpoint

## Requirements
- Create a terraform.tfvars file inside the infra directory with the sample data below:
```
secret_key            = "<AWS_SECRET_ACCESS_KEY>"
access_key            = "<AWS_ACCESS_KEY>"
region                = "<AWS_REGION>"
environment           = "dev"
cidr_block            = "10.0.0.0/16"
public_subnet_cidr    = "10.0.1.0/24"
private_subnet_cidr   = "10.0.2.0/24"
availability_zone     = "us-east-2a"
vpc_name              = "my-vpc"
instance_name         = "my-ec2-instance"
```

## Terraform command
- To Provision the resource use the following command
```
terraform init
terraform plan -out=vpc.tfplan         # Preview changes (dry-run)
terraform apply "vpc.tfplan"           # Apply changes (confirmation required)
terraform apply -auto-approve vpc.tfplan   # Apply without manual confirmation
```

## Troubleshooting
- Common fixes:
  - Re-run `terraform init -upgrade`
  - Refresh state: `terraform refresh`
  - Validate syntax: `terraform validate`
  - Format files: `terraform fmt -recursive`
  - 
![Diagram](./ec2-s3.drawio.png)

## Contact info
- For more clarification, you can reach me by email at <adekayor@gmail.com>