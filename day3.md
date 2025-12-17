# Day 3 – EC2 & Nginx Deployment

## S3 Permissions
- AccessDenied initially, fixed by adjusting IAM policy
- Lesson: always check IAM explicitly

## EC2 Provisioning
- Launched EC2 with Amazon Linux 2023
- Key type issue: RSA vs ED25519
- SSH host authenticity warning

## SSH & Permissions
- .pem moved to ~/.ssh
- chmod 400 applied
- Connection success

## Nginx Deployment
- Installed with sudo dnf install nginx
- Verified browser access
- Stopped/started service, read logs

## Security Groups
- SSH initially open, restricted to my IP after testing
- HTTP open to public
- Lesson: secure but functional

## Learnings / Interview Notes
- Document failures & fixes
- Tradeoffs explained
- Verification steps
