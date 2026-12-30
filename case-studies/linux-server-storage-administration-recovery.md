# Linux Server Storage Administration & Recovery

**Status:** Documented learning and troubleshooting experience  
**Project type:** Personal homelab operations  
**Focus:** Linux storage, RAID concepts, filesystem administration, virtualisation storage and recovery planning

## Overview

I have worked with Linux server storage in a personal homelab environment, including filesystem setup, virtualisation storage and troubleshooting following an unexpected power interruption. This write-up captures the operational lessons without exposing device serial numbers, internal host details or configuration exports.

The work reinforced that storage availability depends on more than whether a disk is detected: controller state, array health, filesystem consistency, mount configuration and service dependencies all need to be checked.

## Technologies and concepts

- Linux server administration.
- Proxmox storage configuration.
- ZFS pool creation and basic properties.
- ext4 filesystem and mount management.
- RAID concepts and hardware RAID controller administration.
- SMART health information and disk diagnostics.
- Storage availability for virtual machines and server workloads.

## Troubleshooting approach

When storage becomes unavailable or a server fails to recognise expected volumes, I use a staged process:

1. **Establish the scope:** Identify which hosts, disks, arrays, filesystems and services are affected.
2. **Inspect hardware and controller state:** Confirm the controller detects the physical devices and review array status before changing anything.
3. **Check operating-system visibility:** Inspect block devices, partitions, filesystem signatures and kernel messages.
4. **Review filesystem and mount state:** Confirm expected filesystems, UUID references and mount points.
5. **Assess data safety:** Avoid formatting, initialising or rebuilding an array until the existing data state and recovery options are understood.
6. **Restore deliberately:** Apply the appropriate recovery or rebuild procedure only after confirming the intended target and backup position.
7. **Validate:** Check filesystem health, expected capacity, mount persistence and dependent service access.

## Lessons learned

- An operating-system update or reboot is not a substitute for checking controller and array health.
- Rebuilding or recreating storage can destroy data; identify the existing layout before making changes.
- RAID improves availability in some failure scenarios but is not a backup.
- SMART warnings should be treated as evidence for further investigation, not ignored because a disk is still visible.
- Storage changes should be followed by mount and service validation.
- Recovery notes should record what was checked, what changed and what remains uncertain.

## Evidence and future improvements

To make this case study more useful as a technical portfolio item, I intend to add sanitised evidence after reviewing the final rebuilt environment:

- A high-level storage topology diagram.
- A table of storage roles and filesystem types.
- A sample read-only diagnostic workflow.
- A recovery checklist and validation results.
- A short explanation of backup and restore testing.

No disk serial numbers, internal paths, hostnames, raw logs or controller exports are included.

## Security and privacy

This document deliberately avoids identifying storage devices or exposing infrastructure details. Future screenshots and command output will be reviewed and sanitised before publication.

## Portfolio note

This is a personal homelab administration and troubleshooting write-up. It demonstrates practical learning around Linux storage and recovery planning; it is not a claim of certified data-recovery expertise or guaranteed recovery outcomes.
