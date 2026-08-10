# Cybersecurity Portfolio

A portfolio of hands-on cybersecurity projects and academic research covering vulnerability analysis, network discovery, log analysis, packet analysis, intrusion detection, threat hunting, security planning, and satellite cybersecurity.

## Overview

This repository presents a collection of hands-on cybersecurity projects and 
academic research completed through authorized cyber-range environments and 
university coursework.

The practical projects demonstrate experience with vulnerability analysis, 
network reconnaissance, cross-platform log analysis, packet inspection, 
intrusion detection, and security-event interpretation across Windows and Linux systems.

The research and planning work demonstrates experience with threat analysis, 
security operations planning, risk assessment, research methodology development, 
and evaluating cybersecurity challenges within healthcare and satellite environments.

## Projects

### 1. Intrusion Detection

This project examined packet-level network activity using Snort and
Wireshark in an authorized cyber range.

Snort was configured on a Windows virtual machine to capture traffic
generated from a Kali Linux system. The resulting packet capture was opened
in Wireshark and reviewed for ICMP activity, a Netcat connection attempt, and
an Nmap TCP SYN scan.

The project also explored Snort rule structure and included custom detection rules 
associated with SMB/NTLM and HTTP authentication activity.

#### Key activities

- Identified the correct network interface for Snort
- Validated the Snort configuration
- Captured packets in a Wireshark-compatible format
- Generated controlled ICMP, TCP, Netcat, and Nmap traffic
- Examined packet addresses, ports, protocols, and TCP flags
- Identified an incomplete TCP connection attempt
- Recognized repeated SYN packets associated with port scanning
- Reviewed Snort rule headers and options
- Developed educational custom IDS rules
- Evaluated false-positive and detection limitations

#### Tools and technologies

- Snort
- Wireshark
- Nmap
- Netcat
- Kali Linux
- Windows
- ICMP
- TCP/IP
- SMB
- HTTP and HTTPS

#### Skills demonstrated

- Network traffic analysis
- Protocol analysis
- Intrusion detection
- Wireshark analysis
- Snort configuration and rule development
- Security-event interpretation

[View the Intrusion Detection project](https://github.com/ggarrett2024/intrusion-detection)

---

### 2. Log File Analysis

This project examined security-relevant account and privilege activity in
Windows and Linux logs.

Controlled scripts generated user creation, password changes, privileged
group membership, account removal, and cleanup activity. Windows Event
Viewer and KSystemLog were used to reconstruct the sequence and evaluate how
similar behavior could appear during an incident investigation.

The Windows analysis also examined warning events involving an encoded
PowerShell command that removed test accounts and profiles, removed
privileges, and cleaned selected history and log data.

#### Key activities

- Compared Windows and Linux logging structures
- Reviewed account creation and deletion events
- Identified password and account-status changes
- Examined privileged group membership
- Correlated events by username and timestamp
- Reviewed User Account Management activity
- Analyzed remote PowerShell warnings
- Interpreted the high-level behavior of encoded PowerShell content
- Compared Windows Event Viewer, KSystemLog, and Splunk

#### Tools and technologies

- Windows Event Viewer
- KSystemLog
- `journalctl`
- `systemd-journald`
- Splunk research
- Windows
- Kali Linux
- PowerShell
- Windows `.evtx` logs
- Base64 decoding

#### Skills demonstrated

- Log analysis
- Event correlation
- Incident investigation
- Account and privilege auditing
- PowerShell-event analysis
- Cross-platform security monitoring

[View the Log File Analysis project](https://github.com/ggarrett2024/log-file-analysis)

---

### 3. Vulnerability Analysis

This project examined host and network vulnerability analysis using Nmap and
SPARTA in an authorized cyber-range environment.

Nmap was used from Windows to verify host availability, identify open TCP
ports, and evaluate port-filtering behavior. SPARTA was used from Kali Linux
to automate host discovery and staged Nmap scanning while providing a
graphical overview of detected ports and services.

Multiple virtual machines were analyzed to compare network exposure and
observe how host availability and filtering affected scan results.

#### Key activities

- Performed host discovery using Nmap ping scans
- Conducted TCP SYN scans to identify open ports
- Used TCP ACK scans to evaluate port-filtering behavior
- Analyzed open, closed, and filtered ports
- Used SPARTA for automated host discovery and staged Nmap scanning
- Reviewed detected services and service-version information
- Compared Nmap and SPARTA workflows, capabilities, and limitations

#### Tools and technologies

- Nmap
- SPARTA
- Kali Linux
- Windows
- TCP/IP

#### Skills demonstrated

- Vulnerability analysis
- Network reconnaissance
- Port and service enumeration
- Network exposure analysis
- Firewall and filtering analysis
- Security risk interpretation
  
[View the Vulnerability Analysis project](https://github.com/ggarrett2024/vulnerability-analysis)

## Research and Security Planning

These projects focus on cybersecurity research, threat analysis, and defensive planning 
rather than hands-on tool execution. They demonstrate the ability to evaluate complex 
security problems, develop structured methodologies, and account for technical, operational, 
and organizational constraints.

### Cyber Threat Hunting Capstone Report

This capstone developed a threat-hunting mission for a healthcare environment showing 
possible indicators of Advanced Persistent Threat activity.

The proposed investigation addressed suspicious PowerShell execution, abnormal network 
activity from legacy medical systems, increased password-reset requests, a phishing campaign, 
and an unexplained patient-monitoring outage. The plan incorporated threat hypotheses, security 
monitoring, containment strategies, operational requirements, HIPAA considerations, and 
coordination across security and IT teams.

#### Areas demonstrated

- Threat-hunting planning
- APT hypothesis development
- SIEM and EDR strategy
- Log and network analysis planning
- Credential-compromise investigation
- Medical IoT security
- Incident containment planning
- HIPAA-aware security operations
- Risk management
- Stakeholder communication
- Security metrics and continuous improvement

[View the Cyber Threat Hunting Capstone Report](https://github.com/ggarrett2024/research-and-planning)

---

### Security From Afar: Challenges of Applying Effective Security for Orbiting Satellites

This research examined the cybersecurity challenges associated with protecting satellite 
systems while accounting for limitations in power, memory, latency, and physical accessibility.

The research considered threats affecting space, ground, and communication-link segments, 
including jamming, spoofing, denial-of-service activity, signal manipulation, and data injection. 
It also proposed a resource-conscious testing methodology for evaluating security effectiveness, 
resource consumption, and operational impact.

#### Areas demonstrated

- Cybersecurity research
- Literature review and technical synthesis
- Satellite communications security
- Threat and risk analysis
- Security architecture planning
- Intrusion-detection research
- Cryptographic security concepts
- Resource-constrained security
- Research methodology development
- Security and performance trade-off analysis

[View the Security From Afar Report](https://github.com/ggarrett2024/research-and-planning)

## Ethical Use

All scanning, packet generation, log analysis, and intrusion-detection
testing represented in this portfolio was completed in authorized academic
cyber-range environments.

All user accounts and passwords referenced in these projects are fictional 
and were created solely for the lab environments.

Security tools and techniques should only be used on systems and networks
where explicit authorization has been granted.

## Limitations

These projects were completed as academic exercises in controlled environments.

The observed activity was intentionally generated for analysis and 
does not represent a confirmed real-world intrusion. Custom detection rules and 
security interpretations are educational examples and would require additional testing, 
validation, and tuning before production use.

Sensitive or unnecessary lab materials, including credentials and complete raw datasets, 
are not included in the public portfolio.
