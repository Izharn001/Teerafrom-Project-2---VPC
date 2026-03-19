# Terraform Project 1 - EC2 Starter Lab

## Overview
This project provisions an AWS EC2 instance using Terraform, including a security group for SSH access. It demonstrates core Infrastructure as Code (IaC) concepts such as variables, outputs, and resource dependencies.

## Resources Created
- AWS VPC
- Public Subnet
- Internet Gateway
- Route Table & Association
- Security Group
- EC2 Instance

## Architecture
This project provisions a custom AWS network setup:

- A VPC (10.0.0.0/16)
- A public subnet (10.0.1.0/24)
- An Internet Gateway for outbound internet access
- A route table directing traffic (0.0.0.0/0 → IGW)
- A security group allowing SSH access
- An EC2 instance deployed within the public subnet

## Skills Practiced
- Provider configuration
- Variables and outputs
- Resource creation and dependency management
- Terraform workflow: init, plan, apply, destroy

## How to run
- terraform init
- terraform validate
- terraform plan
- terraform apply

To destroy resources:
- terraform destroy

## Challenges & Fixes

### Issue: Terraform validation error after renaming resource
- I changed the EC2 resource name from "web" to "myEC2"
- Did not update references in outputs.tf

### Fix:
- Updated output references to match new resource name:
  aws_instance.myEC2.public_ip

### Lesson Learned:
- Terraform references must match exactly
- Renaming resources requires updating all dependent references

### Issue: Security group and subnet in different VPCs
- EC2 failed to launch due to mismatch between subnet and security group

### Fix:
- Added vpc_id to security group:
  vpc_id = aws_vpc.main_vpc.id

### Lesson Learned:
- Security groups are tied to a specific VPC
- All resources must belong to the same network

## Improvements
- Add key pair for SSH access
- Refactor code into reusable modules
- Add private subnet and NAT Gateway
- Implement remote backend (S3 + DynamoDB)