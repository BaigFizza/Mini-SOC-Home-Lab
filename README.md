
# Mini SOC Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Project](https://img.shields.io/badge/Project-Collaborative-blue)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity-green)

## Project Overview

This is an ongoing collaborative Security Operations Center (SOC) home lab designed to develop practical cybersecurity skills through a simulated security monitoring environment.

The project focuses on endpoint monitoring, vulnerability detection, network communication, security configuration, and role-based access control (RBAC).

## Tools & Technologies

- Wazuh
- Oracle VirtualBox
- Ubuntu Linux
- WireGuard VPN (planned)
- NIST Cybersecurity Framework (reference)

## Lab Architecture

The lab consists of a central SOC system and a client machine configured to communicate with each other.

The objective is to monitor endpoint activities, analyze security events, and identify potential vulnerabilities using Wazuh.

## Current Progress

- [x] Virtual lab environment setup
- [x] Ubuntu virtual machine configuration
- [x] Wazuh installation
- [x] Wazuh Manager, Indexer, and Dashboard setup
- [x] Server and client communication
- [x] Role-based access control configuration
- [x] Read-only SOC Analyst role and user mapping
- [ ] Further endpoint monitoring and testing
- [ ] Vulnerability analysis
- [ ] Security alert investigation
- [ ] Incident response simulations
- [ ] NIST Cybersecurity Framework alignment

## Skills Being Developed

- Security Information and Event Management (SIEM)
- Linux system administration
- Network configuration and troubleshooting
- Identity and access management
- Role-based access control
- Endpoint security monitoring
- Vulnerability analysis
- Security operations
- Technical documentation
- Team collaboration


## Screenshots & Technical Documentation

### 1. Wazuh Installation and Configuration

Our lab uses Wazuh as a centralized security monitoring platform. The installation includes the Wazuh Manager, Indexer, Filebeat, and Dashboard components.

![Wazuh Installation](01-wazuh-installation.png)

### 2. Role-Based Access Control (RBAC)

We configured security role mappings to separate administrative privileges from read-only analyst access, following the principle of least privilege.

![Role Mapping](02-role-mapping.png)

### 3. Read-Only SOC Analyst Role

We configured a read-only SOC Analyst role and mapped a user to that role as part of our access control configuration.

![SOC Analyst Role](03-readonly-analyst-role.png)

Additional endpoint monitoring, vulnerability analysis, security alerts, and incident investigation screenshots will be added as the project progresses.

Sensitive information has been removed from the screenshots for security purposes.


## Contributors

- Fizza Baig
- Precious Webb

## Project Status

This project is currently in development. Additional configurations, security testing, screenshots, and findings will be documented as the project progresses.

This lab is intended for educational purposes within a controlled environment.
