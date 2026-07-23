## 📄 File 2: `docs/cloud_concepts_report.md`

```markdown
# Cloud Computing Concepts & AWS Security Setup Report

---

## 1. Cloud Deployment Models

Cloud deployment models define how cloud infrastructure is provisioned, hosted, and accessed by end users and applications.

| Model             | Description                                                                                                                                                                 | Key Benefits                                                                        | Common Use Cases                                                                    |
| :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Public Cloud**  | Infrastructure and computing resources are owned and operated by a third-party cloud provider (e.g., AWS, GCP) and shared across multiple tenants over the public internet. | Cost-effective, high scalability, pay-as-you-go pricing, zero hardware maintenance. | Hosting public web apps, microservices, big data processing, dynamic workloads.     |
| **Private Cloud** | Computing infrastructure is provisioned exclusively for a single organization, either hosted on-premises or managed by a third party.                                       | Maximum security, complete operational control, strict compliance adherence.        | Financial systems, healthcare applications, sensitive internal enterprise software. |
| **Hybrid Cloud**  | Combines Public and Private cloud environments, allowing data and applications to be shared across them seamless via secure networking protocols.                           | Operational flexibility, cloud bursting capabilities, optimized legacy integration. | Legacy system modernization, disaster recovery, regulatory data residency balance.  |

---

## 2. Cloud Service Models

Cloud service models define the level of management control and abstraction provided to developers and system administrators.

### 🔹 **Infrastructure as a Service (IaaS)**

- **Description:** Provides highly configurable virtualized hardware, networking, and storage components. The cloud vendor manages physical infrastructure; the user manages the OS, software runtime, applications, and security rules.
- **AWS Examples:** Amazon EC2, Amazon EBS, Amazon VPC.

### 🔹 **Platform as a Service (PaaS)**

- **Description:** Delivers a pre-configured platform for application deployment. The provider handles operating system patching, runtime maintenance, and infrastructure scaling, allowing developers to focus purely on code.
- **AWS Examples:** AWS Elastic Beanstalk, AWS Lambda (Serverless PaaS), AWS App Runner.

### 🔹 **Software as a Service (SaaS)**

- **Description:** Delivers complete software applications hosted and managed entirely by the software vendor, accessible over an internet browser or API interface.
- **AWS Examples:** Amazon WorkDocs, Amazon Chime, AWS Marketplace SaaS offerings.

---

## 3. Overview of Core AWS Services

### **Amazon EC2 (Elastic Compute Cloud)**

- Provides scalable, resizable virtual servers in the cloud.
- Supports customizable Instance Types, Security Groups (stateful firewall configuration), and SSH Key Pairs for secure remote access.

### **Amazon S3 (Simple Storage Service)**

- High-durability object storage designed to store unstructured data like static assets, file uploads, and system backups.
- Uses **Buckets** with fine-grained access policies, bucket versioning, and lifecycle configuration rules.

### **Amazon VPC (Virtual Private Cloud)**

- Allows users to provision a isolated, private virtual network within AWS.
- Configured using custom CIDR IP ranges, Public/Private Subnets, Internet Gateways, and Network Access Control Lists (NACLs).

---

## 4. AWS Security & Account Verification

### **Step 1: Multi-Factor Authentication (MFA)**

Root user account access was immediately locked down with Virtual MFA to prevent unauthorized account access.

![MFA Setup](screenshots/mfa_setup.png)

---

### **Step 2: CloudWatch Billing Alarm**

A spending threshold alarm was set up in the Billing & Cost Management console using CloudWatch metrics to prevent unexpected usage costs.

![Billing Alarm Setup](screenshots/billing_alarm.png)

---

### **Step 3: IAM Administrator User Setup**

Following AWS security best practices, an IAM Administrator user was created under an administrative group to handle daily administrative routines without utilizing the root account.

![IAM Admin User Setup](screenshots/iam_user.png)
```
