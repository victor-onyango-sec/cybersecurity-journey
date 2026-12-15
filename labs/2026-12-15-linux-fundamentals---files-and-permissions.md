# Linux fundamentals - files and permissions
**Date:** 2026-12-15 | **Platform:** own lab | **Difficulty:** Foundational
**Link:** n/a

## Objective
Build command-line fluency for engagement work: navigate, organise evidence folders and control file access

## Tools used
bash, ls, cd, mkdir, cp, mv, grep, chmod, sudo

## Method
Created a client folder structure, wrote a scope file, copied it to an evidence folder, searched it with grep and restricted it with chmod 600

## Findings
Files are created readable by group and others by default, which is too open for scope documents and credentials

## Attacker's view
A compromised low-privilege account could read scope documents, credentials or keys

## Detection
Audit permissions with ls -l and find, and use file integrity monitoring on sensitive paths

## Remediation
Apply least privilege with chmod 600 or 640, set a restrictive umask and limit sudo

## What I learned
Permissions are a first-line access control, and sudo should be used only for the one command that needs it

## Commands and output
```bash
mkdir -p ~/clients/TestClient/{scope,recon,scans,evidence,report}
cd ~/clients/TestClient/scope
echo "In scope: 10.10.10.5 (lab machine only)" > scope.txt

ls -l scope.txt
-rw-rw-r-- 1 kali kali 40 Dec 15 06:38 scope.txt    # default: group and others can read

chmod 600 scope.txt
ls -l scope.txt
-rw------- 1 kali kali 40 Dec 15 06:38 scope.txt    # now owner-only

whoami
kali
sudo whoami
root                                                # sudo runs one command as administrator
```
