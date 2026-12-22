# AWS Three-Tier Architecture using CloudFormation

## Project Overview

This project demonstrates the design and deployment of AWS infrastructure for a scalable and highly available web application using AWS CloudFormation.

The infrastructure is provisioned using YAML-based Infrastructure as Code (IaC) templates. It includes a custom VPC, public and private subnets, an Application Load Balancer, EC2 instances managed through an Auto Scaling Group, IAM roles, security groups, and CloudWatch monitoring.

The project focuses on infrastructure automation, network isolation, application availability, scalability, and monitoring.

## Architecture

### Infrastructure Architecture

```text
                       INTERNET
                           |
                           |
                    Internet Gateway
                           |
                    +-------------+
                    |     VPC     |
                    | 10.0.0.0/16 |
                    +-------------+
                           |
             +-------------+-------------+
             |                           |
       PUBLIC SUBNETS              PRIVATE SUBNET
             |                           |
       Application LB              EC2 Instances
             |                           |
        Target Group              Auto Scaling Group
             |                           |
             +-------------+-------------+
                           |
                      CloudWatch
                       Monitoring
```

### AWS Infrastructure Components

- **Amazon VPC:** Provides an isolated virtual network.
- **Public Subnets:** Host the internet-facing Application Load Balancer.
- **Private Subnet:** Hosts application EC2 instances.
- **Database Subnet:** Dedicated subnet for database-tier infrastructure.
- **Internet Gateway:** Provides internet connectivity to public resources.
- **Route Tables:** Control network traffic routing.
- **Network ACLs:** Provide subnet-level traffic filtering.
- **Application Load Balancer:** Distributes incoming HTTP traffic.
- **Amazon EC2:** Hosts the application.
- **Auto Scaling Group:** Maintains the desired number of EC2 instances.
- **Launch Template:** Defines EC2 instance configuration.
- **AWS IAM:** Manages permissions and EC2 roles.
- **Amazon CloudWatch:** Monitors infrastructure metrics through a custom dashboard.

## Technologies & AWS Services Used

| Technology | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure as Code |
| Amazon VPC | Network isolation |
| Amazon EC2 | Application hosting |
| Application Load Balancer | Traffic distribution |
| Auto Scaling | Instance scalability |
| AWS IAM | Access management |
| Security Groups | Instance-level security |
| Network ACLs | Subnet-level security |
| Amazon CloudWatch | Infrastructure monitoring |
| YAML | CloudFormation templates |


## CloudFormation Templates

### 1. Network Template – network.yaml

Creates the networking infrastructure:

- VPC with CIDR block 10.0.0.0/16
- Two public subnets
- One private application subnet
- One database subnet
- Internet Gateway
- Public, private and database route tables
- Network ACLs
- Subnet associations
- CloudFormation exports for cross-stack resource references

### 2. Application Template – application.yaml

Creates the application infrastructure:

- IAM role and instance profile
- Application Load Balancer security group
- Application EC2 security group
- Application Load Balancer
- Target group and listener
- EC2 launch template
- Auto Scaling Group
- Two desired EC2 instances in a private subnet
- Application deployment using EC2 User Data

### 3. Monitoring Template – monitoring.yaml

Creates a custom Amazon CloudWatch dashboard to monitor:

- EC2 CPU Utilization
- EC2 Network In
- EC2 Network Out
- ALB Request Count
- ALB Target Response Time
- Healthy Targets
- Unhealthy Targets

## Deployment Workflow

The infrastructure is organized into three CloudFormation stacks.

**Step 1: Deploy Network Infrastructure**

Deploy `network.yaml` to create the VPC, subnets, Internet Gateway, route tables, and Network ACLs.

**Step 2: Deploy Application Infrastructure**

Deploy `application.yaml` using the network stack exports to create the Application Load Balancer, EC2 instances, IAM resources, and Auto Scaling Group.

**Step 3: Deploy Monitoring Infrastructure**

Deploy `monitoring.yaml` using the application stack exports to create the CloudWatch monitoring dashboard.

## Key Features

- Infrastructure provisioning through AWS CloudFormation.
- Network segmentation using public and private subnets.
- Application access through an internet-facing load balancer.
- Private EC2 application instances.
- Automated instance provisioning using Launch Templates.
- Auto Scaling for application availability.
- IAM-based instance access management.
- Centralized infrastructure monitoring using CloudWatch.

## Learning Outcomes

Through this project, I gained practical experience in:

- AWS networking and VPC architecture.
- Infrastructure as Code using CloudFormation.
- EC2 provisioning and configuration.
- Load balancing and Auto Scaling.
- IAM roles and security groups.
- CloudWatch monitoring and metrics.
- Multi-stack CloudFormation deployment.

## Author

**Pravallika Kanagala**

B.Tech – Computer Science and Engineering

GitHub: [Pravallika-310](https://github.com/Pravallika-310)

LinkedIn: [Pravallika Kanagala](https://www.linkedin.com/in/pravallika-kanagala/)

---

*This project was developed as a hands-on AWS cloud infrastructure implementation using CloudFormation and related AWS services.*
