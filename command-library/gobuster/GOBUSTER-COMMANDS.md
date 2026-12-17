
# GOBUSTER – COMMAND REFERENCE

- **Tool:** Gobuster
- **Category:** Web Application Security
- **Platform:** Kali Linux
**Purpose:** Directory and file enumeration during authorised web security assessments.

---

## 1. INTRODUCTION

Gobuster is a command-line tool used to discover directories, files, DNS subdomains and virtual hosts through automated requests.

It is useful during the reconnaissance and web application assessment stages of penetration testing.

---

## 2. DIRECTORY ENUMERATION

### Command syntax

```bash
gobuster dir -u TARGET_URL -w WORDLIST
```

### Options

| Option | Meaning |
|---|---|
| `dir` | Selects directory/file enumeration mode. |
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist. |

### Practical example

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/recon-lab/web/paths.txt
```

**Purpose:** Tests the local web server for paths listed in the wordlist.

**Authorised-use note:** Only enumerate systems you own or have explicit permission to assess.

---

## 3. OUTPUT INTERPRETATION

Record the following when analysing results:

- Discovered path.
- HTTP status code.
- Response size.
- Redirect information, if shown.
- Whether the resource is accessible.

Do not assume every discovered path represents a security vulnerability.

---

## 4. SECURITY SIGNIFICANCE

Directory enumeration can reveal:

- Administrative interfaces.
- Exposed documents.
- Upload directories.
- Unintended public resources.
- Application structure.

Findings must be validated before being reported as vulnerabilities.

---

## 5. COMMON ERRORS AND TROUBLESHOOTING

To be completed as practical exercises are performed.

---

## 6. PRACTICAL LAB EXERCISES

To be completed with verified commands and actual results.

---

## 7. LEARNING NOTES

To be updated as new Gobuster features and options are tested.

---

## 8. PRACTICAL LAB – DIRECTORY ENUMERATION AND VALIDATION

**Exercise date:** 17 December 2026
- **Tool:** Gobuster v3.8.2
**Target:** http://127.0.0.1:8000
**Environment:** Local Kali Linux web security lab
**Web server:** Python SimpleHTTPServer 0.6 / Python 3.14.10

### 8.1 Objective

Practise web directory enumeration using Gobuster, investigate discovered paths using curl, interpret HTTP response codes and identify potential information exposure.

### 8.2 Initial Gobuster command

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/recon-lab/web/paths.txt
```

**Command options:**

- `dir`: Directory and file enumeration mode.
- `-u`: Specifies the target URL.
- `-w`: Specifies the wordlist.
- Wordlist: `admin`, `uploads`, `documents`.

### 8.3 Actual Gobuster findings

| Discovered path | HTTP status | Redirect destination |
|---|---|---|
| documents | 301 | /documents/ |
| uploads | 301 | /uploads/ |
| admin | 301 | /admin/ |

All three paths were successfully identified.

### 8.4 HTTP redirect validation

Command:

```bash
curl -I http://127.0.0.1:8000/admin
```

Observed response:

```http
HTTP/1.0 301 Moved Permanently
Location: /admin/
Content-Length: 0
```

**Interpretation:**

The server redirects requests without a trailing slash to the corresponding directory URL with a trailing slash.

HTTP 301 alone does not indicate a vulnerability.

### 8.5 Admin directory validation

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

**Finding:** The admin directory was accessible and returned the deliberately created test HTML page.

### 8.6 Uploads directory investigation

Command:

```bash
curl -i http://127.0.0.1:8000/uploads/
```

**Observed result:** HTTP 200 OK.

The server generated an HTML directory listing containing:

```text
readme.txt
```

This confirmed that directory indexing was enabled.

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

**Finding:** The listed file was directly accessible and returned the test content.

### 8.7 Documents directory investigation

Command:

```bash
curl -i http://127.0.0.1:8000/documents/
```

**Observed result:** HTTP 200 OK.

The server generated a directory listing with no listed files or subdirectories.

**Finding:** Directory indexing was enabled, but the listing was empty.

### 8.8 Security analysis

The exercise demonstrated:

1. Web directory enumeration using Gobuster.
2. HTTP 301 redirects and trailing-slash behaviour.
3. HTTP 200 successful responses.
4. Server identification through HTTP headers.
5. Directory indexing and file discovery.
6. Direct retrieval of an exposed test file.
7. Interpretation of response content and file metadata.

**Security considerations:**

Directory indexing can expose filenames and potentially sensitive resources. Organisations should disable unnecessary directory listings and enforce appropriate access controls on uploaded files and documents.

Server version information should also be reviewed to determine whether unnecessary technology disclosure can be reduced.

### 8.9 Conclusion

Gobuster successfully identified all three paths in the supplied wordlist.

Subsequent curl requests independently validated the HTTP redirects, directory responses and file accessibility.

Directory indexing was confirmed on the uploads and documents directories. However, no sensitive information exposure, authentication bypass or exploitable vulnerability was established in this exercise.

The exercise was conducted against a locally created test web server bound to 127.0.0.1.

### 8.10 Authorised-use reminder

Only perform directory enumeration and web application testing against systems you own or have explicit permission to assess.

---

## 9. LESSONS LEARNED

- A discovered directory is not automatically a vulnerability.
- HTTP 301 indicates a redirect, not a successful vulnerability finding.
- HTTP 200 indicates a successful response, not necessarily unrestricted access to sensitive information.
- Directory indexing can reveal filenames.
- Files listed in a directory should be independently validated.
- Security findings must be supported by observed evidence.
