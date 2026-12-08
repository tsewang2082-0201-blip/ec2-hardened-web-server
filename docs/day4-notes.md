# Day 4 notes

## Billing monitoring
- CloudWatch billing alarm: not possible. The Billing preferences page showed a message that the feature needs a different account plan.
- Account plan: <fill in the plan name shown on the Billing home page>
- I did not upgrade just for an alarm. The upgrade can't be reversed and it removes the no-charge protection of the free plan.
- Used instead: an AWS Budgets monthly cost budget with email alerts, no actions.
- Budget amount: <fill in>
- Limit: it only sends an email. It does not stop spending.

## Architecture diagram
- docs/images/architecture.png (editable source: docs/architecture.drawio)
- It shows the security group, UFW, sshd, fail2ban, Nginx, CloudTrail and Budgets.
