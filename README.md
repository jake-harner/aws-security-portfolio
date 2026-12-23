# AWS Cloud Security Portfolio

Hands-on cloud security labs demonstrating AWS account hardening, least-privilege IAM, audit logging, and secure static hosting. All sensitive identifiers (AWS Account IDs, ARNs, emails) have been redacted from screenshots.

---

## Lab 1: Least-Privilege IAM & CloudTrail Auditing
**Status:** Completed  
**Objective:** Harden a new AWS account, enforce least-privilege access with MFA, and enable management-event audit logging.

### Key Actions Completed
- Enabled Root account MFA and configured a Zero-Spend AWS Budget alert.
- Created a dedicated `ReadOnly-Security` IAM group (`ViewOnlyAccess`) and assigned a `security-auditor` user with virtual MFA and zero static access keys.
- Deployed an AWS CloudTrail management-event trail (`management-events-trail`) logging API activity to an encrypted S3 bucket (SSE-S3).

### Proof of Work
**1. IAM User with Virtual MFA Enabled (Zero Access Keys)**  
![IAM MFA Enabled](01-iam-mfa-enabled-edit.png)

**2. CloudTrail Event History Logging**  
![CloudTrail Events](02-cloudtrail-events-edit.png)

---

## Lab 2: Private S3 Static Website + CloudFront (OAC)
**Status:** Pending AWS account verification  
- Planned: Block all public S3 access and serve static content securely over HTTPS using CloudFront Origin Access Control (OAC).

## Lab 3: CloudWatch Alarms & SNS Email Alerting
**Status:** Planned  
- Planned: Configure automated monitoring alarms routed to an Amazon SNS email subscription.

## Lab 4: IAM Policy Auditing & Remediation (Cloudsplaining)
**Status:** In Progress  
- [ ] Scan an overprivileged IAM policy JSON using **Cloudsplaining** to flag wildcards, privilege escalation, and credential exposure.
- [ ] Remediate the policy to least privilege and verify a clean passing scan.

## Lab 5: Infrastructure as Code (Terraform + Checkov)
**Status:** Planned  
- [ ] Automate a private, encrypted S3 bucket deployment using Terraform (`main.tf`).
- [ ] Scan the Terraform code with **Checkov**, fix any flagged misconfigurations, and verify it passes.
