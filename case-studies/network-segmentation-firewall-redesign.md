# Network Segmentation & Firewall Redesign

**Status:** In progress  
**Project type:** Personal homelab networking project  
**Focus:** VLAN design, routing, firewall policy, DNS and operational troubleshooting

## Overview

I am redesigning the network architecture for my personal homelab while rebuilding the associated servers. The goal is to make the environment easier to understand, safer to operate and simpler to maintain without introducing additional infrastructure.

The design separates the physical and virtualisation management network from workloads that use dedicated VLANs. This allows server management traffic and guest workloads to have different network boundaries and access policies.

This is an in-progress engineering project. The sections below describe the design objectives and work areas; they should not be read as confirmation that the final configuration has been deployed.

## Environment and technologies

The work involves an existing homelab environment built around:

- Netgate firewall infrastructure for routing and policy enforcement.
- Proxmox hosts, with management connectivity separated from VLAN-backed virtual machine and container networks.
- Managed switching and UniFi network equipment.
- AdGuard Home for DNS filtering and local name resolution.
- Traefik as the selected reverse-proxy platform.

No additional network services or hardware are being introduced for this project.

## Design objectives

### Segmentation

- Separate trusted home devices, IoT devices, server workloads and security-related systems into appropriate network zones.
- Keep Proxmox host management on the management LAN while assigning guest workloads to their intended VLANs.
- Define permitted inter-VLAN communication deliberately rather than allowing broad access by default.
- Keep network names, addressing and firewall policy consistent and documented.

### Routing and firewall policy

- Review DHCP scopes, static mappings and gateway configuration as part of the addressing redesign.
- Audit existing NAT rules and remove obsolete entries that refer to retired network segments or services.
- Review access rules between VLANs, including rules needed for administration and required service communication.
- Avoid unnecessary floating rules and keep policy organised by interface and purpose.

### DNS

- Use the existing AdGuard Home deployment as the DNS filtering and resolution service.
- Review how DNS is provided to each network segment.
- Ensure clients can resolve the services they are permitted to access.
- Keep DNS policy aligned with the network segmentation model.

## Engineering work

The redesign has involved reviewing and rationalising existing configuration rather than adding more components. Key tasks include:

1. Establishing the intended VLAN and IP-addressing structure.
2. Identifying legacy VLAN and NAT configuration that is no longer in use.
3. Reviewing DHCP and static-address assignments.
4. Checking which workloads use the management LAN and which use tagged VLAN networks.
5. Removing obsolete service-specific NAT entries where they are no longer required.
6. Validating DNS reachability and permitted service paths after changes.

## Validation approach

Changes are intended to be applied incrementally and verified with practical tests:

- Confirm each network receives the correct address, gateway and DNS settings.
- Test connectivity within each VLAN.
- Test only the required cross-VLAN paths.
- Confirm management access remains available during network changes.
- Check firewall logs when an expected connection fails.
- Verify that DNS resolution and reverse-proxy access work only along intended paths.
- Recheck the ruleset for obsolete or overly broad entries.

## Current status and next steps

The network is being redesigned alongside the server rebuild. The final VLAN list, addressing plan, access-control matrix and DNS behaviour must be validated before this case study can be marked complete.

The next documentation update will include:

1. A sanitised logical network diagram.
2. A VLAN purpose and trust-boundary table.
3. A high-level inter-VLAN access matrix.
4. A description of the final DNS design.
5. Before-and-after validation results, with sensitive details removed.

## Security and privacy

This public write-up intentionally excludes internal IP ranges, VLAN identifiers, hostnames, public IP addresses, firewall exports, credentials, VPN details and other operational information. Any future diagrams or screenshots will be sanitised before publication.

## Portfolio note

This is a personal homelab engineering project demonstrating network planning, segmentation, firewall administration and troubleshooting. It is not a claim of a production enterprise network or a completed final deployment.
