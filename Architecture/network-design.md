# Proposed network design

This is a plan, not a record of deployment. Verify addresses, isolation and connectivity during setup.

```mermaid
flowchart TD
Host["Windows 11 Pro host"] --> Network["VirtualBox host-only lab network"]
Network --> Wazuh["Wazuh SIEM - 192.168.56.10"]
Network --> DC["Domain controller - 192.168.56.20"]
Network --> Win["Employee workstation - 192.168.56.30"]
Network --> Linux["Ubuntu server - 192.168.56.40"]
DC -. "security logs" .-> Wazuh
Win -. "security logs" .-> Wazuh
Linux -. "security logs" .-> Wazuh
```

Temporary NAT is planned for updates; host-only networking is intended to keep the lab separate from the physical network.
