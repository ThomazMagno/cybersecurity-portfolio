
# ICMP Flood Incident Analysis

## 1. Overview

This report analyzes a simulated Denial-of-Service (DoS) incident involving an ICMP flood against a multimedia company network.

The analysis follows the five functions of the NIST Cybersecurity Framework (CSF): Identify, Protect, Detect, Respond, and Recover.

## 2. Incident Summary

- **Incident type:** Denial-of-Service (DoS)
- **Attack method:** ICMP Flood
- **Affected environment:** Internal network and network services
- **Estimated duration:** Approximately two hours
- **Root cause identified in the scenario:** Misconfigured firewall
- **Impact:** Network services became unavailable to legitimate internal traffic

A malicious actor sent a large volume of ICMP packets toward the company's network. The traffic overwhelmed network resources, preventing normal internal communications and access to network services.

## 3. Identify

The incident affected the internal network, firewall, and network services.

The primary risk was loss of availability, interrupting employees' access to network resources and impacting business operations.

The scenario identified a firewall misconfiguration that allowed excessive incoming ICMP traffic.

## 4. Protect

The security team implemented security measures to reduce the risk of similar incidents:

- Added a firewall rule to rate-limit incoming ICMP traffic.
- Implemented source IP validation to help identify spoofed IP addresses.
- Reviewed firewall configurations and network security controls.

These measures help reduce exposure to excessive and potentially malicious traffic.

## 5. Detect

The company implemented network monitoring software to identify abnormal traffic patterns.

IDS/IPS solutions were also used to detect and filter certain ICMP traffic based on suspicious characteristics.

Monitoring network traffic, firewall logs, and alerts can help identify similar incidents earlier.

## 6. Respond

During the incident, the response team:

- Blocked incoming ICMP packets.
- Temporarily disabled non-critical network services.
- Prioritized restoration of critical network services.

Incident investigation should include reviewing firewall logs, monitoring alerts, traffic patterns, and relevant timestamps. Evidence should be preserved and response actions documented.

## 7. Recover

Critical network services were restored to resume normal operations.

Recovery activities should include:

- Verifying service availability.
- Testing network connectivity.
- Maintaining increased monitoring after restoration.
- Documenting lessons learned.
- Reviewing and improving the incident response process.

## 8. NIST Cybersecurity Framework (CSF)

This scenario demonstrates the five NIST CSF functions:

- **Identify:** Understand affected assets, risks, and vulnerabilities.
- **Protect:** Implement controls to reduce risk.
- **Detect:** Monitor and identify abnormal activity.
- **Respond:** Contain the incident and coordinate response actions.
- **Recover:** Restore services and improve resilience.

## 9. Conclusion

The simulated ICMP Flood incident demonstrated how a firewall misconfiguration can contribute to a Denial-of-Service attack and affect network availability.

Rate limiting, source IP validation, network monitoring, and IDS/IPS capabilities were implemented to improve security.

Applying the NIST Cybersecurity Framework helps organize incident management activities and supports continuous improvement.

## 10. Learning Outcomes

Through this activity, I practiced:

- Understanding DoS and ICMP Flood concepts.
- Recognizing the importance of firewall configuration.
- Understanding network monitoring and IDS/IPS.
- Applying the NIST Cybersecurity Framework.
- Organizing incident analysis and documentation.
- Identifying preventive, detective, response, and recovery measures.

---

**Project type:** Educational scenario / simulated incident analysis  
**Focus:** Defensive security, network security, incident response, and NIST CSF
