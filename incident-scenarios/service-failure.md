Application Service Failure Incident

Scenario:
Stopped Nginx service manually:

sudo systemctl stop nginx

Detection:
ALB health check failed
Target marked as unhealthy
Traffic stopped routing to instance

Action Taken:
Verified service status:
systemctl status nginx

Restarted service:
sudo systemctl start nginx

Root Cause:
Service crash simulation.

Resolution:
Service restarted successfully.
Health check passed and traffic restored.