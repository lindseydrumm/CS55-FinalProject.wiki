# Diagram for Proposed Testing Enviroment
This diagram depicts a proposed Cloud computing environment for a small to medium organization which will be used to implement and test automation of security features through AWS Lambda

![Diagram showing AWS services](https://github.com/lindseydrumm/CS55-FinalProject/blob/master/cs55_finalporjdiagram.drawio.png)

# Deployment Plan
1. Setup the Virtual Private Cloud
- Create VPC and allocate CIDR block (e.g., 10.0.0.0/16)
- Divide this block into public and private subnets
- Create an Internet Gateway for the VPC and update route table
2. Deploy EC2 Instances
- Use AMIs to easily deploy instances into respective subnets
- Configure Security Groups and attach IAM roles to instances based on which traffic or S3 buckets they need access to

| **Instance/Resource**                       | **Inbound Rules**                                                                                                                                 | **Outbound Rules**                                                               | **Purpose/Notes**                                                                                                         |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Web Server EC2 (Public Subnet)**           | - HTTP (Port 80) from `0.0.0.0/0`<br>- HTTPS (Port 443) from `0.0.0.0/0`<br>- SSH (Port 22) from `<Trusted IP>/32`                            | - Allow All Traffic (`0.0.0.0/0`)                                                | Public-facing web server. SSH restricted to specific IP.                                                                  |
| **Engineering Dev EC2 (Private Subnet)**     | - Custom App Ports (e.g., 8080, 3000) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                    | - Allow All Traffic (`0.0.0.0/0`)                                                | Internal development server. Restrict inbound to internal VPC IPs.                                                        |
| **HR Records Mgmt EC2 (Private Subnet)**     | - DB Access (e.g., Port 5432, 3306) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                      | - Allow All Traffic (`0.0.0.0/0`)                                                | Manages sensitive HR data. Strict inbound rules with internal IP restrictions.                                             |
| **IT Management EC2 (Private Subnet)**       | - Management Tools Ports (e.g., 8080) from `10.0.0.0/16`<br>- SSH (Port 22) from `10.0.0.0/16`                                                    | - Allow All Traffic (`0.0.0.0/0`)                                                | IT management tasks. Limit access to specific internal IP ranges.                                                         |
| **Lambda Functions**                        | - No inbound rules                                                                                                                               | - Allow Specific Outbound Traffic to S3, DynamoDB, or other AWS services         | Used for monitoring, logging, and automated responses. Outbound access to necessary AWS services.                         |
| **S3 Buckets (HR Documents, General Backup)**| - N/A (S3 doesn’t use security groups)                                                                                                           | - N/A (Managed through bucket policies)                                          | Secure access through IAM roles and bucket policies. No direct security group association.                                 |


3. Configure S3 Buckets
- Create an bucket for HR documents and configure policies to restrict access to authorized users
- Create bucket for general backup purposes 

#### For Milestone 4
4. Set up Lambda Functions
- Create Lambda functions that monitor the EC2 instances, S3 bucket access logs, and network traffic
- Use Amazon CloudWatch to trigger Lambda functions based on specific events or thresholds
- Implement Lambda functions that automatically respond to security incidents, such as blocking IP addresses, quarantining compromised instances, or triggering alerts
