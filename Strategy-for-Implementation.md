# Strategy for Implementation/Timeline

### 1. Setup Log Collection
### Enable logging from all services
- Enable VPC Flow Logs
### Centralize logs within CloudWatch logs for easy access and analysis
- ~~Create IAM policy for publishing flow logs to Cloudwatch logs and then use it to create IAM role~~ 
- ~~Relearned that our accounts cannot make roles so attempting to use existing role that has necessary permissions~~
- Learned that our accounts do not have the "Pass Roles" ability
- New strategy is to use a lambda function to create the VPC flow log
- A log flow group is created, but it does not log anything to CloudWatch. It seems to be an error with permissions


### 2. Process Logs
- Organize logs into groups
- Create filters to detect specific patterns or anomilies like failed login attempts or suspicious IPs

### 3. Analysis and Response
- Configure Cloudwatch to trigger a Lambda function when a new log fits the suspicious activity fiter
- Have Lambda send out alerts

## Example Workflow
Here’s a simplified example of what a Lambda function might do:

    Event Trigger: CloudWatch triggers the Lambda function based on a metric filter (e.g., "Failed login attempt").

    Log Ingestion: The Lambda function retrieves the log data from CloudWatch.

    Analysis:
        Parse the log data to extract relevant information (e.g., IP address, username).
        Check if the IP address is on a known blacklist.
        Count the number of failed login attempts from the same IP within a specified period.

    Action:
        If the number of failed attempts exceeds a threshold, invoke another Lambda function to block the IP by updating the security group.
        Send an alert to the security team with the details of the event.

    Reporting: Store the findings in DynamoDB or S3 for auditing and reporting.
