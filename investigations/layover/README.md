
# Hack The Box Layover — Network Security Investigation

## 1. Investigation Overview

This case study documents a practical network security investigation conducted in the authorised Hack The Box Layover laboratory.

The investigation focused on network reconnaissance, service enumeration, traffic analysis, authentication behaviour, and security observations.

## 2. Investigation Environment

| Component | Description |
|---|---|
| Platform | Hack The Box |
| Lab Target | Layover |
| Operating System | Kali Linux |
| Virtualisation | VirtualBox |
| Network Connection | HTB VPN |
| Investigation Type | Controlled Network Security Assessment |

## 3. Tools Used

- Kali Linux
- Nmap
- tcpdump
- Wireshark
- Netcat
- curl
- Chromium Developer Tools
- SSH and Linux networking utilities

## 4. Investigation Activities

### Phase 1 — Network Connectivity

- Established connectivity to the authorised lab.
- Configured Kali Linux and the VPN connection.
- Tested network accessibility and connectivity.
- Investigated routing and network interface behaviour.

### Phase 2 — Reconnaissance

- Performed network scanning using Nmap.
- Identified accessible network services.
- Examined SSH and HTTP/HTTPS service availability.
- Recorded scanning observations.

### Phase 3 — Network Traffic Analysis

- Captured network traffic using tcpdump.
- Examined HTTP communications.
- Observed plaintext test login traffic.
- Documented potential security risks.

### Phase 4 — Authentication and Sessions

- Examined web login behaviour.
- Inspected browser cookies using Chromium DevTools.
- Observed session changes during sign-out.
- Investigated RDP login and logout behaviour.

### Phase 5 — Internal Network Investigation

- Tested internal SSH connectivity.
- Examined network routing.
- Documented service accessibility and observations.

## 5. Skills Demonstrated

- Network Reconnaissance
- Port Scanning
- Service Enumeration
- Network Traffic Analysis
- HTTP Security Investigation
- Authentication and Session Analysis
- Linux Networking
- Technical Documentation

## 6. Investigation Findings

Verified observations and selected sanitised screenshots will be documented in a separate findings file.

## 7. Scope and Limitations

The investigation was conducted in an authorised laboratory environment.

Successful exploitation, privilege escalation, or full system compromise is not claimed.

The documentation reflects the investigation activities actually performed and the evidence available.

## 8. Professional Learning Outcomes

This investigation developed practical skills in network security testing, traffic analysis, technical troubleshooting, and security documentation.

These skills are relevant to SOC Analysis, Cybersecurity Analysis, Network Security, and Incident Response.

---

**Security Notice**

Sensitive credentials, authentication cookies, restricted lab information, and confidential assessment materials are excluded from public documentation.
