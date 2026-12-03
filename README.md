# Hands-On Lab Implementation — Vulnerable Website (DVWA)

> **Disclaimer:** All testing in this project was performed only on an intentionally vulnerable application (OWASP DVWA) running in a Docker container on my own machine, bound to `127.0.0.1`. No third-party system, network, or website was tested.

## 1. Objective

Build an isolated vulnerable-web-application lab, perform reconnaissance and vulnerability scanning, manually validate the findings through exploitation, apply security hardening, and verify the improvement with before/after evidence.

## 2. Environment

| Item | Value |
|---|---|
| Attacker host | Kali Linux |
| Target | DVWA (`vulnerables/web-dvwa`), Docker container |
| Isolation | Container published only to `127.0.0.1:8080` |
| Tools used | Nmap, Nikto, curl, tshark, Lynis, ufw |

Evidence: `evidence/00_docker_ps.txt`

## 3. Tools and Purpose

| Tool | Category | Purpose | Command |
|---|---|---|---|
| Nmap | Reconnaissance | Find open ports and service versions | `nmap -sV -sC -p 8080 127.0.0.1` |
| Nikto | Vulnerability scanning | Detect web server misconfigurations and missing headers | `nikto -h http://127.0.0.1:8080` |
| curl | Recon | Inspect HTTP response headers | `curl -sI http://127.0.0.1:8080/login.php` |
| tshark | Network analysis | Capture traffic to verify cleartext credentials | `tshark -i any -f "tcp port 8080"` |
| Lynis | Host audit | Security hardening score of the Kali host | `lynis audit system` |
| ufw | Host firewall | Default-deny incoming connections | `ufw default deny incoming` |

## 4. Reconnaissance (Before Hardening)

Nmap found port 8080 open running Apache httpd, with the exact version disclosed as `Apache/2.4.25 (Debian)`.

Full output: `evidence/nmap_before.txt`

## 5. Exercises

All exercises were performed against DVWA Security Level **Low**.

| ID | Test | Payload | Result | Evidence |
|---|---|---|---|---|
| E1 | SQL Injection | `1' OR '1'='1` | All users returned from the database | screenshots |
| E2 | Reflected XSS | `<script>alert('XSS')</script>` | JavaScript executed in the browser | screenshots |
| E3 | Command Injection | `127.0.0.1; id` | Server returned `uid=33(www-data)` | screenshots |
| E4 | Cleartext credentials | tshark capture during login | Username and password visible in plaintext in the HTTP POST body | `evidence/cleartext_creds.txt` |
| E5 | Missing security headers | `curl -sI` | 0 of 4 recommended security headers present | `evidence/headers_before.txt` |

**Why they work:**
- **E1 (SQLi):** user input is concatenated directly into the SQL query without parameterization.
- **E2 (XSS):** input is reflected into the HTML response without output encoding.
- **E3 (Command Injection):** user input is passed to a shell command (`ping`) without sanitization; `;` chains a second command.
- **E4 (Cleartext):** the application is served over HTTP, not HTTPS, so form data travels unencrypted.
- **E5:** the default Apache configuration does not set any of the standard security headers.

## 6. Findings and Severity

| ID | Finding | CVSS-style reasoning | Severity |
|---|---|---|---|
| F1 | SQL Injection | Network-exploitable, low complexity, full compromise of data confidentiality and integrity | Critical |
| F2 | Command Injection | Gives arbitrary command execution as the web server user | Critical |
| F3 | Reflected XSS | Requires a victim to click a crafted link (user interaction) | Medium |
| F4 | Cleartext HTTP credentials | Requires the attacker to be on the same network path | Medium |
| F5 | Missing security headers / version disclosure | Provides reconnaissance value to an attacker but is not directly exploitable | Low |

## 7. Security Measures Implemented (Hardening)

| Area | Measure | Verification |
|---|---|---|
| Information disclosure | `ServerTokens Prod`, `ServerSignature Off` set directly in `/etc/apache2/conf-available/security.conf` | `Server:` header changed from `Apache/2.4.25 (Debian)` to `Apache` |
| Missing headers | Added `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy` via a custom Apache conf (`hardening.conf`) with `mod_headers` enabled | `evidence/headers_after.txt` shows all 4 headers |
| Application-level vulnerabilities (SQLi, XSS, Cmd Injection) | DVWA Security Level set to **Impossible**, which applies parameterized queries, input validation and output encoding | Re-tested payloads were blocked |
| Host firewall | `ufw default deny incoming` enabled | Lynis before/after shows firewall status Active |

## 8. Before vs After Comparison

| Metric | Before | After |
|---|---|---|
| Server header | `Apache/2.4.25 (Debian)` | `Apache` (version hidden) |
| Security headers present (of 4) | 0 | 4 |
| Nikto items reported | <PASTE: grep -i "items reported" evidence/nikto_before.txt> | 8 (see `evidence/nikto_after.txt`) |
| SQLi / XSS / Command Injection | Exploitable | Blocked at Impossible level |
| Lynis hardening index (host) | 64 | 65 |

Full diff: `evidence/before_after_diff.txt`

### Remaining Nikto findings (after hardening)

These were not fixed in this lab and are listed here for completeness:

- Directory indexing enabled on `/docs/` and `/config/`
- `/config/` may expose configuration information
- Default Apache file `/icons/README` present
- `.gitignore` file discoverable, revealing directory structure
- Missing `Permissions-Policy` and `Strict-Transport-Security` headers (the latter requires HTTPS, which was out of scope for this HTTP-only lab)

## 9. Real-World Relevance

SQL injection is one of the most common root causes of major real-world data breaches, and the same unpatched flaw in a production e-commerce application could expose an entire customer database (see the quantitative risk analysis in my Task 1 submission). Command injection can give an attacker a foothold that leads to full server compromise. Transmitting login credentials over plain HTTP exposes them to anyone on the same network, such as public Wi-Fi.

## 10. Recommendations

1. Use parameterized queries / prepared statements for all database access.
2. Never pass user input directly to shell commands; validate against an allowlist.
3. Enforce HTTPS with HSTS across the whole application.
4. Apply security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy) by default.
5. Add automated vulnerability scanning to the CI/CD pipeline.
6. Deploy a Web Application Firewall (WAF) for an additional layer of defense.

## 11. Limitations

- Testing was performed against an intentionally vulnerable application (DVWA), which overstates real-world exposure compared to a hardened production system.
- Automated scanner output (Nikto) can include false positives and was validated manually.
- This was a single test run at one point in time; findings should be re-verified periodically.
- HTTPS/TLS was out of scope, so header-level protections like HSTS could not be fully evaluated.

## 12. Author

Priyadharshini
