# Homelab Infrastructure & Network Redesign

**Status:** In progress  
**Project type:** Personal infrastructure and cybersecurity lab  
**Focus:** Virtualisation, Linux administration, network segmentation, service operations and security monitoring

## Overview

I use a self-managed homelab to practise infrastructure administration and network security in a controlled environment. The environment has been used to explore virtualisation, containerised services, storage management, DNS filtering, reverse proxying, network segmentation and endpoint monitoring.

The network and server environment are currently being redesigned and rebuilt. This write-up describes the technologies and engineering areas I have worked with; it is not a claim that every component listed below is currently deployed or in its final configuration.

## Technical areas explored

### Virtualisation and Linux administration

- Proxmox VE for host and virtual machine management.
- Linux server administration and LXC container workloads.
- Storage administration using ZFS pools and ext4-backed storage.
- Service deployment, maintenance and troubleshooting.

### Networking and security

- VLAN-based network segmentation for separating trusted, IoT, server and security-related workloads.
- Firewall policy review, NAT cleanup and inter-VLAN access control.
- DNS filtering and local name resolution using AdGuard Home.
- Network management and wireless infrastructure using UniFi.
- Reverse proxy design using Traefik.

### Monitoring and security operations

- Wazuh agent deployment and endpoint monitoring in a lab context.
- Log review and troubleshooting across Linux and network services.
- Interest in improving operational visibility and alert triage through monitoring and SIEM practices.

## Engineering work and lessons

The lab has provided practical experience with:

- Planning IP addressing and VLAN boundaries before implementing network changes.
- Separating management access from workload traffic.
- Reviewing firewall and NAT rules to remove obsolete configurations.
- Managing mixed storage, filesystem and virtualisation requirements.
- Diagnosing service and storage problems after an unexpected power interruption.
- Treating infrastructure changes as staged work: inspect, back up, change, validate and document.

## Current status and next steps

The current priority is to complete the network redesign and rebuild the servers using the existing hardware and service inventory. No additional infrastructure is being introduced just to expand this portfolio.

The case study will be updated after the rebuild with:

1. A sanitised logical network diagram.
2. A validated VLAN and access-control matrix.
3. A high-level Proxmox and storage architecture.
4. Tested service and monitoring descriptions.
5. Evidence-based outcomes and troubleshooting notes.

## Security and privacy

Internal IP ranges, hostnames, firewall exports, credentials, tokens, private keys and other operational details are intentionally excluded. Any screenshots, configuration examples or diagrams added later will be reviewed and sanitised before publication.

## Portfolio note

This is a personal learning and engineering project. It demonstrates practical work and ongoing development, not a commercial managed service or a claim of enterprise production deployment.
