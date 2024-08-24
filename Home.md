```
  ⠀⢀⣤⣤⣤⣤⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⣤⣤⣤⣄⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⢸⣿⣿⣿⣿⣿⣷⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣴⣾⣿⣿⣿⣿⣿⣿⣿⣿⣷⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠘⠉⠉⠙⣿⣿⣿⣷⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  ⠀⣰⣿⣿⣿⠟⠉⠀⠀⠀⠈⠙⠿⣿⣿⣷⡄⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⢸⣿⣿⣿⣧⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⢰⣿⣿⡿⠁⠀⠀⠀⠀⠀⠀⠀⠀⠙⣿⣿⣿⡀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⣼⣿⣿⣿⣿⣆⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⣿⣿⣿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⣿⣿⡇
⠀⠀⠀⠀⠀⣼⣿⣿⣿⣿⣿⣿⡀⠀⠀⠀⠀⠀⠀⠀ ⠀⢿⣿⣿⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠸⣿⣿⡇⠀⠀⠀⠀⠀
⠀⠀⠀⠀⣴⣿⣿⣿⠟⣿⣿⣿⣷⠀⠀⠀⠀⠀⠀⠀⣿⣿⣿⣿⣿⣿⣿⣿⡿⠋⠉⠉⠛⣿⣿⣿⣿⣿⣿⣿⣿⣷⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⣰⣿⣿⣿⡏⠀⠸⣿⣿⣿⣇⠀⠀⠀⠀⠀⠀⣿⣿⣿⣿⣿⣿⣿⣿⡇⠀⠀⠀⠀⣸⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀
⠀⠀⢠⣿⣿⣿⡟⠀⠀⠀⢻⣿⣿⣿⡆⠀⠀ ⠀⠀⣿⣿⣿⣿⣿⣿⣿⣿⣿⡶⠀⠀⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀
⠀⢠⣿⣿⣿⡿⠀⠀⠀⠀⠀⢿⣿⣿⣷⣤⡄⠀⠀ ⠀⠙⢿⣿⣿⣿⣿⣿⡏⠀⠀⠀⠀⢻⣿⣿⣿⣿⣿⡿⠃⠀⠀⠀⠀⠀
⢀⣾⣿⣿⣿⠁⠀⠀⠀⠀⠀⠈⠿⣿⣿⣿⡇⠀     ⠀⠈⠛⢿⣿⣿⣶⣶⣶⣶⣶⣾⣿⣿⠿⠛⠁⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀
```
Welcome to the Lindsey and Yan's CS55 Final Project wiki where we will be researching, designing and implementing a Cloud security solution!
# Table of Contents
- [Project Overview](https://github.com/lindseydrumm/CS55-FinalProject/wiki#project-overview)

- [Milestone 1](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-1)

- [Milestone 2](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-2)

- [Milestone 3](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-3)

- [Milestone 4](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-4)

- [References](https://github.com/lindseydrumm/CS55-FinalProject/wiki/References)

# Project Overview: Automated Security Monitoring and Response System Using AWS Lambda

### **COSC 55 Final Project:**
Automated Security Monitoring and Response System Using AWS Lambda

### **Objective:**
To design and deploy an automated system that uses AWS Lambda to monitor, analyze, and respond to security incidents in real-time, specifically targeting suspicious network traffic within a cloud computing environment.

### **Scope:**

1. **Environment Setup:**
   - **Objective:** Create a sample cloud computing environment on AWS for a small organization.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/cs55_finalporjdiagram.drawio.png" height="512">


2. **Log Processing:**
   - **Objective:** Organize and analyze logs to detect suspicious activities.
   - **Tasks:**
     - **Log Organization:** Group logs and create filters for patterns such as failed login attempts or suspicious IP addresses.
     - **AWS Glue Crawler:** Attempted to use AWS Glue to convert log data into a SQL table format for querying with Athena, but faced issues with log partitioning. Decided to focus on Lambda functionality first.
   - [Detailed Log Processing Documentation](#link-to-log-processing)

3. **Analysis and Response:**
   - **Objective:** Implement automated analysis and response to security threats.
   - **Tasks:**
     - **Lambda Function:** Configure CloudWatch to trigger a Lambda function upon detection of suspicious log data.
     - **Lambda Analysis:** Lambda function analyzes log data to determine if an IP address should be blocked based on request volume and geo-location.
   - [Detailed Analysis and Response Implementation](#link-to-analysis-response)
   - [Lambda Function Implementation Details](#link-to-lambda-function-details)

### **Workflow:**

1. **Event Trigger:**
   - **Source:** CloudWatch (for alerting based on log data patterns)
   - **Trigger:** Lambda function activation upon detection of suspicious activity (e.g., high volume of failed login attempts).

2. **Log Ingestion:**
   - **Method:** Logs are ingested and stored in an S3 bucket due to permissions issues with CloudWatch.
   - **Data Handling:** Lambda function retrieves and processes log data from the S3 bucket.

3. **Analysis:**
   - **Geo-location Check:** Verify the location of IP addresses using an external API.
   - **Suspicious Activity Detection:** Analyze the number of requests from an IP address and check against predefined thresholds.
   - **Decision Making:** Determine if the IP address is deemed suspicious based on request volume and geographical location.

4. **Action:**
   - **IP Blocking:** If an IP address is flagged as suspicious, the Lambda function takes VPC-wide action by updating Network ACLs to block the IP.
   - **Alerting:** Send an alert to the security team via AWS SNS, detailing the suspicious activity.
   - **Logging:** Record the incident in CloudWatch for auditing and monitoring purposes.

5. **Reporting:**
   - **Incident Logging:** Store details of blocked IPs and security alerts for future reference and compliance.

### **Lambda Function Details:**

- **Functionality:**
  - **Inputs:** IP address, request count, user-agent, timestamp.
  - **Geo-location Check:** Uses an API to determine if the IP is from a high-risk country.
  - **Request Volume Check:** Compares request counts against a threshold to identify suspicious behavior.
  - **Actions Taken:**
    - **Block IP:** Update Network ACLs to block the IP address.
    - **Alert Security Team:** Publish an alert message to AWS SNS.
    - **Log Incident:** Record the incident in CloudWatch.
  - [Lambda Function Code and Implementation](#link-to-lambda-function-code)

### **Testing and Validation:**

- **Test Cases:**
  - **Safe IP Address:** Verify that known safe IPs are not flagged.
  - **Suspicious IP Address:** Test with IPs from high-risk countries to ensure correct flagging and blocking.
  - **High Request Volume:** Simulate high request counts to test the threshold-based blocking mechanism.
  - [In-Depth Testing Documentation](#link-to-testing-details)

### **Challenges and Resolutions:**

- **IAM Permissions:** Faced difficulties with creating and passing IAM roles. Pivoted to S3 bucket storage as a workaround.
- **Log Parsing:** Issues with AWS Glue’s handling of log file structures led to a focus on Lambda functionality first.

### **Benefits:**

- **Automated Security:** Reduces manual intervention by automating the detection and response to suspicious activities.
- **Real-time Response:** Provides immediate actions against potential threats, improving overall security posture.
- **Scalability:** The Lambda function can be easily expanded to include additional security checks and response actions.

### **Conclusion:**

This project has successfully established an automated system for monitoring and responding to security threats using AWS Lambda. By addressing challenges with permissions and log handling, the system enhances the organization’s security capabilities and provides a scalable solution for future needs.

For further details, refer to the linked documentation on specific implementation features and testing.
