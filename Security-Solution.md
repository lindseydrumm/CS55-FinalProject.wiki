# Implementation

We used Lambda to create functions that are periodically called by CloudWatch or are used for specific incidents.

## AWS Services
- Lambda: Executes the security monitoring and response logic.
- SNS: Sends security alerts to the designated topic.
- CloudWatch: Logs incidents and tracks metrics related to suspicious activity.
- EC2: Manages Network ACLs to block suspicious IP addresses.

## Functions

`lambda_handler`: extracts data from log and respond to suspicious IPs or login attempts if they are found
- `is_known_ip`: returns true if known, false if not
- `is_ip_suspicious`: gets location data for IP and returns true if it is from a high-risk country

`take_vpc_action`: calls functions to block the IP, send an alert to security team, and log the incident

- `block_ip_in_vpc`: adds a rule in ACL to block IP from all ports and protocols
- `alert_security_team`: sends an alert message through sns
- `log_incident`: logs incident with ip and timestamp

## Testing
### Manual Testing
We used Lambda's built-in testing option to simulate CloudWatch log events.

