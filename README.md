# Cybersecurity-Portfolio
A portfolio of cybersecurity projects covering network discovery, cross-platform log analysis, packet analysis, and intrusion detection using Nmap, Wireshark, Snort, Windows, and Linux.

## Overview

This repository presents a collection of hands-on academic cybersecurity
projects completed in authorized cyber-range environments.

The projects demonstrate practical experience with network discovery,
cross-platform log analysis, packet inspection, intrusion detection, and
security-event interpretation across Windows and Linux systems.

Each project includes documentation of the environment, methodology,
technical findings, security relevance, and limitations of the analysis.

## Portfolio Projects

### 1. Network Discovery and Port Analysis

This project examined host discovery, connectivity testing, and exposed
network services within a SimSpace cyber range.

Ping and Nmap were used from Windows and Kali Linux virtual machines to test
host availability and scan a `/24` subnet. The resulting data was reviewed to
identify active systems, open TCP ports, and services associated with
Microsoft networking, remote access, and web communication.

#### Key activities

- Reviewed a simulated enterprise network topology
- Tested host connectivity with ICMP echo requests
- Compared Windows and Linux Ping behavior
- Scanned an authorized `/24` subnet with Nmap
- Identified active hosts and exposed services
- Examined ports associated with MSRPC, NetBIOS, SMB, RDP, and HTTP
- Evaluated the security relevance of unnecessary or exposed services

#### Tools and technologies

- SimSpace cyber range
- Nmap
- Ping
- Kali Linux
- Windows PowerShell
- TCP/IP
- ICMP
- Network service analysis

#### Skills demonstrated

- Network reconnaissance
- Host discovery
- Port scanning
- Service identification
- Connectivity troubleshooting
- Cross-platform command-line use
- Security risk evaluation
- Technical documentation

[View the Network Discovery and Port Analysis project](REPLACE-WITH-REPOSITORY-URL)

---

### 2. Cross-Platform Log Analysis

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
- Windows Security logs
- Windows PowerShell logs
- Kali Linux
- `journalctl`
- KSystemLog
- PowerShell
- Splunk research
- Base64 analysis

#### Skills demonstrated

- Log analysis
- Event correlation
- Incident investigation
- Account-management auditing
- Privilege-escalation detection
- PowerShell-event analysis
- Cross-platform security monitoring
- Digital-forensics documentation

[View the Cross-Platform Log Analysis project](REPLACE-WITH-REPOSITORY-URL)

---

### 3. Network Traffic Analysis and Intrusion Detection

This project examined packet-level network activity using Snort and
Wireshark in an authorized cyber range.

Snort was configured on a Windows virtual machine to capture traffic
generated from a Kali Linux system. The resulting packet capture was opened
in Wireshark and reviewed for ICMP activity, a Netcat connection attempt, and
an Nmap TCP SYN scan.

The project also explored Snort rule structure and included educational
custom rules associated with suspicious SMB/NTLM and HTTP authentication
activity.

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
- Kali Linux
- Windows
- Nmap
- Netcat
- ICMP
- TCP
- SMB
- HTTP and HTTPS

#### Skills demonstrated

- Packet capture
- Protocol analysis
- Intrusion detection
- TCP flag interpretation
- Port-scan identification
- Wireshark analysis
- Snort configuration
- Signature-based detection
- IDS rule development
- Security-event interpretation

[View the Network Traffic Analysis and Intrusion Detection project](REPLACE-WITH-REPOSITORY-URL)

## Project Summary

| Project | Primary Tools | Focus |
|---|---|---|
| Network Discovery and Port Analysis | Nmap, Ping, Windows, Kali Linux | Host discovery, connectivity, ports, and services |
| Cross-Platform Log Analysis | Event Viewer, KSystemLog, journalctl, PowerShell | Account activity, privileges, event correlation, and cleanup behavior |
| Network Traffic Analysis and Intrusion Detection | Wireshark, Snort, Nmap, Netcat | Packet analysis, reconnaissance detection, and IDS rules |

## Ethical Use

All scanning, packet generation, log analysis, and intrusion-detection
testing represented in this portfolio was completed in authorized academic
cyber-range environments.

Security tools and techniques should only be used on systems and networks
where explicit authorization has been granted.

## Limitations

These projects were completed as academic exercises in controlled
environments.

The observed activity was intentionally generated for analysis and does not
represent a confirmed real-world intrusion. Custom detection rules and
security interpretations are educational examples and would require
additional testing, validation, and tuning before production use.

Raw logs, unrestricted scripts, complete packet captures, credentials, and
other potentially sensitive lab materials are not included in the public
portfolio.

## About This Portfolio

This portfolio was created to demonstrate applied cybersecurity skills
through documented academic projects.

The emphasis is placed on explaining what was performed, how the evidence
was interpreted, why the activity matters from a security perspective, and
what limitations apply to the conclusions.
