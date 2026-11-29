# Threat and Vulnerability Identification — Risk Assessment

*Prepared as part of the Datacom Cybersecurity job simulation on Forage (simulated scenario). Scenario organisation: RetailNova, a retail company.*

**Date Identified:** Oct 31, 2026

## Threat and Vulnerability Identification

| Asset Name | Asset Description | Associated Threats | Potential Vulnerabilities | Mitigation Notes |
| --- | --- | --- | --- | --- |
| Customer Database | Stores customer personal information, loyalty data, purchase history, and tokenized payment details | Data breach, ransomware, unauthorized access | Weak authentication, compromised credentials, excessive permissions | Implement MFA, encryption, regular access reviews, SIEM monitoring |
| E-commerce Platform (AWS Hosted) | Online store and mobile application supporting customer transactions | DDoS attacks, web application attacks, ransomware | Misconfigured cloud resources, insecure APIs, unpatched software | Web Application Firewall (WAF), vulnerability scanning, patch management |
| Third-Party Marketing Vendor Integration | External service used for marketing campaigns and customer communications | Third-party data leakage, supply chain attack | Limited vendor oversight, inadequate security controls, excessive data sharing | Vendor risk assessments, contractual security requirements, continuous monitoring |

## Risk Assessment — R-001: Phishing-Induced Credential Compromise

| Field | Detail |
| --- | --- |
| Risk Description | Employees may fall victim to phishing attacks, resulting in compromised credentials that could provide attackers unauthorized access to customer data, Salesforce, SAP, Microsoft Teams, or VPN resources. |
| Assets at Risk | Customer database, Salesforce CRM, SAP ERP, employee accounts, VPN infrastructure. |
| Threat | Cybercriminals conducting phishing campaigns and credential harvesting. |
| Vulnerability | Limited security awareness training, human error, potential lack of phishing-resistant MFA. |
| Existing Controls | Basic security awareness training, firewalls, antivirus software, RBAC. |
| Inherent Risk | Likelihood 5 × Consequence 4 = **Extreme** |
| Residual Risk | Likelihood 3 × Consequence 4 = **High** |
| Risk Owner | Chief Information Security Officer (CISO) |

**Risk treatment (mitigations):**

- Implement mandatory MFA for all users.
- Conduct quarterly phishing simulations.
- Deploy email filtering and anti-phishing controls.
- Implement Conditional Access policies.
- Monitor suspicious login activity.

## Risk Assessment — R-002: Ransomware Attack on Corporate Systems

| Field | Detail |
| --- | --- |
| Risk Description | A sophisticated ransomware attack could encrypt critical systems including SAP, e-commerce applications, and store operations, causing major business disruption and financial loss. |
| Assets at Risk | SAP ERP, AWS-hosted infrastructure, store POS systems, employee endpoints. |
| Threat | Cybercriminal ransomware groups. |
| Vulnerability | BYOD devices, remote access exposure, unpatched systems, malware delivery through phishing. |
| Existing Controls | Endpoint protection, antivirus software, firewalls, RBAC. |
| Inherent Risk | Likelihood 4 × Consequence 5 = **Extreme** |
| Residual Risk | Likelihood 3 × Consequence 5 = **High** |
| Risk Owner | IT Security Manager |

**Risk treatment (mitigations):**

- Implement Zero Trust security architecture.
- Enforce device compliance controls on BYOD devices.
- Maintain offline and immutable backups.
- Conduct regular vulnerability scanning and patching.
- Deploy Endpoint Detection and Response (EDR).

## Risk Assessment — R-003: Third-Party Vendor Data Exposure

| Field | Detail |
| --- | --- |
| Risk Description | A third-party vendor handling customer information may experience a security breach, exposing customer data and damaging RetailNova's reputation while potentially causing regulatory compliance issues. |
| Assets at Risk | Customer personal information, marketing data, loyalty program information. |
| Threat | Third-party vendor compromise, supply chain attack, insider threat. |
| Vulnerability | Insufficient vendor security oversight, data sharing with external providers, lack of continuous monitoring. |
| Existing Controls | Vendor contracts, tokenized payment data, RBAC. |
| Inherent Risk | Likelihood 4 × Consequence 4 = **High** |
| Residual Risk | Likelihood 3 × Consequence 4 = **High** |
| Risk Owner | Vendor Risk Manager / CISO |

**Risk treatment (mitigations):**

- Establish a Third-Party Risk Management Program.
- Require security audits and compliance certifications from vendors.
- Implement data minimization practices.
- Conduct annual vendor security reviews.
- Monitor vendor access and security posture continuously.

## Risk Register Summary

| Risk ID | Risk Title | Inherent Rating | Residual Rating | Priority |
| --- | --- | --- | --- | --- |
| R-001 | Phishing-Induced Credential Compromise | Extreme | High | 1 |
| R-002 | Ransomware Attack on Corporate Systems | Extreme | High | 2 |
| R-003 | Third-Party Vendor Data Exposure | High | High | 3 |

## Conclusion

RetailNova's highest risks stem from phishing attacks, ransomware, and third-party vendor exposure, all supported by previous real incidents within the organization. Priority should be given to strengthening identity security through MFA, enhancing ransomware resilience with backup and EDR solutions, and improving third-party risk management practices.
