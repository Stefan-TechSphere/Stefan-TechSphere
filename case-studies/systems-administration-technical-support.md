# Systems Administration & Technical Support

**Status:** Ongoing professional practice and homelab development  
**Project type:** Systems administration and troubleshooting portfolio  
**Focus:** Windows, Linux, endpoint support, service troubleshooting and operational documentation

## Overview

My IT work and personal lab experience cover technical support, Windows administration, Linux server administration and infrastructure troubleshooting. This case study describes the methods and technical areas I work with, without disclosing employer, client or internal environment information.

My approach is to identify the affected layer, gather evidence, test the most likely causes, make controlled changes and verify the outcome. I aim to document both the resolution and the reasoning so that similar problems can be diagnosed consistently.

## Technical areas

### Windows administration and support

Areas of practical work and continued development include:

- Windows endpoint troubleshooting and configuration.
- User access and permissions troubleshooting.
- Remote connectivity and Remote Desktop diagnostics.
- DNS and name-resolution troubleshooting.
- Understanding the relationship between endpoint configuration, network connectivity and directory or cloud identity.
- Reviewing system behaviour and relevant logs when an issue is not explained by the user-facing symptom.

### Linux administration

Homelab and server administration work includes:

- Ubuntu Server installation and maintenance.
- User and group administration, including sudo access.
- Package management and system updates.
- SSH-based administration and service troubleshooting.
- Filesystem and storage administration.
- Managing Linux workloads on virtualised infrastructure.

### Infrastructure troubleshooting

Issues are approached systematically across the relevant layers:

1. **Scope:** Establish which users, devices or services are affected.
2. **Connectivity:** Check link, addressing, gateway, routing and reachability.
3. **Name resolution:** Confirm DNS records, resolver settings and lookup behaviour.
4. **Service:** Check whether the target service is running and listening as expected.
5. **Access:** Review authentication, permissions and firewall policy.
6. **Evidence:** Use logs and repeatable tests to isolate the fault.
7. **Validation:** Confirm the original use case works after the change and record any remaining limitations.

## Examples of troubleshooting areas

The following are representative technical areas from my support and homelab work. They are not presented as client case reports, and no customer or employer information is included.

| Area | Investigation focus |
|---|---|
| Windows remote access | Separate DNS resolution, network reachability, port availability and authentication issues |
| Linux privilege management | Verify local account membership and sudo access |
| Linux server storage | Investigate filesystem, disk and storage availability after an interruption |
| Network services | Trace dependencies between VLAN access, DNS resolution, firewall rules and application reachability |
| Virtualised workloads | Distinguish host management connectivity from guest VM or container networking |

## Operational principles

- Make one change at a time where practical.
- Prefer read-only checks before configuration changes.
- Preserve a recovery path before changing network or remote-access settings.
- Avoid exposing credentials, customer data or internal infrastructure details.
- Validate the actual user-facing outcome, not just a successful command.
- Record assumptions and distinguish confirmed causes from hypotheses.

## Further evidence to add

This case study is a high-level overview. It will be strengthened with reviewed, sanitised examples such as:

- A Windows DNS and remote-access troubleshooting walkthrough.
- A Linux user and sudo administration example.
- A server storage recovery and validation write-up.
- A repeatable service-health checklist.

Each example will include the symptom, investigation, evidence, resolution, validation and lessons learned. Sensitive logs, usernames, addresses, domains and customer information will be excluded.

## Security and privacy

No client names, employer systems, internal addresses, account details, credentials, private keys, screenshots or raw logs are included. Any future evidence will be sanitised and checked before publication.

## Portfolio note

This page documents professional support experience and personal infrastructure practice at a high level. It does not claim a particular certification, seniority level, enterprise deployment or resolution outcome where supporting evidence has not been published.
