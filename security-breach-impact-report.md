# Security Breach Impact Report

**Organization:** Orion Health Services
**Incident Type:** Ransomware Attack
**Prepared By:** Cybersecurity Analyst Graduate
**Date:** Oct 31, 2026

*Prepared as part of the Datacom Cybersecurity job simulation on Forage (simulated scenario).*

## Executive Summary

On Monday morning, Orion Health Services experienced a ransomware attack that originated from a phishing email sent to a finance department employee. The email contained a malicious Excel attachment that enabled attackers to gain unauthorized access to internal systems. The attack resulted in system encryption, credential theft, disruption of business operations, and potential exposure of sensitive employee and patient information.

The incident affected critical business systems, including the file server, HR and finance systems, and portions of the backup infrastructure. Immediate containment and recovery actions are required to minimize further damage and comply with applicable privacy and regulatory obligations.

## Incident Overview

| Category | Details |
| --- | --- |
| Attack Type | Ransomware |
| Initial Attack Vector | Phishing email with malicious Excel attachment |
| Detection Time | Monday morning |
| Impact Identified | Employees locked out of systems; ransom note discovered on shared drive |
| Primary Affected Systems | File server, HR and finance systems, backup server |
| Indicators of Compromise | Overseas login, Mimikatz usage, encrypted files with .orionlock extension |

## Impact Assessment

### 1. Confidentiality Impact

The attackers accessed sensitive organizational data, including:

- Employee payroll records
- Patient appointment schedules
- Internal system credentials

**Risk Level: High**

Potential consequences include:

- Exposure of employee personal information
- Unauthorized access to patient-related data
- Credential compromise leading to further system access
- Identity theft or fraud risks

### 2. Integrity Impact

The ransomware altered and encrypted numerous files across affected systems. Attackers also harvested credentials using Mimikatz, potentially allowing unauthorized modification of data.

**Risk Level: High**

Potential consequences include:

- Corruption of critical business records
- Loss of trust in data accuracy
- Unauthorized system changes

### 3. Availability Impact

Multiple systems became unavailable due to file encryption and user lockouts.

Affected services:

- Shared file storage
- HR systems
- Finance applications
- Backup infrastructure

**Risk Level: Critical**

Potential consequences include:

- Disruption of daily operations
- Delays in payroll processing
- Reduced ability to support healthcare clients
- Slower recovery due to partial backup encryption

## Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

1. Suspicious login activity from an overseas IP address
2. Execution of Mimikatz for credential harvesting
3. Encrypted files containing the ".orionlock" extension
4. Presence of ransomware note on shared drives
5. Unauthorized access attempts using compromised credentials

## Business Impact

**Operational Impact**

- Employees unable to access critical systems.
- Finance and HR functions disrupted.
- Reduced productivity across departments.

**Financial Impact**

- Potential revenue loss due to service interruptions.
- Incident response and recovery costs.
- Possible regulatory penalties and legal expenses.

**Reputational Impact**

- Loss of customer and partner trust.
- Negative publicity if patient-related data exposure is confirmed.

**Compliance Impact**

- Potential privacy and data protection reporting requirements in Australia and New Zealand.
- Need to assess whether affected individuals and regulators must be notified.

## Immediate Response Actions

The security team should:

1. Isolate affected systems from the network.
2. Disable compromised user accounts.
3. Block malicious IP addresses and indicators.
4. Preserve forensic evidence and logs.
5. Verify integrity of backups before restoration.
6. Reset compromised credentials and enforce MFA.
7. Notify executive leadership and relevant stakeholders.

## Recommendations

**Short-Term**

- Conduct full malware eradication.
- Restore systems from clean backups.
- Force organization-wide password resets.
- Increase monitoring for suspicious activity.

**Long-Term**

- Implement phishing awareness training.
- Enforce Multi-Factor Authentication (MFA).
- Deploy Endpoint Detection and Response (EDR) solutions.
- Regularly test backup and recovery procedures.
- Apply least-privilege access controls.
- Conduct periodic security assessments and penetration testing.

## Conclusion

The ransomware attack on Orion Health Services resulted in significant disruption to business operations and exposed sensitive organizational data. The attack originated through a phishing email and progressed through credential theft and ransomware deployment. Immediate containment and recovery measures are required, along with long-term security improvements to reduce the likelihood and impact of future incidents. The overall severity of this incident is assessed as **Critical** due to the compromise of sensitive data, operational disruption, and impact on essential business systems.
