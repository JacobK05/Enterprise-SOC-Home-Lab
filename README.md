# Enterprise Security Operations Home Lab

**Status: planning and scaffold.** The infrastructure, investigations, and analyzer are proposed; no implementation or findings are claimed yet.

## Goal
Simulate a small company's IT environment and build centralized security monitoring around it.

## Planned environment
A Windows 11 Pro host with Ryzen 7 7700X and 32 GB RAM runs VirtualBox. A dedicated host-only lab network is planned, with temporary NAT for downloads and updates.

Starting allocations: Wazuh/Ubuntu 4 vCPU, 8 GB RAM, 150 GB; Windows Server/AD 2 vCPU, 4 GB, 80 GB; Windows 11 workstation 2 vCPU, 6 GB, 100 GB; Ubuntu server 2 vCPU, 2 GB, 50 GB. These are planned, not verified.

## Roadmap
Virtualization and networking; Wazuh; Active Directory and fictional employee accounts; endpoint monitoring and log collection; simulated investigations; Python automation; GitHub documentation and demonstration.

## Repository guide
Architecture contains the network design; Documentation holds installation and configuration records; Investigations holds reports; Scripts contains the planned analyzer; Screenshots and Sample-Logs hold sanitized evidence.

Record each investigation's scope, timeline, evidence, findings, remediation recommendations, and lessons learned. Review screenshots and logs for credentials and sensitive information before sharing.
