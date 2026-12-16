# Lab Build: Isolated Kali Linux Environment for Offensive Testing and Defensive Analysis

**Date:** 2026-12-15 | **Platform:** VMware Workstation Pro on Windows 11 | **Guest:** Kali Linux (rolling), core tool bundles

## Objective
Build a controlled, repeatable environment for authorised testing, and for studying the same activity from the defender's side: what an attack looks like, what evidence it leaves, and which controls stop it. Targets are limited to TryHackMe and intentionally vulnerable VMs of my own.

## Environment
| Component | Detail |
|---|---|
| Host | Intel Core i7-1195G7, 8 GB RAM, hardware virtualisation enabled |
| Hypervisor | VMware Workstation Pro |
| Guest | Kali Linux (rolling), official image sourced from kali.org |
| VM resources | 4 GB RAM, 2 processors × 2 cores (4 vCPUs) |
| Networking | NAT, so the guest is not directly exposed to the local network |
| Toolset | Kali core tool bundles (kali-tools-top10 and selected category groups); one large optional exploit-archive package skipped to conserve bandwidth |

## Build summary
1. Validated host capacity and confirmed virtualisation support before provisioning
2. Deployed the official Kali VMware image and sized the VM for an 8 GB host
3. Updated the base system before adding tooling, to avoid dependency conflicts
4. Installed the core Kali tool bundles, plus the guest tools package for display and input integration

## Issues and root-cause analysis
| Symptom | Root cause | Resolution |
|---|---|---|
| No outbound connectivity (ICMP "host unreachable" to 8.8.8.8) | Guest network state not initialised | Restarted NetworkManager; verified with ICMP and DNS resolution tests |
| SHA256 mismatches on several .deb packages | Apt rejected files that did not match repository metadata. In one case, a mobile carrier's captive portal returned an HTML page in place of a package over plain HTTP | Re-fetched with `--fix-missing`; HTTPS apt sources identified as the mitigation |
| Install interrupted by power loss mid-transaction | Unclean shutdown during package operations | Recovered with `dpkg --configure -a`; resumed from cached archives without re-downloading |
| Metered, unstable link for a roughly 10 GB install | Bandwidth constraint | Relied on apt's resumable cache and retry logic instead of restarting |

## Defender's view
| Observation | Security control it illustrates |
|---|---|
| Apt rejected packages whose SHA256 did not match signed repository metadata | Integrity verification and supply-chain protection |
| A carrier captive portal replaced package content on plain HTTP | Enforce HTTPS and verified sources; plain-HTTP updates can be altered in transit |
| Guest runs on NAT, separate from the local network | Network segmentation; limits exposure of a machine holding offensive tools |
| Interrupted install recovered from cached state | Recoverability and change control |
| Snapshot is stored on the same disk as the VM | A snapshot is not a backup; offline copies are needed for real recovery |

## Operating rules
- Test only systems I own or am explicitly authorised in writing to test
- Keep raw session logs, credentials and any client data out of public repositories
- Version-control notes and write-ups, never loot or secrets

## Key takeaways
- Package-manager integrity checks are a real control: they rejected corrupted or altered files in the hash-mismatch failures above
- Plain-HTTP downloads on untrusted networks can be altered or replaced in transit, so transport security matters even for official repositories
- Resumable, recoverable processes keep a lab dependable on an unreliable connection

## Planned
- Change default credentials, switch apt sources to HTTPS, and keep the guest patched
- Capture a clean baseline snapshot and take an offline backup of the VM
- Work through structured TryHackMe paths (SOC Level 1 and Jr Penetration Tester), publishing a write-up for each room covering method, detection and remediation
- Build a vulnerable-VM lab for web application and network testing
