# Cloud Security Services Comparison: Azure, AWS, and GCP

## Objective
This document compares key Microsoft Azure security, compliance, and DevSecOps services studied in the course with equivalent services in Amazon Web Services (AWS) and Google Cloud Platform (GCP). The comparison covers service overviews, core features, security & compliance capabilities, pricing models, and integration into DevSecOps workflows.

---

## 1. Identity and Access Management – Microsoft Entra ID

| Feature | Azure: Microsoft Entra ID (formerly Azure AD) | AWS: AWS Identity and Access Management (IAM) + AWS SSO | GCP: Google Cloud Identity / IAM |
|---------|----------------------------------------------|--------------------------------------------------------|-----------------------------------|
| **Overview** | Cloud-based identity and access management with SSO, MFA, RBAC, and conditional access. | Manages AWS accounts, roles, permissions, and integrates with AWS SSO for SAML/OIDC federation. | Centralized identity management, SSO, MFA, and fine-grained IAM roles integrated with Google Workspace. |
| **Core Features** | SSO, MFA, conditional access, RBAC, federated identity, API access control. | IAM users/roles/policies, AWS SSO, MFA, temporary security credentials, federation. | IAM roles, SSO, MFA, conditional access, service accounts, workload identity federation. |
| **Security & Compliance** | ISO 27001, SOC 1/2/3, FedRAMP, HIPAA, GDPR, supports Zero Trust. | ISO 27001, SOC, PCI DSS, FedRAMP, HIPAA, GDPR. | ISO 27001, SOC, PCI DSS, FedRAMP, HIPAA, GDPR. |
| **Pricing Model** | Free tier + Premium P1/P2 per user/month. | No direct cost for IAM; AWS SSO priced per user. | Cloud Identity Free & Premium tiers. |
| **DevSecOps Integration** | Integrates with Azure DevOps, GitHub Actions, APIs for automated access control. | Integrated with AWS CodePipeline, CLI, and SDKs for automation. | Integrates with Cloud Build, Cloud SDK, APIs for CI/CD. |

**Analysis:**  
Microsoft Entra ID provides a mature IAM ecosystem with deep integration into Azure services and enterprise SSO scenarios. AWS IAM is policy-centric and integrates tightly with AWS resources, but requires AWS SSO for a comparable experience. GCP’s Cloud Identity is heavily tied to Google Workspace, making it seamless for organizations already in that ecosystem. Azure’s conditional access policies are more granular, whereas AWS’s IAM excels in cross-account federation and policy-based security.  

---

## 2. Monitoring & Log Analysis – Azure Monitor & Log Analytics

| Feature | Azure Monitor & Log Analytics | AWS: Amazon CloudWatch + CloudTrail | GCP: Cloud Monitoring + Cloud Logging |
|---------|------------------------------|--------------------------------------|----------------------------------------|
| **Overview** | Unified platform for collecting, analyzing, and responding to telemetry data across Azure, on-premises, and hybrid environments. | CloudWatch monitors resources and applications; CloudTrail logs API activity and user actions. | Cloud Monitoring tracks metrics, uptime, and SLOs; Cloud Logging ingests and analyzes log data. |
| **Core Features** | Metrics, logs, traces, alerts, dashboards, Kusto Query Language (KQL), integration with Sentinel. | Metrics, alarms, dashboards, log queries, anomaly detection, API event history. | Metrics, logs, alerts, uptime checks, query builder, log-based metrics. |
| **Security & Compliance** | Supports compliance standards via secure storage and RBAC on logs. | CloudTrail supports compliance auditing; CloudWatch integrates with AWS security tools. | Logging integrates with Security Command Center for compliance checks. |
| **Pricing Model** | Pay-per-ingested GB + retention; free tier available. | Pay for metrics/alarm usage and log ingestion. | Pricing based on data volume and retention; free tier available. |
| **DevSecOps Integration** | Native integration with Azure Pipelines, Logic Apps, Functions for automated remediation. | Integrates with AWS Lambda, EventBridge for automation. | Integrates with Cloud Functions, Pub/Sub, and Cloud Build for automation. |

**Analysis:**  
Azure Monitor with Log Analytics offers a versatile platform with deep KQL-based analytics that surpasses AWS CloudWatch’s query capabilities in flexibility. AWS’s CloudTrail provides granular API-level event tracking, while GCP’s tight coupling between Cloud Logging and Security Command Center makes security workflows smoother. Azure’s integration with Sentinel gives it an advantage in centralized SIEM use cases.

---

## 3. Governance & Compliance – Azure Policy

| Feature | Azure Policy | AWS: AWS Config | GCP: Organization Policy Service |
|---------|--------------|----------------|-----------------------------------|
| **Overview** | Service for creating, assigning, and managing rules to enforce organizational standards and assess compliance. | Tracks AWS resource configurations and compliance against rules. | Sets constraints on resource configurations across projects/folders. |
| **Core Features** | Policy definitions, compliance dashboard, automatic remediation, deny assignments. | Config rules, conformance packs, compliance history. | Predefined & custom constraints, enforcement at org/project level. |
| **Security & Compliance** | Enforces encryption, tagging, allowed locations, and other standards. | Ensures compliance with CIS benchmarks and custom rules. | Prevents insecure configurations and enforces compliance controls. |
| **Pricing Model** | No direct cost; charges for remediation via automation. | Pay per rule evaluation. | No additional cost. |
| **DevSecOps Integration** | Works with ARM templates, Terraform, and pipelines for policy as code. | Integrates with CloudFormation and AWS CLI for policy automation. | Works with Deployment Manager, Terraform for enforcement. |

**Analysis:**  
Azure Policy provides granular control and can enforce rules in real time, even preventing non-compliant resource creation. AWS Config is better at historical compliance tracking but may not block actions immediately. GCP’s Organization Policy Service offers constraint-based governance but is less flexible than Azure Policy for complex automation scenarios.

---

## 4. Cloud Security Posture & Workload Protection – Microsoft Defender for Cloud

| Feature | Azure: Defender for Cloud | AWS: AWS Security Hub + Inspector + GuardDuty | GCP: Security Command Center |
|---------|---------------------------|----------------------------------------------|--------------------------------|
| **Overview** | CNAPP offering DevSecOps scanning, CSPM, and CWPP capabilities. | Security Hub aggregates findings; Inspector scans workloads; GuardDuty detects threats. | Security Command Center provides CSPM and threat detection in one platform. |
| **Core Features** | IaC scanning, compliance assessments, vulnerability scanning, workload protection. | Compliance checks, vulnerability scans, threat detection, central dashboard. | Asset inventory, vulnerability scanning, misconfiguration detection, threat detection. |
| **Security & Compliance** | Supports multiple compliance frameworks (CIS, PCI DSS, HIPAA). | Supports CIS, PCI DSS, HIPAA; integrates findings from partner tools. | Supports CIS, PCI DSS, HIPAA, FedRAMP. |
| **Pricing Model** | Free tier for basic posture management; paid plans per resource type. | Pay per finding or per scan type. | Tiered pricing based on asset count and features. |
| **DevSecOps Integration** | Integrates with pipelines, GitHub, and Terraform for shift-left security. | Integrates with AWS CodePipeline, Inspector API. | Integrates with Cloud Build, SCC API. |

**Analysis:**  
Defender for Cloud is an all-in-one platform, while AWS splits features across multiple services, requiring more integration effort. GCP’s Security Command Center is closer to Azure’s unified model but is less mature in third-party integration. Azure excels in pre-deployment IaC scanning, making it well-suited for DevSecOps.

---

## 5. SIEM & SOAR – Microsoft Sentinel

| Feature | Azure: Microsoft Sentinel | AWS: Amazon Security Lake + Partner SIEM | GCP: Chronicle Security Operations |
|---------|---------------------------|-------------------------------------------|------------------------------------|
| **Overview** | Cloud-native SIEM/SOAR platform with AI analytics and automation. | Security Lake aggregates logs for use with partner SIEM tools. | Chronicle provides SIEM/SOAR capabilities with Google threat intelligence. |
| **Core Features** | Log ingestion, analytics rules, playbooks, threat hunting, UEBA. | Central log store, analytics via Athena or third-party SIEMs. | Log ingestion, threat detection, hunting, investigation. |
| **Security & Compliance** | Supports compliance via retention, encryption, and role-based access. | Compliance depends on partner SIEM capabilities. | Built on Google infrastructure with global compliance support. |
| **Pricing Model** | Pay-per-GB ingested; free connectors for many sources. | Pay for log storage and Athena queries. | Pricing based on data volume and retention. |
| **DevSecOps Integration** | Integrates with Azure DevOps, Logic Apps, Defender for Cloud. | Works with AWS services via EventBridge. | Integrates with Cloud Functions, Pub/Sub, SCC. |

**Analysis:**  
Microsoft Sentinel offers a fully integrated SIEM/SOAR environment natively in Azure, whereas AWS relies on Security Lake plus external SIEM solutions. GCP’s Chronicle is competitive in detection speed due to Google’s threat intelligence, but Sentinel’s automation playbooks and integration with Defender for Cloud give it a more complete out-of-the-box experience.

---

## 6. Secrets and Key Management – Azure Key Vault

| Feature | Azure: Key Vault | AWS: Secrets Manager + Key Management Service (KMS) | GCP: Secret Manager + Cloud KMS |
|---------|-----------------|------------------------------------------------------|----------------------------------|
| **Overview** | Centralized service for securely storing secrets, keys, and certificates. | Secrets Manager stores and rotates secrets; KMS manages encryption keys. | Secret Manager stores secrets; Cloud KMS manages cryptographic keys. |
| **Core Features** | Secret storage, key management, certificate management, RBAC, logging. | Secret rotation, fine-grained IAM, encryption key lifecycle management. | Secret versioning, IAM-based access control, key lifecycle management. |
| **Security & Compliance** | HSM-backed keys, FIPS 140-2 compliance, RBAC, integration with Azure AD. | FIPS 140-2 compliance, envelope encryption, IAM policies. | FIPS 140-2 compliance, CMEK, IAM integration. |
| **Pricing Model** | Pay per operation and per key version; free tier available. | Pay per secret, per 10,000 API calls; KMS priced per key version. | Pay per secret and per access request; KMS priced per key version. |
| **DevSecOps Integration** | Integrates with pipelines, Functions, and ARM templates for secret injection. | Integrates with Lambda, CodePipeline, Terraform. | Integrates with Cloud Functions, Cloud Build, Terraform. |

**Analysis:**  
Azure Key Vault provides a unified platform for both secrets and keys, whereas AWS and GCP split these into separate services (Secrets Manager/Secret Manager for secrets, KMS for encryption keys). This split can offer more flexibility in AWS/GCP but may require more integration work. Azure’s RBAC and integration with Entra ID simplifies role-based control, while AWS’s granular IAM policies allow precise access configurations. GCP offers strong integration with Cloud IAM and CMEK for GCP-native services.

---

## 7. Network Security – Azure Firewall

| Feature | Azure: Firewall | AWS: Network Firewall / WAF | GCP: Cloud Firewall / Cloud Armor |
|---------|-----------------|-----------------------------|------------------------------------|
| **Overview** | Cloud-native, stateful firewall with high availability and scalability. | Network Firewall for VPC-level filtering; WAF for HTTP/S application protection. | Cloud Firewall for network-level control; Cloud Armor for application-level protection. |
| **Core Features** | Stateful packet inspection, threat intelligence filtering, DNAT/SNAT, application rules. | Deep packet inspection, intrusion prevention, managed rulesets, web app filtering. | Layer 3/4 firewall rules, geo-blocking, DDoS protection via Cloud Armor. |
| **Security & Compliance** | Built-in threat intelligence, integrates with Defender for Cloud, compliance certifications. | AWS Shield integration, compliance with major standards. | DDoS protection, compliance with major standards. |
| **Pricing Model** | Pay per deployment hour and data processed. | Pay per firewall endpoint hour + data processed; WAF priced per request. | Pay per firewall rule evaluations and bandwidth; Cloud Armor per rule/request. |
| **DevSecOps Integration** | Works with Azure DevOps, ARM, Terraform for IaC deployments. | Integrates with AWS CDK, CloudFormation, Terraform. | Integrates with Deployment Manager, Terraform, Cloud Build. |

**Analysis:**  
Azure Firewall is an all-in-one managed firewall service with built-in threat intelligence, while AWS and GCP divide capabilities between network firewalls and application firewalls. AWS offers more advanced intrusion prevention features with Network Firewall and Shield, while GCP emphasizes DDoS mitigation with Cloud Armor. Azure’s advantage is tighter integration with Defender for Cloud and centralized policy management in Azure Policy.

---
