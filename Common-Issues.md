# Common Encountered Issues

The following is a compilation of common issues encountered throughout the stack creation process.

## Instance Type is Not Supported in Availability Zone

The following message occurs when a specific instance type is not available in a given availability zone. To correct, re-launch the stack and select subnets that do not correspond to the unavailable zone.
<pre>
Your requested instance type (m3.medium) is not supported in your requested Availability Zone (us-east-1c).
Please retry your request by not specifying an Availability Zone or choosing us-east-1a, us-east-1b, us-east-1e, us-east-1d.</pre>