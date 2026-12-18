
# Progress log

| Date | Platform | Room | Difficulty | Tools |
|---|---|---|---|---|
| 2026-12-15 | own lab | [Linux fundamentals - files and permissions](00-foundations/2026-12-15-linux-fundamentals---files-and-permissions.md) | Foundational | bash, ls, cd, mkdir, cp, mv, grep, chmod, sudo |
| 2026-12-15 | own lab | [Passive reconnaissance - WHOIS, DNS and email security](01-network-reconnaissance/2026-12-15-passive-reconnaissance-whois-dns-and-email-security.md) | Foundational | whois, dig |
| 2026-12-17 | own lab | [Gobuster directory enumeration and HTTP validation](02-web-application-security/2026-12-17-gobuster-directory-enumeration-and-validation.md) | Foundational | gobuster, curl, HTTP |

---

# Integrated Project Development Tracker

**Master plan:** [PROJECT-MASTER-PLAN.md](PROJECT-MASTER-PLAN.md)

**Current phase:** Phase 1 - Project and Workstation Foundation

**Project status:** In progress

## Project milestones

| Date | Milestone | Status |
|---|---|---|
| 2026-12-18 | Established integrated cybersecurity, GRC and application development master plan | Created and structurally verified |
| 2026-12-18 | Reviewed existing repository structure and README | Initial review completed |
| 2026-12-18 | Inspected GRC workbook structure | Initial inspection completed; detailed audit pending |
| 2026-12-18 | Completed and published Gobuster custom-wordlist extension scan with validated evidence | Committed and pushed: 181a2da |

## Outstanding work

- [x] Complete master-plan review and verification.
- [ ] Update and review repository navigation and README.
- [x] Document and publish the Gobuster custom-wordlist extension scan and supporting evidence.
- [ ] Continue Gobuster status-code filtering and exclusions.
- [ ] Finalise repository licensing boundaries and implementation.
- [ ] Review Kali workstation configuration and backup procedures.
- [ ] Audit the GRC workbook using a separate working copy.
- [ ] Design the technical security and GRC integration.
- [ ] Develop the engineering workstation architecture progressively.

## Current working checkpoint

The Gobuster custom-wordlist extension scan identified and independently
validated `admin/index.html` and `uploads/readme.txt` in the authorised
local lab. The report and raw scan evidence have been committed and pushed
to GitHub in commit `181a2da`.

The IP addresses and ports learning note dated 2026-12-17 remains an
untracked repository file and must be preserved and reviewed before staging.

## Progress management rules

- Update this tracker when a milestone is actually completed and verified.
- Keep unfinished tasks visible until their completion is confirmed.
- Preserve historical learning records.
- Refer to PROJECT-MASTER-PLAN.md for the overall project direction.
- Record material changes to project scope or decisions in the master plan.

---

## Resume Checkpoint

**Last verified activity:** Completed, documented, committed and successfully pushed the Gobuster custom-wordlist extension scan and its raw evidence.

**Git commit:** `181a2da` — Extend Gobuster lab with custom wordlist evidence.

**Git status:** Local `main` and GitHub `origin/main` are synchronised. Two local backup files and the IP-addresses and ports learning note remain untracked. Do not stage backup files.

**Current phase:** Phase 1 - Project and Workstation Foundation, with practical cybersecurity training continuing alongside repository improvements.

**Current practical topic:** Gobuster directory and file enumeration.

**Verified Gobuster findings:**
- `/admin/index.html` — HTTP 200, 16 bytes.
- `/uploads/readme.txt` — HTTP 200, 17 bytes.
- Both findings independently validated using `curl`.
- Raw scan evidence is preserved in `02-web-application-security/evidence/2026-12-18-custom-wordlist-extension-scan.txt`.
- No authentication bypass or exploitable vulnerability was demonstrated.

**Files and records:**
- `PROJECT-MASTER-PLAN.md` — committed and published.
- `PROGRESS.md` — current project tracker and resume checkpoint.
- `02-web-application-security/2026-12-17-gobuster-directory-enumeration-and-validation.md` — Gobuster report.
- `02-web-application-security/evidence/` — supporting screenshots and scan evidence.
- `notes/2026-12-17-ip-addresses-and-ports.md` — untracked learning note, preserved for review.
- Local backup files — retained locally and excluded from publication.

**Completed activities:**
- [x] Created and reviewed the integrated cybersecurity, GRC and application development master plan.
- [x] Established the six project pillars and eight development phases.
- [x] Established the Integrated Project Development Tracker and Resume Checkpoint procedure.
- [x] Published the master plan and progress tracker.
- [x] Completed and documented the Gobuster custom-wordlist extension scan.
- [x] Independently validated the discovered files using `curl`.
- [x] Preserved raw scan output and verified its SHA256 evidence hash.
- [x] Committed and pushed the Gobuster report and evidence in commit `181a2da`.
- [x] Agreed to include a professional WhatsApp contact section in the README during the README improvement stage.
- [x] Established the workflow of publishing significant technical milestones to GitHub and preparing corresponding LinkedIn posts for review and approval.

**Outstanding tasks:**
- [ ] Review the IP-addresses and ports learning note before staging it separately.
- [ ] Capture an additional screenshot of the custom-wordlist exercise if useful.
- [ ] Continue Gobuster training: status-code filtering, response-size exclusions, false positives and result validation.
- [ ] Progress through Nmap, DNS reconnaissance, Burp Suite, web application testing and OWASP vulnerabilities in authorised labs.
- [ ] Continue defensive training in Wireshark, SIEM, log analysis, detection and incident response.
- [ ] Build original scripts, repeatable workflows and evidence-driven security projects.
- [ ] Connect validated technical findings to risk assessments, ISO 27001 controls and Kenya DPA obligations where applicable.
- [ ] Develop the professional portfolio and prepare for suitable cybersecurity job applications as skills and evidence grow.
- [ ] Improve README and repository navigation, including the approved WhatsApp contact section.
- [ ] Finalise repository licensing boundaries and implementation.
- [ ] Review Kali workstation configuration and backup procedures.
- [ ] Audit the GRC workbook using a separate working copy.
- [ ] Develop the engineering workstation and integrated application progressively.
- [ ] Prepare and review a professional LinkedIn post for the completed Gobuster milestone.

**Exact next action:** Inspect the installed Gobuster v3.8.2 directory-mode help and begin learning status-code filtering and false-positive control using the authorised local lab.

**Publication workflow:** For each significant completed technical milestone, validate the work, document and publish it to GitHub, prepare a corresponding LinkedIn post, review it together, obtain explicit approval before publication, and record the post URL here.

**Session rule:** Update this checkpoint at the end of every working session. Record verified progress, unfinished tasks, important decisions and the exact next action.
