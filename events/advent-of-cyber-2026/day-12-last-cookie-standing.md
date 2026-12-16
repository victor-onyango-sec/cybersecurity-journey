# Day 12: Last Cookie Standing (race conditions)
**Date:** 2026-12-16 | **Platform:** TryHackMe (Advent of Cyber 2026) | **Difficulty:** Medium

## Objective
Find out whether an endpoint that issues a one-time investigation token can be made to issue several tokens by sending requests at the same moment.

## Tools used
Web portal in the browser, Python 3 (ThreadPoolExecutor), Kali terminal

## Method
I first tried issuing a token manually through the portal, which worked once and then correctly rejected further attempts (report already had a token). I reset the lab machine, which reset the report's token status to "not issued." I saved a Python script (`race.py`) that uses a ThreadPoolExecutor to send 10 concurrent POST requests to `/api/reports/12/issue-token`, then ran it from the Kali terminal.

## Findings
On the first run (before resetting), every request was rejected with "Token already issued for this report," confirming the rule normally holds for sequential requests. After resetting the report and sending 10 truly concurrent requests, all 10 succeeded, each returning a different token. This means the backend's "check if a token exists, then issue one" logic is not atomic: multiple threads passed the check before any of them had written a token, so all 10 got through.

## Attacker's view
An attacker could exploit this on any sensitive one-time action (issuing a token, redeeming a discount code, approving a withdrawal) by firing many simultaneous requests instead of one. If the backend's check-then-write isn't atomic, several requests can all pass the check before the first write completes, letting the attacker get multiple results from an action meant to happen only once.

## Detection
Identify endpoints where an action is gated by a prior read (for example "does this record already have X?") that is a separate step from the write. Test by sending many concurrent requests (as with `race.py`) and checking whether more succeed than the business rule allows.

## Remediation
Make the check-and-issue a single atomic database operation: a unique constraint on report_id in the tokens table, a row-level lock (SELECT ... FOR UPDATE) held for the duration of the check-and-insert, or an idempotency key tied to the report, so that only one request can ever win, regardless of how many arrive at once.

## What I learned
Race conditions happen when a server checks a condition and then acts on it as two separate steps, with no lock between them. Sending requests one at a time can look perfectly safe, because each one completes before the next starts. The vulnerability only shows up under true concurrency, which is why the script sends all 10 at once rather than in a loop.

## Scope
The target was TryHackMe's own lab machine for this room, which I was invited to test. Nothing outside the room was touched.

## Script: race.py
```python
import concurrent.futures
import requests

URL = "http://<TARGET_IP>/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```

How it works:
- `requests.post(URL)` sends one POST request to the token endpoint and returns the server's JSON reply.
- `ThreadPoolExecutor(max_workers=10)` runs up to 10 threads at once, so the 10 requests are sent at almost the same moment instead of one after another.
- The loop at the end prints each reply, so I can count how many requests succeeded.

## Commands and output
```bash
# 1. Normal use: issue a token once through the portal
#    result: first request accepted, later ones rejected ("report already had a token")

# 2. Reset the lab machine, so the report is back to "token not issued"

# 3. Run the concurrent script from Kali
python3 race.py
#    result: all 10 requests succeeded, each returning a different token
#    (token values left out of this note)
```

Sequential requests respected the one-token rule, and concurrent requests broke it. That difference is what shows the check-then-write step is not atomic.
