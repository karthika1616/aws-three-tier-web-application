# AWS Three-Tier Web Application Architecture

## 1. Project Overview

This project focuses on designing and implementing a three-tier web application architecture using Amazon Web Services (AWS). The objective was to understand how different cloud services work together to host a web application, manage application data, and control network access.

I built a web application hosted on Amazon EC2 and integrated it with an Amazon RDS database. The application allows visitors to submit information, which is stored in the database and retrieved for verification. I also worked on configuring the networking environment, security groups, and load balancing components to support the application architecture.

The project gave me practical experience in deploying cloud infrastructure, configuring AWS networking, connecting application and database tiers, and troubleshooting connectivity issues.

## 2. Project Objectives

- Design a three-tier web application architecture using AWS.
- Create and configure a Virtual Private Cloud (VPC).
- Understand public and private subnet configurations.
- Configure route tables and internet connectivity.
- Deploy an application on Amazon EC2.
- Configure Amazon RDS for database storage.
- Establish secure connectivity between EC2 and RDS.
- Configure application load balancing.
- Test application functionality and database operations.

## 3. AWS Architecture

The architecture diagram below represents the infrastructure implemented for this project.
[![AWS Three-Tier Architecture](AWS%20Three-Tier%20Architecture.png)](AWS%20Three-Tier%20Architecture.png)

**AWS Region:** Asia Pacific (Mumbai) – ap-south-1

## 4. Technologies and Services Used

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services |
| Networking | VPC, Subnets, Route Tables |
| Connectivity | Internet Gateway, NAT Gateway (if configured) |
| Compute | Amazon EC2 |
| Database | Amazon RDS, MySQL-compatible database |
| Load Balancing | Application Load Balancer |
| Security | IAM, Security Groups |
| Operating System | Linux |
| Application | PHP |
| Database Operations | SQL, MySQL Client |

## 5. Architecture Components

### Networking Layer

Created a dedicated VPC to provide an isolated networking environment for the application. Configured subnets and route tables to organize resources and control network traffic.

Configured internet connectivity using the appropriate gateway resources and established network access rules through security groups.

### Application Layer

Deployed the web application on an Amazon EC2 instance. Configured the application environment and installed the required software to run the PHP application.

The application handles visitor submissions and communicates with the database to store and retrieve information.

### Database Layer

Created an Amazon RDS database to manage application data.

Configured database connectivity and established communication between the EC2 application environment and RDS using the appropriate security group rules.

Created a database named `appdb` and a `visitors` table to store visitor information.

### Load Balancing

Configured the Application Load Balancer to manage incoming application traffic and distribute requests to registered application targets.

Verified the target health status as part of the load balancing configuration.

## 6. Implementation Process

### Step 1 – VPC Configuration

- Created a VPC in the Mumbai region.
- Configured public and private subnets.
- Created and associated route tables.
- Configured internet connectivity using gateway resources.

### Step 2 – Security Configuration

- Created security groups for the application and database resources.
- Configured inbound and outbound traffic rules.
- Allowed database connectivity from the application environment through the appropriate security group rules.

### Step 3 – EC2 Deployment

- Launched an EC2 instance.
- Configured the Linux environment.
- Installed the required application dependencies.
- Deployed the PHP web application.

### Step 4 – RDS Configuration

- Created an Amazon RDS database.
- Configured database connectivity and security.
- Retrieved the database endpoint.
- Verified database accessibility from the EC2 environment.

### Step 5 – Application and Database Integration

- Installed and verified the database client.
- Connected the EC2 instance to the RDS database.
- Created the `appdb` database and `visitors` table.
- Inserted sample visitor records.
- Retrieved records to verify successful database operations.
- Reconnected to confirm that the records persisted.

### Step 6 – Load Balancer Configuration

- Configured the Application Load Balancer.
- Set up the listener configuration.
- Registered application targets.
- Verified target health.

## 7. Application Testing and Verification

The application was tested to ensure that the web application and database could communicate successfully.

The following operations were verified:

- Successful access to the web application.
- Successful visitor information submission.
- Successful connection between EC2 and RDS.
- Successful creation of database tables.
- Successful insertion and retrieval of visitor records.
- Persistence of visitor records after reconnecting to the database.
- Load balancer target health verification.

## 8. Challenges and Troubleshooting

During implementation, I encountered database connectivity and authentication issues.

**Database Endpoint Configuration:** Initially, the database connection could not be established because the endpoint configuration needed correction. I retrieved the actual RDS endpoint and updated the application connection details.

**Database Authentication:** Encountered an access-denied error while connecting to the database. I checked the database credentials and connection configuration and continued testing until successful connectivity was established.

**Connectivity Verification:** Verified network access, database connectivity, and data retrieval from the EC2 environment to confirm that the application and database were communicating correctly.

## 9. Project Outcome

Successfully implemented and tested an AWS-hosted web application with database integration.

The project provided practical experience in cloud infrastructure deployment, VPC networking, EC2 configuration, RDS database management, security group configuration, application deployment, and load balancing.

It also strengthened my understanding of troubleshooting real-world cloud connectivity and application integration issues.

## 10. Skills Demonstrated

- AWS Cloud Infrastructure
- VPC and Subnet Configuration
- EC2 Instance Management
- Amazon RDS
- Security Groups and Networking
- Linux Administration
- PHP Application Deployment
- SQL and Database Connectivity
- Application Load Balancing
- Cloud Troubleshooting

## 11. Project Evidence

The following screenshots demonstrate the AWS infrastructure configuration, application deployment, database connectivity, and monitoring performed during this project.

### 11.1 AWS Networking

**VPC Configuration**

![VPC](screenshots/vpc.png)

**Subnets**

![Subnets](screenshots/subnets.png)

**Route Table**

![Route Table](screenshots/route-table.png)

**NAT Gateway**

![NAT Gateway](screenshots/nat-gateway.png)

### 11.2 Compute Infrastructure

**EC2 Instance**

![EC2 Instance](screenshots/ec2-instance.png)

**Running Services**

![Running Services](screenshots/terminal-running-services.png)

### 11.3 Database Configuration

**Amazon RDS Database**

![RDS Database](screenshots/rds-database.png)

**Visitor Records**

![Visitor Records](screenshots/visitor-records.png)

### 11.4 Application Deployment and Testing

**Web Application**

![Web Application](screenshots/web-application.png)

**Localhost Connectivity Test**

![Curl Localhost](screenshots/curl-localhost.png)

### 11.5 Monitoring

**Amazon CloudWatch**

![CloudWatch](screenshots/cloudwatch.png)

## 12. Conclusion

This project helped me understand how individual AWS services work together to build and operate a cloud-hosted web application. By implementing the infrastructure and testing the application-to-database connection, I gained practical exposure to AWS cloud operations and troubleshooting.

## 13. Resource Cleanup

AWS resources were deleted after project implementation and testing to avoid ongoing infrastructure charges.
