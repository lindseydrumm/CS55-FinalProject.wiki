# Implementation

We used Lambda to create functions that are periodically called by CloudWatch or are used for specific incidents.

## Functions

`handle_incident()`: responds to an incident of unauthorized access by sending an alert, revoking access, and modifying security groups

`

