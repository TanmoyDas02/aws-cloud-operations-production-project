High CPU Utilization Incident

Scenario:
Simulated high CPU load using stress command.

Detection:
CloudWatch CPUUtilization metric crossed 70%.

Action Taken:
Alarm triggered
ASG scaling policy executed
New instance launched

Root Cause:
Application-level load spike.

Resolution:
Auto Scaling handled traffic automatically.