# AWS Cloud Foundation & Security Setup

## 📌 Overview

This repository contains documentation and architectural notes on cloud computing models, core Amazon Web Services (AWS) infrastructure, and initial security hardening completed during the onboarding process.

The goal of this project is to establish foundational knowledge of AWS services and demonstrate implementation of cloud security best practices, such as MFA enforcement, cost anomaly protection, and IAM identity management.

---

## 📂 Repository Structure

```text
.
├── README.md                      # Project overview and repository guide
├── .gitignore                     # Git ignore file for OS/IDE temp files
└── docs/
    ├── cloud_concepts_report.md   # Cloud deployment, service models & AWS overview
    └── screenshots/               # Visual proof of security setup
        ├── mfa_setup.png          # Root account MFA confirmation
        ├── billing_alarm.png      # AWS CloudWatch billing alarm setup
        └── iam_user.png           # IAM Admin user & administrative group creation
```

---

## Task 2: IAM & Least Privilege Security

### Overview
Setup and validation of AWS IAM security controls, enforcing the principle of least privilege.

### Structure & Evidence
- `policies/s3-readonly-policy.json`: Custom IAM policy restricting S3 access to read-only listing operations.
- `docs/`: Visual evidence of Root MFA configuration and IAM group setup.
- `logs/cli-test-results.txt`: Terminal logs verifying read-access success and write-access denial via AWS CLI.

### Security Verification
1. **Allowed Action:** `aws s3 ls --profile s3-test-user` (Successfully lists buckets)
2. **Denied Action:** `aws s3 mb s3://... --profile s3-test-user` (Returns `AccessDenied` as expected)
