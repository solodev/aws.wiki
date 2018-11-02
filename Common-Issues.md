## Troubleshooting Overview

You may experiencing issues when launching Solodev within your AWS account. This can understandably be frustrating and the result of a number of issues ranging from user permission errors within a given AWS account or unavailable AWS services. If multiple stack attempts fail, please use these instructions to further troubleshoot and provide the Solodev team with as much insight into your issues as possible.

## CloudFormation Errors

If monitoring your stack creation through CloudFormation, you should be able to at what specific step the stack fails (EFS, RDS, EC2, etc). Make note of these types of errors for further troubleshooting.

<img width="75" src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/issues-cloudformation-errors.jpg" />

## Disabling Rollbacks

For more granular troubleshooting, when launching a stack you can disable rollbacks. For Pro & Enterprise versions, you will then be able to see specific issues in DevOps within AWS.

## Viewing Failure Logs via OpsWorks

<img width="75" src="https://raw.githubusercontent.com/solodev/AWS-Launch-Pad/master/pages/images/wiki/issues-opsworks-logs.jpg" />

***

## Instance Type is Not Supported in Availability Zone
The following message occurs when a specific instance type is not available in a given availability zone. To correct, re-launch the stack and select subnets that do not correspond to the unavailable zone.
<pre>
Your requested instance type (m3.medium) is not supported in your requested Availability Zone (us-east-1c).
Please retry your request by not specifying an Availability Zone or choosing us-east-1a, us-east-1b, us-east-1e, us-east-1d.</pre>