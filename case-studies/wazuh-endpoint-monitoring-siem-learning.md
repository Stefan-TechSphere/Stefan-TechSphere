# Wazuh Endpoint Monitoring & SIEM Learning

**Status:** Practical learning project  
**Project type:** Personal cybersecurity lab  
**Focus:** Endpoint telemetry, centralised monitoring, alert review and security operations fundamentals

## Overview

I have used Wazuh in a homelab context to gain practical exposure to endpoint monitoring and centralised security visibility. The work included deploying Wazuh agents to a small group of systems, including a FreeBSD endpoint, and learning how endpoint telemetry can support security monitoring.

This project is a learning environment, not a managed SOC service. It is intended to build familiarity with the operational workflow behind SIEM and endpoint detection: collecting events, reviewing alerts, investigating context and documenting findings.

## Technical scope

- Wazuh manager and agent architecture.
- Agent deployment and endpoint connectivity.
- Monitoring a small mixed operating-system environment.
- Reviewing endpoint events and security alerts.
- Understanding how host telemetry can support detection and investigation.

## Practical learning

The lab provides experience with the following activities:

1. Installing and registering agents on endpoints.
2. Checking agent connectivity and reporting status.
3. Reviewing generated security events and alert context.
4. Distinguishing routine system activity from events that warrant further investigation.
5. Using logs and endpoint context to form an initial assessment.
6. Recording observations and identifying what additional evidence would be needed.

## SOC workflow being developed

The practical workflow I am working towards is:

1. **Triage:** Identify the alert, severity and affected endpoint.
2. **Context:** Review the event details, timestamp, user and host context where available.
3. **Validation:** Correlate related events and determine whether the activity is expected.
4. **Assessment:** Record a reasoned initial conclusion and remaining uncertainty.
5. **Response:** Identify safe containment or remediation options appropriate to the scenario.
6. **Documentation:** Record evidence, actions, outcome and lessons learned.

The presence of an alert is not, by itself, proof of compromise. Findings should be supported by evidence and clearly distinguish confirmed facts from hypotheses.

## Current development focus

The next stage is to strengthen practical alert-handling skills through documented, controlled exercises:

- Explain selected Wazuh alerts and the evidence behind their interpretation.
- Document false-positive analysis and tuning decisions.
- Build a repeatable triage template.
- Practise incident timelines and evidence handling.
- Record measurable outcomes only after exercises have been completed and validated.

## Security and privacy

This public case study excludes internal hostnames, IP addresses, agent keys, credentials, tokens, raw logs and endpoint-identifying information. Any screenshots, event examples or configuration excerpts will be sanitised before publication.

## Portfolio note

This is a personal SIEM and security-monitoring learning project. It demonstrates hands-on exposure to Wazuh and endpoint telemetry, while recognising that advanced detection engineering and incident response are ongoing development areas.
