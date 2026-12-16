# Passive reconnaissance - WHOIS, DNS and email security
**Date:** 2026-12-15 | **Platform:** Own lab | **Difficulty:** Foundational
**Link:** n/a

## Objective
Collect public information about a public domain (nmap.org) without touching its systems, and assess its email-spoofing protection

## Tools used
whois, dig

## Method
Queried WHOIS for registration data, then DNS for name servers, mail servers and TXT records, and cross-checked results using two independent sources

## Findings
Domain registered since 1999 with a registrar lock and hidden owner details, name servers run by Linode, mail on Google Workspace, SPF present ending in soft fail, and no DMARC record published

## Attacker's view
Identify the mail provider and trusted senders to craft convincing phishing, and exploit the missing DMARC policy to spoof the domain more easily

## Detection
Monitor for lookalike domains and spoofed mail, and use DMARC aggregate reports to see who sends mail claiming to be the domain

## Remediation
Publish DMARC starting at p=none with reporting, move to quarantine then reject, enable DKIM, replace the discouraged ptr in SPF and consider moving from soft fail to hard fail

## What I learned
Passive recon needs no access to the target, and confirming each finding across two sources separates facts from guesses

## Commands and output
All queries are passive: public WHOIS and DNS data only, nothing sent to the target's own systems.

```bash
$ dig nmap.org
nmap.org.      5   IN   A   50.116.1.184          # server IPv4 address

$ whois nmap.org
Registrar: Dynadot Inc
Creation Date: 1999-01-18T05:00:00Z                # domain is about 27 years old
Registry Expiry Date: 2032-01-18T05:00:00Z
Domain Status: clientTransferProhibited            # registrar lock is on
Name Server: ns1.linode.com ... ns5.linode.com     # five name servers
DNSSEC: unsigned
Registry Domain ID: REDACTED                       # owner details hidden

$ dig nmap.org NS +short
ns3.linode.com.
ns1.linode.com.
ns2.linode.com.
ns5.linode.com.
ns4.linode.com.                                    # same five as WHOIS: confirmed

$ dig nmap.org MX +short
1 ASPMX.L.GOOGLE.COM.
5 ALT1.ASPMX.L.GOOGLE.COM.
5 ALT2.ASPMX.L.GOOGLE.COM.
10 ASPMX2.GOOGLEMAIL.COM.
10 ASPMX3.GOOGLEMAIL.COM.                          # mail runs on Google Workspace

$ dig nmap.org TXT +short
"google-site-verification=<code omitted>"
"v=spf1 a mx ptr ip4:50.116.1.184 ip6:2600:3c01::f03c:91ff:fe98:ff4e ip6:2600:3c01:e000:3e6::6d4e:7061 include:_spf.google.com ~all"
                                                   # SPF present, soft fail (~all), uses discouraged ptr

$ dig _dmarc.nmap.org TXT
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1
                                                   # no answer: no DMARC record published

$ dig @8.8.8.8 _dmarc.nmap.org TXT +short
                                                   # empty again via Google's resolver: confirmed
```

## Result
| Check | Result |
|---|---|
| Registration | Dynadot, created 1999, registrar lock on, DNSSEC unsigned |
| Name servers | Five Linode servers, confirmed by WHOIS and DNS |
| Mail | Google Workspace, five servers across three priorities |
| SPF | Present, soft fail, uses ptr |
| DMARC | None published, confirmed on two resolvers |
