# PayCart – AWS 3-Tier Cloud Security Project

## Objective
Design, deploy, and perform structured penetration testing on a production-simulated AWS 3-tier architecture.

## Current Status
✔ Architecture Design Completed  
🚧 Terraform Infrastructure Deployment In Progress  
🔐 Security Testing Phase Upcoming  

## Architecture Overview
- VPC with Public and Private Subnets across multiple AZs
- Application Load Balancer
- EC2 (Application Layer)
- RDS (Multi-AZ)
- S3 + CloudFront
- IAM Least Privilege
- CloudWatch Monitoring

## Security Focus
The infrastructure is being intentionally designed for post-deployment penetration testing, including:
- Network misconfiguration analysis
- IAM policy review
- API security testing
- Cloud attack surface evaluation

## Tools Used
- Terraform
- AWS
- Node.js (Backend)
- React (Frontend)
- Docker
## Architecture Diagram

![PayCart Architecture](architecture/three-tier-architecture.png)
