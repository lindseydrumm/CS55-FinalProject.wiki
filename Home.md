# Table of Contents
- [Project Overview](https://github.com/lindseydrumm/CS55-FinalProject/wiki#project-overview)

- [Conclusion](https://github.com/lindseydrumm/CS55-FinalProject/wiki#conclusion)

- [Milestone 1](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-1)

- [Milestone 2](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-2)

- [Milestone 3](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-3)

- [Milestone 4](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-4)

- [References](https://github.com/lindseydrumm/CS55-FinalProject/wiki/References)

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
# Project Overview:

### **COSC 55 Final Project:**
Automated Security Monitoring and Response System Using AWS Lambda

### **Objective:**
To design and deploy an automated system that uses AWS Lambda to monitor, analyze, and respond to security incidents in real-time, specifically targeting suspicious network traffic within a cloud computing environment.

## **Scope:**

1. **Environment Setup:**
   - **Objective:** Create a sample cloud computing environment on AWS for a small organization.

<img src="https://github.com/lindseydrumm/CS55-FinalProject/blob/master/cs55_finalporjdiagram.drawio.png" height="512">

   - [Detailed Environment Setup Documentation](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Milestone-3#deploying-a-functional-cloud-environment)

2. ** Lambda Function Development**
   - Design and implement a Lambda function to handle security events triggered by CloudWatch

## **Example Scenario:**

1. **Event Trigger:**
   - **Source:** CloudWatch (for alerting based on log data patterns)
   - **Trigger:** Lambda function activation upon detection of suspicious activity (e.g., high volume of requests from an IP).

2. **Log Ingestion:**
   - **Action** Lambda function retrieves log data from CloudWatch based on the trigger event

3. **Analysis:**
   - **Parsing:** Extract key information from the logs, including IP address and userid
   - **Blacklist Check:** Verify if the IP address is listed on a known blacklist
   - **Geo-location Check:** Verify the location of IP addresses using an external API.
   - **Suspicious Activity Detection:** Analyze the number of requests from an IP address and check against predefined thresholds.
   - **Decision Making:** Determine if the IP address is deemed suspicious based on request volume and geographical location.

4. **Action:**
   - **IP Blocking:** If an IP address is flagged as suspicious, the Lambda function takes VPC-wide action by updating Network ACLs to block the IP.
   - **Alerting:** Send an alert to the security team via AWS SNS, detailing the suspicious activity.
   - **Logging:** Record the incident in CloudWatch for auditing and monitoring purposes.

5. **Reporting:**
   - **Incident Logging:** Store details of blocked IPs and security alerts for future reference and compliance.

## **Lambda Function Details:**

- **Functionality:**
  - **Inputs:** IP address, request count, user-agent, timestamp.
  - **Geo-location Check:** Uses an API to determine if the IP is from a high-risk country.
  - **Request Volume Check:** Compares request counts against a threshold to identify suspicious behavior.
  - **Actions Taken:**
    - **Block IP:** Update Network ACLs to block the IP address.
    - **Alert Security Team:** Publish an alert message to AWS SNS.
    - **Log Incident:** Record the incident in CloudWatch.
  - [Lambda Function Code and Implementation](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Security-Solution)

## **Testing and Validation:**

- **Test Cases:**
  - **Safe IP Address:** Verify that known safe IPs are not flagged.
  - **Suspicious IP Address:** Test with IPs from high-risk countries to ensure correct flagging and blocking.
  - **High Request Volume:** Simulate high request counts to test the threshold-based blocking mechanism.
  - [In-Depth Testing Documentation](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Strategy-for-Implementation-of-Security-Solution#testing-of-lambda-function)

## **Challenges and Resolutions:**

- **IAM Permissions:** Faced difficulties with creating and passing IAM roles. Pivoted to S3 bucket storage as a workaround.
- **Log Parsing:** Issues with AWS Glue’s handling of log file structures led to a focus on Lambda functionality first.
- For a more detailed account of the challenges faced refer to the project [logs/timeline](https://github.com/lindseydrumm/CS55-FinalProject/wiki/Strategy-for-Implementation-of-Security-Solution#logtimeline-of-events)

## **Benefits:**

- **Automated Security:** Reduces manual intervention by automating the detection and response to suspicious activities.
- **Real-time Response:** Provides immediate actions against potential threats, improving overall security posture.
- **Scalability:** The Lambda function can be easily expanded to include additional security checks and response actions.

## **Conclusion:**

In this project, we explored the use of AWS Lambda to automate security functions such as log processing and analysis. While our implementation encountered challenges, particularly with log storage and parsing in our test environment, we successfully demonstrated the functionality of our solution. This experience provided valuable insights into the complex interplay of various AWS services, highlighting their potential to create a secure cloud environment.

The primary obstacles we faced stemmed from insufficient IAM permissions, which limited our ability to create roles and prevented the planned setup of VPC flow logging to CloudWatch. To work around this, we attempted to store logs in an S3 bucket, which introduced the challenge of filtering and parsing the logs. We explored using AWS Glue to transform the logs into a SQL-compatible format, alongside AWS Athena to run queries on the data. However, we encountered an issue where Glue structured the S3 bucket files into a table based on their file paths rather than the log data itself. The effort to restructure the logs into plaintext for Glue crawling proved incredibly time-consuming, leading us to shift focus back to the Lambda function.

Despite these challenges, our Lambda function operated as expected. We believe that with the appropriate IAM permissions, we could have fully implemented our solution in the test environment. 

Overall, this project provided extensive exposure to various AWS services, taught us how to integrate them effectively, and offered a valuable opportunity to deepen our understanding of cybersecurity in the context of cloud computing.

For further details, refer to the linked documentation on specific implementation features and testing.
