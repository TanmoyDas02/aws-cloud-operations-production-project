Disk Space Exhaustion Incident

Scenario:
Simulated disk space exhaustion using:

fallocate -l 1G bigfile

Filled root volume to trigger disk usage alert.

Detection:
CloudWatch Agent monitored disk_used_percent
Alarm triggered when usage crossed threshold (e.g., 70%)

Action Taken:

Investigated using:

df -h
du -sh /*

Identified large file consuming space

Root Cause:
Artificial file creation for simulation.

Resolution:
Removed large file:
rm -f bigfile

Disk usage normalized and alarm returned to OK state.