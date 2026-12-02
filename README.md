# Firewall Security Engineering & Control Validation

## Executive Summary

Conducted a network security assessment within a controlled virtual environment to identify unnecessary service exposure, implement restrictive firewall policies, and validate security control effectiveness.

Using Nmap and Uncomplicated Firewall (UFW), I evaluated the initial attack surface, restricted unnecessary inbound connectivity, analyzed blocked traffic, and preserved authorized SSH access.

I also simulated a firewall change request and performed rollback testing to demonstrate security change management and operational risk awareness.

## Key Accomplishments

- Established a security baseline across 2 Linux virtual machines.
- Assessed 2 exposed TCP services.
- Reduced accessible services within the tested scope from 2 to 1.
- Preserved authorized SSH connectivity during firewall enforcement.
- Analyzed blocked network traffic using firewall telemetry.
- Executed a controlled firewall policy modification and rollback.
- Documented 10 screenshots supporting configuration and validation activities.

## Security Problem

The Ubuntu host initially exposed SSH and a temporary HTTP service without an active host-based firewall.

Unrestricted network service exposure increases the potential attack surface and creates opportunities for unauthorized access, reconnaissance, and exploitation.

The objective was to restrict unnecessary inbound access without disrupting legitimate administrative connectivity.

## Security Risk Assessment

| Finding | Potential Risk | Recommended Control |
|---|---|---|
| Inactive host firewall | Unrestricted inbound connectivity | Enable host-based firewall |
| Unnecessary HTTP exposure | Increased attack surface | Restrict TCP port 8080 |
| Required SSH access | Administrative disruption if blocked | Explicitly permit required SSH traffic |
| Limited traffic visibility | Reduced investigation capability | Enable and review firewall logging |
| Unvalidated policy changes | Service disruption or unintended exposure | Implement testing and rollback procedures |

## Technical Environment

| Technology | Application |
|---|---|
| Ubuntu Linux | Protected endpoint |
| Kali Linux | Security testing workstation |
| UFW | Host-based firewall enforcement |
| Nmap | Network reconnaissance and validation |
| SSH | Authorized administrative access |
| HTTP | Temporary service for access testing |
| VirtualBox | Controlled virtual infrastructure |

## Network Architecture

```mermaid
flowchart LR
    A[Kali Linux] --> B[Ubuntu UFW Firewall]
    B -->|Permitted| C[SSH TCP 22]
    B -->|Restricted| D[HTTP TCP 8080]
    B --> E[Firewall Security Logs]
```

## Security Control Testing Results

| Testing Phase | SSH - TCP 22 | HTTP - TCP 8080 |
|---|---|---|
| Initial baseline | Open | Open |
| Firewall enforcement | Open | Filtered |
| Approved temporary change | Permitted | Permitted |
| Policy rollback | Permitted | Filtered |

### Measurable Security Outcome

Accessible services within the tested scope decreased from two to one, representing a 50% reduction in observed service exposure while preserving required administrative connectivity.

This measurement applies only to the two services evaluated during the lab.

## 1. Baseline Security Assessment

Reviewed the initial firewall configuration to determine whether inbound network access was being restricted.

### Finding

The host-based firewall was inactive, creating unnecessary network exposure.

### Security Decision

Establish a documented baseline before implementing remediation.

![Baseline Security Assessment](01-baseline-security-assessment.png)

## 2. Network Reconnaissance

Conducted network scanning from Kali Linux using Nmap to identify accessible services on the Ubuntu host.

### Observed Exposure

- TCP 22: SSH
- TCP 8080: Temporary HTTP service

### Security Analysis

An accessible port is not automatically a vulnerability. However, unnecessary service exposure increases opportunities for unauthorized interaction.

The temporary HTTP service was identified as unnecessary for the intended administrative functionality.

![Pre-Firewall Network Scan](02-pre-firewall-network-scan.png)

## 3. Firewall Policy Enforcement

Implemented restrictive firewall policies using UFW.

### Security Controls

- Default deny for incoming traffic.
- Default allow for outgoing traffic.
- Explicit allowance for required SSH connectivity.
- Restriction of unnecessary inbound services.

### Engineering Decision

A default-deny approach was selected to minimize unnecessary inbound access while maintaining required administrative functionality.

![Firewall Policy Configuration](03-firewall-policy-configuration.png)

## 4. Post-Remediation Validation

Repeated network reconnaissance following firewall enforcement.

### Observed Results

- TCP 22 remained accessible.
- TCP 8080 became filtered.

### Security Analysis

The firewall successfully restricted unnecessary inbound connectivity without disrupting required SSH access.

A filtered port indicates that network filtering prevents the scanner from conclusively determining the underlying port state.

![Post-Firewall Network Scan](04-post-firewall-network-scan.png)

## 5. Firewall Telemetry Investigation

Reviewed firewall-generated security logs associated with blocked network activity.

### Investigation Focus

- Source IP address
- Destination IP address
- Destination port
- Network protocol
- Network interface
- Firewall enforcement action

### Analyst Perspective

Firewall logs provide evidence that a security control is actively enforcing its configured policy.

Blocked traffic alone does not establish malicious intent. Analysts must evaluate the source, frequency, destination, and surrounding activity before determining whether escalation is necessary.

![Blocked Traffic Analysis](05-firewall-blocked-traffic-analysis.png)

## 6. Authorized Access Validation

Tested SSH connectivity following firewall enforcement.

### Operational Consideration

Security hardening must balance risk reduction with business availability.

Blocking legitimate administrative access could introduce operational disruption even if the firewall successfully restricts unauthorized traffic.

### Validation Result

Required SSH connectivity remained functional.

![Authorized Access Validation](06-authorized-access-validation.png)

## 7. Simulated Firewall Change Request

Simulated a temporary operational requirement to permit access to TCP port 8080.

### Change Request

Temporarily authorize inbound HTTP connectivity for controlled testing.

### Risk Considerations

- Increased network service exposure.
- Potential unauthorized access.
- Failure to remove temporary firewall rules.

### Implementation

Modified the firewall policy to permit the required connection.

![Firewall Policy Modification](07-firewall-policy-modification.png)

## 8. Post-Change Validation

Tested connectivity after implementing the temporary firewall allowance.

### Validation Objective

Confirm that the policy modification produced the intended result.

### Observed Outcome

The temporary HTTP service became accessible.

This demonstrated the importance of validating security changes rather than assuming successful command execution guarantees the desired outcome.

![Firewall Change Validation](08-firewall-change-validation.png)

## 9. Firewall Policy Rollback

Removed the temporary firewall allowance and restored the restrictive security configuration.

### Rollback Objectives

- Remove unnecessary HTTP exposure.
- Restore the intended firewall policy.
- Preserve required administrative access.
- Verify enforcement through independent testing.

### Firewall Configuration Evidence

![Firewall Rollback Configuration](09a-firewall-rollback-validation.png)

### Independent Validation Evidence

![Firewall Rollback Testing](09b-firewall-rollback-validation.png)

## MITRE ATT&CK Relevance

| Technique | ID | Relevance |
|---|---|---|
| Network Service Discovery | T1046 | Network reconnaissance and exposed service identification |
| Remote Services: SSH | T1021.004 | Remote administrative access and associated security considerations |

These techniques provide context for the network behaviors evaluated during the lab.

The activity was simulated and does not represent a confirmed malicious intrusion.

## NIST Cybersecurity Framework 2.0 Alignment

| Function | Project Application |
|---|---|
| Identify | Assessed network exposure and established a security baseline |
| Protect | Implemented restrictive firewall policies |
| Detect | Reviewed blocked traffic and security telemetry |

This mapping demonstrates conceptual alignment with cybersecurity risk management practices, not formal compliance certification.

## Security Recommendations

Based on the lab assessment, the following improvements are recommended for a production environment:

1. Restrict SSH access to approved management networks.
2. Implement centralized firewall log collection through a SIEM.
3. Establish periodic firewall rule reviews.
4. Require documented approval and expiration dates for temporary firewall rules.
5. Implement automated configuration and connectivity validation.

## Lessons Learned

- Network exposure should be assessed before implementing security controls.
- Open ports are not automatically vulnerabilities.
- Security controls must preserve legitimate operational functionality.
- Firewall telemetry requires contextual analysis before classifying activity as malicious.
- Successful configuration changes require independent validation.
- Temporary access should be removed when the operational requirement ends.
- Rollback procedures reduce the operational risk associated with security changes.

## Conclusion

Successfully implemented and validated a restrictive host-based firewall configuration within a controlled Linux environment.

The project demonstrated an evidence-based security engineering workflow encompassing risk identification, remediation, security monitoring, operational validation, change management, and rollback testing.

## Skills Demonstrated

- Network Security
- Firewall Administration
- Security Engineering
- Risk Assessment
- Nmap
- Linux Security
- Security Hardening
- Firewall Log Analysis
- Attack Surface Management
- Security Control Validation
- Change Management
- MITRE ATT&CK
- NIST CSF
- Technical Documentation

## Disclaimer

All activities were conducted within an authorized virtual lab environment for educational and defensive cybersecurity purposes.
