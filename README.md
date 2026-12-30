# AWS IAM Security Remediation: Eliminating Shared Root Access for a 10-Person Startup

> **Part 1 of 2 (AWS Console & SSO Baseline):** Once root access was secured manually, I automated and hardened this architecture as Infrastructure as Code in https://github.com/Danielle-G-code/startupco-iam-security-terraform

## Starting architecture
![StartupCo Current Architecture](docs/StartupCo%20Current%20%28start%29%20Architecture.png)

## The problem

StartupCo (a fast-growing fitness-tracking startup) had all 10 employees sharing a single set of AWS root account credentials over team chat to manage their Development and Production infrastructure (EC2, S3, RDS, and CloudWatch). With no Multi-Factor Authentication (MFA), no password policy, and no team-level permissions, the company had zero individual audit trails, no way to revoke access if someone left, and a high risk of complete account takeover.

## What I built

I designed and implemented a least-privilege AWS IAM security architecture using the AWS Management Console and AWS CLI (IAM, IAM Identity Center, and AWS Organizations).

  • Root Lockdown & Credential Hygiene: Secured the root account with phishing-resistant passkey MFA, verified zero root access keys exist, isolated workloads from billing governance, and migrated local CLI access to auto-expiring SSO tokens (aws configure sso).
  
  • Role-Based Access Control (RBAC): Replaced shared root access with 10 individual console-only IAM users organised into 4 functional groups (Developers, Operations, Finance, and Analysts) backed by a strict 14-character password policy and programmatic MFA enforcement.

## Decisions I made

• A granular custom Force-MFA policy (EnforceMFAPolicy) over "NotAction": "iam:*" because exempting all IAM actions from MFA creates a privilege-escalation loophole where an unauthenticated user could generate access keys or attach admin policies before setting up MFA. I also added iam:ChangePassword and iam:GetAccountPasswordPolicy to the exemption list so first-time users can complete their mandatory initial password reset before registering their virtual MFA device.

• ViewOnlyAccess over ReadOnlyAccess for the Finance group because Finance needs to audit AWS resource inventory and budgets for cost optimisation without reading sensitive customer fitness data stored inside S3 buckets or RDS databases.

• Federated AWS SSO (aws configure sso) over static IAM user access keys for administrative CLI work because static keys sit unencrypted on local disks forever, whereas SSO tokens expire automatically after a few hours.

• Classic IAM Users and Groups for StartupCo's immediate single-account scope over immediate multi-account SSO migration to satisfy their current single-account requirements quickly, while documenting a clear roadmap to migrate human logins to AWS IAM Identity Center as their Dev and Prod accounts scale.

## What broke and how I fixed it

• What broke: When auditing my local workstation CLI credentials (aws sts get-caller-identity), I discovered the terminal was still authenticating using legacy permanent static access keys (danielle-vscode-user) and that plaintext access key .csv files existed in my local Downloads folder. Additionally, running aws configure sso initially returned No AWS accounts are available to you because the new IAM Identity Center instance had no permission sets provisioned yet.

• The fix: I created an AdministratorAccess permission set in IAM Identity Center (us-east-1), assigned it to my workload account (eu-west-2), and linked my local terminal via aws configure sso. Once verified (assumed-role/AWSReservedSSO_AdministratorAccess), I permanently deleted the local ~/.aws/credentials file and .csv exports via PowerShell and deactivated/deleted the static access key in AWS IAM.

## Result

• 100% elimination of shared root usage across 10 employees, establishing individual CloudTrail accountability for every action.

• Zero static access keys active on the root account, IAM users, or local workstations.

• Enforced 14-character password complexity, 90-day rotation, 5-password reuse prevention, and mandatory MFA across all 4 teams.


## Implementation Proof & Screenshots

### 1. Root Account Lockdown & Credential Audit

• Phishing-resistant passkey MFA enabled on root with Access keys: 0, and credentials vaulted in Google Password Manager

• Local CLI verified on auto-expiring SSO role (assumed-role) with zero ~/.aws/credentials or .csv files remaining on disk

![Root MFA and Zero Access Keys](docs/Security%20Credentials%20-%20root%2C%20MFA%2C%20no%20access%20keys.png)

![SSO CLI and Local Disk Verification](docs/Powershell%20output%20-%20aws%20sts-get-caller-identity%20and%20removed%20static%20credentials%20and%20.csv%20key%20exports.png)

### 2. IAM Users & Groups Structure (10 Users across 4 Teams)

• Developers (4): Dev-Harry, Dev-Hermione, Dev-Ron, Dev-Neville

• Operations (2): Ops-Dobby, Ops-Hagrid

• Finance (1): Fin-Draco

• Analysts (3): Analyst-Dumbledore, Analyst-McGonagall, Analyst-Snape

![IAM Users Structure](docs/StartupCo%20IAM%20Users.png)

![IAM Groups Structure](docs/StartupCo%20IAM%20Groups%20.png)


### 3. Password Policy & Programmatic MFA Enforcement

![Custom Password Policy](docs/StartupCo%20Password%20Policy.png)

![Enforce MFA Policy](docs/StartupCo%20EnforceMFAPolicy.png)

### 4. Least-Privilege Group Permissions

• Developers: AmazonEC2FullAccess, AmazonS3FullAccess, CloudWatchLogsReadOnlyAccess, EnforceMFAPolicy

• Operations: AmazonEC2FullAccess, AmazonRDSFullAccess, AmazonSSMFullAccess, CloudWatchFullAccess, EnforceMFAPolicy

• Finance: AWSBillingReadOnlyAccess, AWSCostAndUsageReportAutomationPolicy, ViewOnlyAccess, EnforceMFAPolicy

• Analysts: AmazonRDSReadOnlyAccess, AmazonS3ReadOnlyAccess, EnforceMFAPolicy

![Developers Permissions](docs/StartupCo%20Least%20Privilege%20Policies%20-%20Dev%20.png)

![Operations Permissions](docs/StartupCo%20Least%20Privilege%20-%20Ops.png)

![Finance Permissions](docs/StartupCo%20Least%20Privilege%20-%20Finance.png)

![Analysts Permissions](docs/StartupCo%20Least%20Privilege%20-%20Analysts.png)

## How to reproduce it

### 1. Secure Root & Configure CLI SSO: 

Enable MFA on the root account, ensure zero root access keys exist, and connect your local CLI using temporary SSO credentials:

```bash
aws configure sso
aws sts get-caller-identity
```

### 2. Create IAM Groups & Policies: 

In the AWS IAM Console, create the `Developers`, `Operations`, `Finance`, and `Analysts` user groups. Create the custom `EnforceMFAPolicy` using [`policies/EnforceMFAPolicy.json`](policies/EnforceMFAPolicy.json) and attach it alongside each group's least-privilege AWS managed policies listed above.

### 3. Configure Password Policy & Onboard Users: 

**Under IAM → Account settings**, set a 14-character minimum password policy with complexity rules and 90-day expiration. Create the 10 console-only IAM users with mandatory password reset at next sign-in and assign them to their respective groups.

---
> **Next Phase (`v2` — Infrastructure as Code & Least-Privilege Hardening):** View the automated Terraform follow-up to this project in https://github.com/Danielle-G-code/startupco-iam-security-terraform, which codifies this entire IAM baseline in HCL and tightens broad AWS-managed policies into tag-scoped and bucket-scoped custom policies.

