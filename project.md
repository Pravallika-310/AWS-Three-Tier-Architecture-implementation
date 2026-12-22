# Project Overview – AWS Three-Tier Architecture

## 1. Introduction

The AWS Three-Tier Architecture project focuses on designing and automating cloud infrastructure for a web application using Amazon Web Services (AWS).

The infrastructure is provisioned using AWS CloudFormation, which allows resources to be defined and deployed through YAML templates.

The architecture separates networking, application hosting, and database networking into different logical tiers to improve isolation, security, scalability, and manageability.

## 2. Project Objectives

- Design a custom AWS Virtual Private Cloud (VPC).
- Configure public and private subnets.
- Implement network isolation using route tables and Network ACLs.
- Deploy application servers in private subnets.
- Distribute incoming traffic using an Application Load Balancer.
- Configure EC2 Auto Scaling for application availability.
- Implement IAM roles for secure AWS resource access.
- Monitor infrastructure performance using Amazon CloudWatch.
- Automate infrastructure deployment using CloudFormation.

## 3. Architecture Design

The infrastructure consists of the following logical components:

### Network Tier

The network tier establishes the foundation of the architecture.

Components:
- Amazon VPC with CIDR block 10.0.0.0/16.
- Two public subnets.
- One private application subnet.
- One database subnet.
- Internet Gateway.
- Public, private, and database route tables.
- Network ACLs for subnet-level traffic control.

### Application Tier

The application tier hosts the web application.

Components:
- Amazon EC2 instances.
- Application Load Balancer.
- Target Group.
- Launch Template.
- Auto Scaling Group.
- IAM Role and Instance Profile.
- Security Groups.

The Application Load Balancer receives HTTP requests and forwards them to healthy application instances in the private subnet.

The Auto Scaling Group maintains two desired EC2 instances, with a minimum of two and a maximum of four instances.

### Database Network Tier

A dedicated database subnet and associated route table and Network ACL are configured to provide a separate network segment for future database infrastructure.

Note: An actual database service such as Amazon RDS is not provisioned in the current CloudFormation templates.

### Monitoring Tier

Amazon CloudWatch is used to monitor infrastructure performance.

The custom dashboard includes:
- EC2 CPU Utilization.
- EC2 Network In.
- EC2 Network Out.
- ALB Request Count.
- ALB Target Response Time.
- Healthy Target Count.
- Unhealthy Target Count.

## 4. Infrastructure as Code

AWS CloudFormation is used to automate infrastructure provisioning through three YAML templates.

| Template | Responsibility |
|---|---|
| network.yaml | VPC, subnets, route tables, Internet Gateway, Network ACLs |
| application.yaml | IAM, Security Groups, ALB, Target Group, EC2, Auto Scaling |
| monitoring.yaml | CloudWatch dashboard and monitoring metrics |

CloudFormation exports and imports are used to share resource information between the network, application, and monitoring stacks.

## 5. Application Traffic Flow

1. A user sends an HTTP request through the internet.
2. The request reaches the internet-facing Application Load Balancer.
3. The ALB forwards the request to its registered Target Group.
4. The Target Group routes traffic to a healthy EC2 application instance.
5. The application server processes the request and returns the response.
6. CloudWatch collects and displays supported infrastructure metrics.

## 6. Security Implementation

- Application EC2 instances are deployed in a private subnet.
- The ALB accepts HTTP traffic through its security group.
- Application EC2 security group allows HTTP traffic from the ALB security group.
- IAM roles provide instance-level AWS permissions.
- Network ACLs provide subnet-level traffic filtering.

## 7. Scalability and Availability

- Application Load Balancer distributes incoming requests.
- Auto Scaling Group maintains the desired application capacity.
- Launch Templates standardize EC2 instance configuration.
- Two public subnets in different Availability Zones support ALB deployment.

## 8. Expected Outcome

The project demonstrates automated AWS infrastructure provisioning, network segmentation, load balancing, application instance management, and centralized monitoring.

It provides practical experience in designing and managing cloud infrastructure using AWS services and Infrastructure as Code principles.

## 9. Skills Gained

- AWS Cloud Infrastructure
- AWS CloudFormation
- YAML
- Amazon VPC and Networking
- Amazon EC2
- Application Load Balancing
- Auto Scaling
- AWS IAM
- Security Groups and Network ACLs
- Amazon CloudWatch
- Infrastructure Automation

## 10. Conclusion

This project provided hands-on experience with AWS infrastructure design and automation. It demonstrates how multiple AWS services can be integrated using CloudFormation to provision and manage a scalable, network-isolated application environment.

---

**Project:** AWS Three-Tier Architecture

**Author:** Pravallika Kanagala

**Domain:** Cloud Computing / AWS