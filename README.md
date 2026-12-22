# Secure AWS VPC Architecture

## Project Overview
Designed and implemented a secure AWS Virtual Private Cloud (VPC) architecture using AWS networking and compute services.

## AWS Services Used
- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- Route Tables
- Security Groups
- AWS IAM
- Amazon EC2
- AWS Systems Manager (SSM)
- Amazon CloudWatch

## Architecture Components
- VPC CIDR: `10.0.0.0/16`
- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`
- Internet Gateway for public internet connectivity.
- Separate route tables for public and private subnets.
- Security Groups to control network traffic.
- EC2 instance deployed in the public subnet.
- IAM role with `AmazonSSMManagedInstanceCore` policy.
- Systems Manager Session Manager for secure instance access.
- CloudWatch metrics for infrastructure monitoring.

## Network Testing
Successfully tested:
- Internet connectivity using ping.
- HTTPS connectivity using curl.
- EC2 instance access through AWS Systems Manager.

## Monitoring
Monitored the following EC2 metrics using CloudWatch:
- CPUUtilization
- NetworkIn
- NetworkOut
- StatusCheckFailed

## Screenshots
Project implementation screenshots are available in the `screenshots/` directory.

## Learning Outcomes
- Understanding AWS VPC networking.
- Configuring public and private subnets.
- Managing network access using route tables and Security Groups.
- Attaching IAM roles to EC2 instances.
- Accessing EC2 through Systems Manager.
- Monitoring EC2 performance using CloudWatch.

## Project Status
Core implementation and testing completed.
