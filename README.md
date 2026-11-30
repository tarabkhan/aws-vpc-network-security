# AWS VPC Network Architecture & Security

## Project Overview

This project demonstrates the design and configuration of a custom Amazon Virtual Private Cloud (VPC) using AWS networking and security services.

The objective was to understand cloud network architecture, public and private subnet segmentation, internet gateway configuration, route tables, and network-level security controls.

The project was implemented using the AWS Management Console in the Europe (Stockholm) region (`eu-north-1`).

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway (IGW)
- Route Tables
- Security Groups
- Network Access Control Lists (NACLs)

## Architecture

```text
                 AWS Cloud
                     |
          Cloud-Engineering-VPC
                10.0.0.0/16
                     |
          +----------+----------+
          |                     |
     Public Subnet         Private Subnet
      10.0.1.0/24           10.0.2.0/24
          |                     |
    Public Route Table    Private Route Table
          |                     |
    Internet Gateway       Local VPC Route
          |                     |
    Network ACL            Network ACL
          |                     |
    Security Group         Security Group
```

## Implementation Details

### 1. Create Custom VPC

Created a custom VPC with the following configuration:

| Configuration | Value |
|---|---|
| VPC Name | Cloud-Engineering-VPC |
| VPC ID | vpc-0cb324ec6e69bb69d |
| IPv4 CIDR | 10.0.0.0/16 |
| Region | eu-north-1 |
| Tenancy | Default |

### 2. Create Public and Private Subnets

Created two separate subnets within the custom VPC.

| Configuration | Public Subnet | Private Subnet |
|---|---|---|
| Name | Public-Subnet-1 | Private-Subnet-1 |
| IPv4 CIDR | 10.0.1.0/24 | 10.0.2.0/24 |
| Purpose | Public network segment | Private network segment |

### 3. Configure Internet Gateway

Created and attached an Internet Gateway to the custom VPC.

| Configuration | Value |
|---|---|
| Name | Cloud-Engineering-IGW |
| Internet Gateway ID | igw-071eb6e298962229d |
| Status | Attached |

### 4. Configure Route Tables

Created separate route tables for public and private subnet traffic.

**Public Route Table**

| Configuration | Value |
|---|---|
| Name | Public-Route-Table |
| Route Table ID | rtb-078037d87584d15c5 |
| Subnet Association | Public-Subnet-1 |
| Default Route | 0.0.0.0/0 → Internet Gateway |

**Private Route Table**

| Configuration | Value |
|---|---|
| Name | Private-Route-Table |
| Route Table ID | rtb-0f57dc5c64e9fb1c4 |
| Subnet Association | Private-Subnet-1 |
| Default Route | No internet route |
| Local Route | VPC local route |

### 5. Configure Security Group

Created a Security Group to understand instance-level network access control.

| Configuration | Value |
|---|---|
| Name | Cloud-VPC-Web-SG |
| Security Group ID | sg-0847b04bc3a142b28 |
| Inbound Rules | None |
| Outbound Rules | Default outbound rule |

No inbound access was permitted because the project did not require EC2 instances or publicly accessible services.

### 6. Configure Network ACL

Created a custom Network ACL to implement subnet-level traffic filtering.

| Configuration | Value |
|---|---|
| Name | Cloud-VPC-NACL |
| Network ACL ID | acl-04322705622dbd917 |
| Associated Subnets | Public-Subnet-1 and Private-Subnet-1 |

**Inbound Rules**

| Rule Number | Protocol | Source | Action |
|---|---|---|---|
| 100 | All Traffic | 10.0.0.0/16 | Allow |
| * | All Traffic | All other traffic | Implicit Deny |

**Outbound Rules**

| Rule Number | Protocol | Destination | Action |
|---|---|---|---|
| 100 | All Traffic | 10.0.0.0/16 | Allow |
| * | All Traffic | All other traffic | Implicit Deny |

The custom NACL permits internal VPC traffic while blocking other traffic by default.

## Screenshots

The following screenshots document the AWS configuration and implementation.

### 1. VPC Overview

![VPC Overview](screenshots/01-vpc-overview.png)

### 2. Public and Private Subnets

![Subnets](screenshots/02-subnets.png)

### 3. Internet Gateway

![Internet Gateway](screenshots/03-internet-gateway.png)

### 4. Route Tables

![Route Tables](screenshots/04-route-tables.png)

### 5. Security Group

![Security Group](screenshots/05-security-group.png)

### 6. Network ACL

![Network ACL](screenshots/06-network-acl.png)

## Security Considerations

- Implemented network segmentation using separate public and private subnets.
- Configured separate route tables for traffic management.
- Created a Security Group without inbound access.
- Applied subnet-level traffic filtering using a custom Network ACL.
- Restricted custom NACL rules to internal VPC traffic.
- Avoided unnecessary public access and additional infrastructure resources.

## Connectivity and Limitations

The public route table contains a default route to the Internet Gateway. However, the custom Network ACL permits only internal VPC traffic.

Consequently, external internet traffic is blocked by the custom NACL, and successful internet connectivity was not established or tested.

No EC2 instances, NAT Gateways, or Load Balancers were deployed as part of this project.

## Cost Considerations

The project focused on AWS VPC networking components without deploying additional compute or paid networking infrastructure.

No additional EC2 instances, NAT Gateways, or Load Balancers were created.

AWS billing and applicable account-specific charges should always be reviewed.

## Key Learning Outcomes

Through this project, I gained practical experience with:

- AWS VPC creation and configuration.
- IPv4 CIDR addressing and subnet planning.
- Public and private subnet architecture.
- Internet Gateway attachment and routing.
- Route table configuration and subnet associations.
- Security Group configuration.
- Network ACL rules and subnet-level security.
- Basic AWS cloud networking and infrastructure security.

## Future Scope

- Implement controlled internet connectivity.
- Explore Application Load Balancer architecture.
- Learn EC2 Auto Scaling.
- Integrate CloudWatch infrastructure monitoring.
- Explore additional AWS cloud security practices.

## Author

**Tarab Khan**

B.Tech Computer Science and Engineering

AWS Certified Cloud Practitioner