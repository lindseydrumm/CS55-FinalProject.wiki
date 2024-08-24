# Log/Timeline of Events
The following page started as an outline of tasks, but became a record of our efforts as it was updated as we moved through the project and encountered difficulties and obstacles

## 1. Setup Log Collection
### Enable logging from all services
- Enable VPC Flow Logs

### ~~Centralize logs within CloudWatch logs for easy access and analysis~~
- Create IAM policy for publishing flow logs to Cloudwatch logs and then use it to create IAM role
- Relearned that our accounts cannot make roles so attempting to use existing role that has necessary permissions
- Learned that our accounts do not have the "Pass Roles" ability
- New strategy is to use a lambda function to create the VPC flow log
- A log flow group is created, but it does not log anything to CloudWatch. It seems to be an error with permissions

### Pivot to Storing Logs in an S3 Bucket
- Due to numerous issues and difficulties with IAM and not having neccessary permissions to create or pass roles from our accounts we changed our strategy to storing logs in an S3 bucket instead of Cloudwatch. This makes filtering logs and triggering Lambda functions from that a little more difficult, but at least it works

## 2. Process Logs
- Organize logs into groups
- Create filters to detect specific patterns or anomilies like failed login attempts or suspicious IPs

### Creating a Glue Crawler
- We decided to use AWS Glue in order to be able to translate the log data within the S3 bucket into a SQL Table we could parse with AWS Athena. However, we discovered that Glue would partition the actual file structure(the folders, and subfolders) instead of the data within the logs. The next approach we will take is to try to get the logs stored in the S3 bucket in plaintext so it is possible to analyze them.

- Maybe we went about this in the wrong way, but getting the logs in a parseable state seemed like a whole final project on its own, so we decided to move onto the Lambda function and come back to this if we had time

## 3. Analysis and Response
- Configure Cloudwatch to trigger a Lambda function when a new log fits the suspicious activity fiter
- Have Lambda analyze the log it receives
- If deemed suspicious, take VPC wide action and send out an alert via AWS SNS

## Example Workflow
Here’s an example of what a Lambda function might do:

    Event Trigger: CloudWatch triggers the Lambda function based on a metric filter (e.g., "Failed login attempt").

    Log Ingestion: The Lambda function retrieves the log data from CloudWatch.

    Analysis:
        Parse the log data to extract relevant information (e.g., IP address, username).
        Check if the IP address is on a known blacklist.
        Count the number of failed login attempts from the same IP within a specified period.

    Action:
        If the number of failed attempts exceeds a threshold, invoke another Lambda function to block the IP by updating the security group.
        Send an alert to the security team with the details of the event.

    Reporting: Store the findings in S3 for auditing and reporting.
