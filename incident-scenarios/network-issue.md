Network Connectivity Issue Incident
Scenario:

Simulated network issue by blocking traffic via security group modification.

Detection:

ALB health check failed
Instance marked unhealthy
No HTTP response received

Action Taken:

Verified security group rules
Confirmed port 80 was blocked
Restored inbound HTTP rule

Root Cause:
Misconfigured security group rule.

Resolution:
Corrected security group configuration.
Instance returned to healthy state.