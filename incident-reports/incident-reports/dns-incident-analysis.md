
# DNS Incident Analysis

## 1. Overview

This project documents the analysis of a DNS resolution incident in which users were unable to access the website `www.yummyrecipesforme.com`.

The analysis was based on network traffic observations and the interpretation of DNS and ICMP messages.

## 2. Incident Summary

- **Incident type:** DNS resolution failure
- **Affected service:** DNS
- **Target domain:** `www.yummyrecipesforme.com`
- **Protocol involved:** UDP
- **DNS port:** 53
- **Status:** Investigation documented; cause not confirmed

Users reported that they could not access the website. Network traffic analysis showed that DNS queries were being sent, but the DNS server returned an ICMP error indicating that UDP port 53 was unreachable.

## 3. Evidence Observed

The packet capture showed:

- DNS queries from client IP `192.51.100.15`
- Destination DNS server IP `203.0.113.2`
- DNS communication using UDP port 53
- ICMP error messages indicating "UDP port 53 unreachable"
- Repeated DNS query attempts

## 4. Technical Analysis

DNS is responsible for translating domain names into IP addresses.

The client attempted to resolve `www.yummyrecipesforme.com` by sending DNS queries to the configured DNS server over UDP port 53.

The ICMP error message indicated that the destination UDP port was unreachable. As a result, the client could not successfully receive a DNS response and resolve the website's domain name.

Without successful DNS resolution, the browser could not proceed normally to connect to the website.

## 5. Possible Causes

The packet capture confirmed the communication failure, but did not conclusively identify the root cause.

Possible causes include:

- DNS service unavailable or stopped
- Incorrect DNS server configuration
- Firewall rule blocking DNS traffic
- DNS service not listening on UDP port 53

These possibilities require additional investigation.

## 6. Recommended Actions

- Verify that the DNS service is running.
- Review DNS server configuration.
- Check firewall rules related to UDP port 53.
- Review DNS and network logs.
- Test DNS resolution using appropriate troubleshooting tools.
- Continue monitoring DNS traffic.

## 7. Conclusion

The incident prevented users from accessing the website because DNS resolution was unsuccessful.

The packet capture provided evidence of DNS queries and ICMP errors indicating that UDP port 53 was unreachable.

Further investigation would be required to confirm the root cause.

## 8. Learning Outcomes

Through this analysis, I practiced:

- Understanding DNS resolution
- Identifying UDP port 53 traffic
- Interpreting ICMP error messages
- Analyzing network communication evidence
- Distinguishing confirmed findings from possible causes
- Writing a technical incident report
