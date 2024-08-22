# Strategy for Implementation/Timeline

### 1. Setup Log Collection
- Enable logging form all services
- Centralize logs within CloudWatch logs for easy access and analysis

### 2. Process Logs
- Organize logs into groups
- Create filters to detect specific patterns or anomilies like failed login attempts or suspicious IPs

### 3. Analysis and Response
- Configure Cloudwatch to trigger a Lambda function when a new log fits the suspicious activity fiter
- Have Lambda send out alerts

