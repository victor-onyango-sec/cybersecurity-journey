
# WEB APPLICATION SECURITY LAB REPORT

## Gobuster Directory Enumeration and HTTP Response Validation

- **Author:** Victor Oluoch
- **Date:** 17 December 2026
- **Platform:** Kali Linux
- **Assessment Type:** Local Web Application Security Testing
- **Difficulty:** Foundational
- **Status:** Completed

---

## 1. EXECUTIVE SUMMARY

This practical exercise assessed a locally hosted web server using Gobuster for directory enumeration and curl for HTTP response validation.

The assessment identified three directories using a controlled wordlist. Subsequent validation confirmed HTTP redirects, successful directory responses, directory indexing and direct access to a test file.

Directory indexing was observed on two directories. However, no sensitive information exposure, authentication bypass or exploitable vulnerability was established.

All testing was conducted against a locally created web server bound to the loopback address (127.0.0.1).

## 2. ASSESSMENT OBJECTIVE

The objectives were to:

1. Understand web directory enumeration.
2. Identify directories using Gobuster.
3. Interpret HTTP response status codes.
4. Validate discovered paths using curl.
5. Identify directory indexing behaviour.
6. Understand potential information disclosure risks.
7. Document findings using evidence-based security reporting.

## 3. SCOPE AND ENVIRONMENT

### 3.1 Target

| Item | Details |
|---|---|
| Target URL | http://127.0.0.1:8000 |
| Target IP | 127.0.0.1 |
| Port | 8000/tcp |
| Protocol | HTTP |
| Operating environment | Kali Linux |
| Web server | Python SimpleHTTPServer 0.6 |
| Python version | 3.14.10 |
| Enumeration tool | Gobuster 3.8.2 |
| Validation tool | curl |

### 3.2 Lab Structure

The local web application contained:

- `/admin/`
- `/uploads/`
- `/documents/`
- `/uploads/readme.txt`

The directories and test file were deliberately created for this exercise.

### 3.3 Authorisation and Scope Limitations

The assessment was restricted to a local test environment controlled by the learner.

No external systems, production applications or third-party networks were targeted.

The exercise was limited to directory enumeration and basic HTTP response validation. No exploitation, authentication testing or intrusive testing was performed.

## 4. TOOLS AND METHODOLOGY

### 4.1 Gobuster

Gobuster was used to enumerate directories using a predefined wordlist.

Command:

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/recon-lab/web/paths.txt
```

Option breakdown:

| Option | Explanation |
|---|---|
| `dir` | Enables directory and file enumeration mode. |
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist. |

The wordlist contained:

```text
admin
uploads
documents
```

### 4.2 curl

curl was used to independently validate discovered paths and inspect HTTP response headers and content.

Commands included:

```bash
curl -I http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/admin/
```

```bash
curl -i http://127.0.0.1:8000/uploads/
```

```bash
curl -i http://127.0.0.1:8000/uploads/readme.txt
```

```bash
curl -i http://127.0.0.1:8000/documents/
```

`-I` requests response headers only, while `-i` displays response headers together with the response body.

## 5. RESULTS AND OBSERVATIONS

### 5.1 Directory Enumeration

Gobuster identified all three paths supplied in the wordlist.

| Path | HTTP status | Redirect |
|---|---:|---|
| documents | 301 | /documents/ |
| uploads | 301 | /uploads/ |
| admin | 301 | /admin/ |

Each path returned HTTP 301, redirecting the request to the corresponding directory URL with a trailing slash.

### 5.2 HTTP Redirect Validation

The following command was used:

```bash
curl -I http://127.0.0.1:8000/admin
```

Observed response:

```http
HTTP/1.0 301 Moved Permanently
Location: /admin/
Content-Length: 0
```

**Observation:** The server redirected the request to `/admin/`.

**Interpretation:** This was normal directory URL handling and did not independently indicate a security vulnerability.

### 5.3 Admin Directory Validation

Command:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Observed response:

```http
HTTP/1.0 200 OK
Content-type: text/html
Content-Length: 16

Admin test page
```

**Observation:** The server returned the deliberately created test page.

**Interpretation:** The directory was accessible in the local test environment. No authentication bypass was tested or established.

### 5.4 Uploads Directory Investigation

Command:

```bash
curl -i http://127.0.0.1:8000/uploads/
```

**Observed result:** HTTP 200 OK.

The server generated an HTML directory listing containing:

```text
readme.txt
```

**Observation:** Directory indexing was enabled, exposing the filename in the listing.

File validation:

```bash
curl -i http://127.0.0.1:8000/uploads/readme.txt
```

Observed response:

```http
HTTP/1.0 200 OK
Content-type: text/plain
Content-Length: 17

Upload test file
```

**Observation:** The test file was directly accessible and returned its contents.

**Interpretation:** This demonstrated how directory indexing can reveal filenames and make listed resources discoverable.

### 5.5 Documents Directory Investigation

Command:

```bash
curl -i http://127.0.0.1:8000/documents/
```

**Observed result:** HTTP 200 OK.

The server returned an HTML directory listing containing no files or subdirectories.

**Observation:** Directory indexing was enabled, but the directory was empty.

**Interpretation:** Directory listing functionality was confirmed. No document exposure was established.

## 6. SECURITY ANALYSIS

The exercise demonstrated several behaviours relevant to web application security.

### 6.1 Directory Enumeration

Directory enumeration can reveal application paths that may not be immediately visible through normal website navigation.

Administrative interfaces, upload locations and document directories should be reviewed to ensure that appropriate access controls are enforced.

### 6.2 Directory Indexing

Directory indexing can expose filenames and directory structures.

If sensitive files are stored in publicly accessible directories, this behaviour may create an information disclosure risk.

### 6.3 HTTP Response Codes

The exercise reinforced the importance of interpreting HTTP responses correctly:

- **301:** Resource request redirected.
- **200:** Successful HTTP response.
- **404:** Resource not found.

A successful HTTP response does not automatically mean that a vulnerability exists.

### 6.4 Server Information Disclosure

The HTTP response headers identified the server technology:

```text
Server: SimpleHTTP/0.6 Python/3.14.10
```

Technology disclosure may help an assessor identify the software in use. Organisations should review whether unnecessary server information is exposed.

## 7. FINDINGS SUMMARY

| ID | Observation | Evidence | Assessment |
|---|---|---|---|
| OBS-01 | Three directories discovered | Gobuster output | Confirmed |
| OBS-02 | Trailing-slash redirects | HTTP 301 | Confirmed |
| OBS-03 | Admin test page accessible | HTTP 200 | Confirmed |
| OBS-04 | Uploads directory indexing enabled | Directory listing | Confirmed |
| OBS-05 | Test file directly accessible | HTTP 200 | Confirmed |
| OBS-06 | Documents directory indexing enabled | Empty directory listing | Confirmed |
| OBS-07 | Server technology disclosed | HTTP Server header | Confirmed |

These are observations from a controlled lab, not automatically confirmed vulnerabilities.

## 8. RECOMMENDATIONS

For real-world web applications, consider the following security controls:

1. Disable directory indexing where it is not required.
2. Restrict access to administrative interfaces.
3. Apply appropriate authentication and authorisation controls.
4. Store uploaded files securely and prevent unintended public access.
5. Avoid storing confidential documents in publicly accessible directories.
6. Review HTTP response headers for unnecessary technology disclosure.
7. Conduct periodic security assessments to identify unintended exposure.

Recommendations should be adapted to the application's architecture and operational requirements.

## 9. LIMITATIONS

This exercise was conducted against a locally created Python HTTP server.

The test wordlist contained only three directory names, so the results do not represent comprehensive directory discovery.

The assessment did not include:

- Authentication or authorisation testing.
- SQL injection testing.
- Cross-site scripting testing.
- File upload exploitation.
- Vulnerability scanning.
- Exploitation or penetration testing.

Consequently, no conclusion is made about the security of a production application.

## 10. CONCLUSION

The exercise successfully demonstrated the use of Gobuster for directory enumeration and curl for independent HTTP response validation.

Three directories were discovered and investigated. Directory indexing was confirmed on the uploads and documents directories, while a deliberately created test file was retrieved successfully.

The practical exercise strengthened understanding of HTTP response codes, directory discovery, server responses and evidence-based security assessment.

The findings were limited to the controlled local lab. No sensitive information exposure, authentication bypass or exploitable vulnerability was established.

## 11. PROFESSIONAL LEARNING OUTCOMES

Through this exercise, the learner developed practical skills in:

- Web reconnaissance.
- Directory enumeration.
- HTTP response analysis.
- Command-line security testing.
- Evidence collection and interpretation.
- Security risk identification.
- Technical documentation and reporting.

**Authorised-use statement:** All practical testing must be restricted to systems owned by the tester or systems for which explicit permission has been granted.

## 12. EVIDENCE

The following screenshots were captured directly from the Kali Linux terminal during the practical assessment.

### 12.1 Gobuster Directory Enumeration

![Gobuster directory enumeration](evidence/01-gobuster-directory-enumeration.png)

### 12.2 Uploads Directory Indexing

![Uploads directory indexing](evidence/02-uploads-directory-indexing.png)

### 12.3 Direct Test File Access

![Direct test file validation](evidence/03-uploaded-test-file-validation.png)


## 13. EXTENDED EXERCISE: CUSTOM WORDLIST AND FILE EXTENSION ENUMERATION

### 13.1 Objective

The assessment was extended to identify files using a custom wordlist and Gobuster extension testing.

### 13.2 Custom Wordlist

Location: `~/recon-lab/web/file-paths.txt`

Entries:

- `admin/index`
- `uploads/readme`
- `documents/index`

### 13.3 Command Executed

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/recon-lab/web/file-paths.txt -x html,txt,php
```

The `-x` option tests the specified extensions against the supplied wordlist entries.

### 13.4 Results

| Discovered path | HTTP status | Response size |
|---|---:|---:|
| `/admin/index.html` | 200 | 16 bytes |
| `/uploads/readme.txt` | 200 | 17 bytes |

Both resources were independently validated using curl in the local lab.

The admin path returned the deliberately created test page. The uploads path returned the deliberately created text file. No matching documents/index file was discovered.

These results demonstrate resource discovery and accessibility, not an authentication bypass or an exploitable vulnerability.

### 13.5 Evidence and Integrity

Raw scan output:

`evidence/2026-12-18-custom-wordlist-extension-scan.txt`

SHA-256:

`1e47dca2900ffa3242471ce32f04c37fd3d281819b44f8f9447e7eb7c3a8a0a2`

The repository copy was verified against the original local evidence file using SHA-256.

### 13.6 Learning Outcomes

This exercise developed practical skills in:

1. Creating targeted custom wordlists.
2. Using Gobuster extension enumeration.
3. Interpreting HTTP 200 responses accurately.
4. Independently validating discovered resources.
5. Preserving scan output and checking evidence integrity.

All testing remained restricted to the authorised local lab at `127.0.0.1`.
