# Design Decisions – PayCart AWS 3-Tier Architecture

## 1. Architecture Model

The PayCart application follows a 3-tier architecture pattern to ensure scalability, separation of concerns, and improved security posture:

- Presentation Layer (Frontend)
- Application Layer (Backend API)
- Data Layer (Database)

This model allows independent scaling and security segmentation across layers.

---

## 2. VPC and Subnet Segmentation

A custom VPC was created with public and private subnets distributed across multiple Availability Zones.

### Public Subnets
Used for:
- Application Load Balancer (ALB)

Reason:
Only components that must receive internet traffic are placed in public subnets to reduce exposure.

### Private Subnets
Used for:
- Application servers (EC2)
- RDS database

Reason:
Sensitive resources are isolated from direct internet access to reduce attack surface.

---

## 3. Application Load Balancer (ALB)

The ALB is deployed in public subnets and forwards traffic to backend instances in private subnets.

Reason:
- Enables high availability
- Distributes traffic across multiple instances
- Provides a single public entry point
- Supports health checks for resilience

---

## 4. Multi-AZ Deployment Strategy

Resources are distributed across multiple Availability Zones.

Reason:
- Improves fault tolerance
- Prevents single point of failure
- Aligns with AWS high availability best practices

---

## 5. Database Design (RDS Multi-AZ)

Amazon RDS is configured with Multi-AZ enabled.

Reason:
- Automatic failover
- Improved availability
- Managed backups
- Reduced operational overhead

Database access is restricted via security groups to allow traffic only from the application layer.

---

## 6. Security Controls

### Security Groups
- Inbound traffic restricted to required ports only.
- Database access limited to backend security group.

### IAM
- Least privilege principle applied.
- No hardcoded credentials.
- Roles preferred over access keys.

### Secrets Management
- Database credentials stored securely (planned via AWS Secrets Manager).

---

## 7. Monitoring & Logging

CloudWatch will be used to:
- Monitor resource health
- Capture logs
- Support security auditing

---

## 8. Security Testing Objective

The environment is intentionally designed to allow structured penetration testing after deployment. Planned assessment areas include:

- Network exposure validation
- IAM misconfiguration analysis
- API security testing
- Cloud misconfiguration review
- Infrastructure hardening validation

---

## Project Status

Architecture design complete.
Infrastructure deployment and validation in progress.
Security testing phase pending.
