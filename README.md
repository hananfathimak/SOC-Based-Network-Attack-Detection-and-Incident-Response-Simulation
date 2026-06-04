# SOC-Based Network Attack Detection and Incident Response Simulation

## Overview

This project demonstrates a Security Operations Center (SOC)-oriented investigation conducted in a controlled laboratory environment using Kali Linux and Metasploitable2. The objective was to perform network reconnaissance, identify exposed services, assess vulnerabilities, simulate unauthorized access attempts, analyze authentication logs, investigate security events, and apply incident response methodologies.

The project follows a realistic SOC workflow from attack detection to investigation and response planning.

---

## Objectives

* Perform network reconnaissance and service enumeration.
* Identify exposed services and evaluate the attack surface.
* Conduct vulnerability assessment of the target system.
* Simulate unauthorized SSH access attempts.
* Analyze Linux authentication logs.
* Detect and investigate suspicious activity.
* Attribute events to their source IP address.
* Map activities to the Cyber Kill Chain framework.
* Assess incident severity and recommend mitigation measures.

---

## Lab Environment

| Component                 | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| Kali Linux                | Analyst and attack simulation machine         |
| Metasploitable2           | Vulnerable target system                      |
| VirtualBox                | Virtualization platform                       |
| Nmap                      | Network scanning and vulnerability assessment |
| SSH                       | Remote access and attack simulation           |
| Linux Authentication Logs | Security event investigation                  |

---

## Methodology

### Phase 1: Connectivity Verification

Verified communication between Kali Linux and Metasploitable2 using ICMP ping requests.

### Phase 2: Network Reconnaissance

Performed Nmap service discovery scans to identify open ports and running services.

Commands used:

```bash
nmap -sV 192.168.1.4
nmap -sS 192.168.1.4
```

---

### Phase 3: Attack Surface Analysis

Identified exposed services including:

* FTP
* SSH
* Telnet
* HTTP
* SMTP
* Samba
* MySQL
* PostgreSQL
* Apache Tomcat

Evaluated potential security risks associated with exposed services.

---

### Phase 4: Vulnerability Assessment

Performed vulnerability scanning using Nmap vulnerability scripts.

Command used:

```bash
nmap --script vuln 192.168.1.4
```

The assessment identified multiple vulnerability findings and CVE references, indicating the presence of known security weaknesses within the target environment.

Examples observed:

* CVE-2011-2523
* CVE-2015-4000
* CVE-2014-3566
* CVE-2007-6750

---

### Phase 5: Authentication Monitoring

Reviewed Linux authentication logs to understand how login events and authentication attempts are recorded.

Commands used:

```bash
last
cat /var/log/auth.log
```

---

### Phase 6: Attack Simulation

Generated failed SSH authentication attempts using a non-existent account.

Command used:

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa fakeuser@192.168.1.4
```

The login attempts were intentionally unsuccessful in order to generate security events for investigation.

---

### Phase 7: Security Event Investigation

Analyzed authentication logs to identify evidence of suspicious activity.

Commands used:

```bash
tail -30 /var/log/auth.log

grep "192.168.1.3" /var/log/auth.log
```

Findings included:

* Invalid user activity
* Failed password attempts
* Authentication failures
* Source IP attribution

---

### Phase 8: Cyber Kill Chain Mapping

Observed activities were mapped to the Cyber Kill Chain framework.

| Kill Chain Stage         | Observed Activity                         |
| ------------------------ | ----------------------------------------- |
| Reconnaissance           | Nmap service discovery and port scanning  |
| Exploitation (Attempted) | Failed SSH authentication attempts        |
| Detection                | Authentication logs captured the activity |
| Investigation            | Log analysis and source attribution       |

The attack was detected before access was obtained.

---

### Phase 9: Incident Response Analysis

Incident Details:

* Source IP: 192.168.1.3
* Target Host: 192.168.1.4
* Service Targeted: SSH
* Username Used: fakeuser
* Outcome: Authentication Failed

Severity Classification:

**Medium Severity**

Reason:

The activity involved repeated unauthorized authentication attempts against a remote service. Although the attack was unsuccessful, the behavior was suspicious and required investigation.

---

## Key Findings

* Multiple exposed services were identified on the target system.
* Vulnerability assessment detected several vulnerability findings and CVE references.
* Unauthorized SSH login attempts were successfully recorded in authentication logs.
* Source IP attribution was performed using Linux log analysis.
* Security events were mapped to the Cyber Kill Chain.
* Incident severity was assessed and response recommendations were developed.

---

## Skills Demonstrated

* Network Security
* Network Reconnaissance
* Vulnerability Assessment
* Linux Log Analysis
* Authentication Monitoring
* Incident Investigation
* Security Operations Center (SOC) Concepts
* Incident Response
* Cyber Kill Chain Analysis
* Security Event Detection


```

---

## Disclaimer

This project was performed in a controlled laboratory environment using intentionally vulnerable systems for educational and cybersecurity training purposes. No unauthorized systems were targeted.
