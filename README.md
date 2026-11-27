# NETWORKWALKS-WEEK-4-PROJECT-WEB-APPLICATION-PEN-TESTING-REPORT

PENETRATION TESTING REPORT
Target: Mediroza General Hospital ([https://medirozahospital.com](https://medirozahospital.com))
Assessment Type: Black-Box Web Application Penetration Test
Prepared By: Dermot Osei Agyeman
Date: November 27, 2026
1. Executive Summary
An authorized black-box penetration test was conducted against the external web infrastructure of Mediroza General Hospital ([https://medirozahospital.com](https://medirozahospital.com)) over a 5-day engagement window. The objective was to identify exposed attack surfaces, assess authentication controls on restricted portals, and evaluate the confidentiality of sensitive patient and corporate records.
During the assessment, active reconnaissance and enumeration revealed a publicly reachable web server (199.188.201.16) exposing multiple network ports, including unencrypted FTP (21/tcp) alongside web and mail services (80/tcp, 443/tcp, 110/tcp, 143/tcp, 587/tcp, 993/tcp, 995/tcp). Directory enumeration identified a restricted staff authentication portal at /staff/login.php. Automated credential testing against this endpoint demonstrated a lack of robust CAPTCHA or multi-factor authentication, though rate-limiting/response variance triggered false-positive matches during brute-force testing. Because valid administrative access was not established prior to the engagement cutoff, post-authentication milestones (patient lab report extraction and internal financial data review) remained blocked.
Overall Risk Posture: Medium–High (driven by exposed administrative login surfaces without MFA and legacy cleartext protocols on the host).
2. Scope and Methodology
Target & Rules of Engagement
 * In-Scope Target: [https://medirozahospital.com](https://medirozahospital.com) (199.188.201.16)
 * Authorization: Written authorization granted by Mediroza General Hospital / Networkwalks
 * Exclusions: Social engineering, Denial-of-Service (DoS), and out-of-scope third-party infrastructure
Testing Methodology
Testing followed standard PTES / OWASP black-box phases inside an isolated Kali Linux virtual environment:
 * DNS & Host Discovery: nslookup and ping to resolve target IP addressing and verify reachability.
 * Port & Service Enumeration: nmap (-sV) to fingerprint open TCP ports and running daemons.
 * Web Content Discovery: gobuster (dir mode) with SecLists (common.txt) to enumerate hidden directories and administrative endpoints.
 * Authentication Testing: thc-hydra (http-post-form) using SecLists credential dictionaries to test login form resilience against automated credential guessing.
Limitations Encountered
 * Authentication Barrier & False-Positive Behavior: During automated POST form testing on /staff/login.php, Hydra reported a match (root / abc123) based on the absence of the "Invalid username or password" error string. Manual verification showed the credentials were invalid, indicating non-standard HTTP responses (e.g., temporary throttling or connection drops) during rapid requests. Due to time constraints at the end of the testing window, further manual enumeration (such as SQL injection testing or targeted staff ID profiling) could not be completed, preventing progression to Milestones 2 and 3.
3. Findings and Proof of Exploitation
Finding 1: Exposed Network Services Including Cleartext FTP
 * Affected Asset: 199.188.201.16 (server274-1.web-hosting.com)
 * Description: An Nmap service version scan identified nine open TCP ports, including FTP (21/tcp running Pure-FTPd), HTTP (80/tcp), HTTPS (443/tcp), and multiple mail service ports (110, 143, 587, 993, 995).
 * Evidence:
   * DNS resolution via nslookup medirozahospital.com mapped the domain to 199.188.201.16.
   * Execution of nmap -sV 199.188.201.16 confirmed 21/tcp open ftp Pure-FTPd and 80/443 tcpwrapped services.
   * (Insert Screenshot: Screenshot 2026-11-26 164609.jpg and Screenshot 2026-11-26 165456.jpg)
Finding 2: Publicly Accessible Staff Authentication Portal
 * Affected Asset: [https://medirozahospital.com/staff/login.php](https://medirozahospital.com/staff/login.php)
 * Description: Directory brute-forcing with Gobuster uncovered an unadvertised internal staff login portal (/staff/login.php) accepting Staff ID and Password POST parameters (Staff ID=^USER^&Password=^PASS^&Login=Sign+in). The portal is exposed directly to the public internet without IP allowlisting, VPN gating, or CAPTCHA challenges.
 * Evidence:
   * Executed gobuster dir -w common.txt -u [https://medirozahospital.com](https://medirozahospital.com) from /usr/share/seclists/Discovery/Web-Content.
   * Navigated to [https://medirozahospital.com/staff/login.php](https://medirozahospital.com/staff/login.php), confirming the "Staff Login — Internal staff access only" interface.
   * (Insert Screenshot: Screenshot 2026-11-26 170401.jpg and Screenshot 2026-11-26 173017.jpg)
Finding 3: Absence of CAPTCHA / Anti-Automation Controls on Staff Login
 * Affected Asset: [https://medirozahospital.com/staff/login.php](https://medirozahospital.com/staff/login.php)
 * Description: Automated POST requests via hydra were able to submit multiple sequential login attempts (top-usernames-shortlist.txt and top-passwords-shortlist.txt) without encountering a CAPTCHA or account lockout notice. Although response anomalies produced a false-positive hit (root / abc123), the endpoint lacks visible anti-automation defenses.
 * Evidence:
   * Executed hydra -t 4 -V -f -L Usernames/top-usernames-shortlist.txt -P Passwords/Common-Credentials/top-passwords-shortlist.txt medirozahospital.com http-post-form "/staff/login.php:Staff ID=^USER^&Password=^PASS^&Login=Sign in:F=Invalid username or password".
   * Manually tested root / abc123 in the browser, confirming authentication was rejected.
   * (Insert Screenshot: Screenshot 2026-11-26 173221.jpg)
4. Risk Ratings
| ID | Finding | Risk Rating | Justification |
|---|---|---|---|
| VULN-01 | Publicly Exposed Staff Login Portal (/staff/login.php) | Medium | Exposing an internal healthcare portal directly to the internet increases the attack surface for credential stuffing, brute-force, and injection attacks against sensitive patient systems. |
| VULN-02 | Missing Anti-Automation & MFA on Staff Login | High | Without Multi-Factor Authentication (MFA) and CAPTCHA/progressive delays, a single compromised staff credential could grant full access to confidential patient lab reports. |
| VULN-03 | Cleartext FTP Service Exposed (21/tcp Pure-FTPd) | Medium | Standard FTP transmits credentials and files unencrypted, exposing administrative sessions to interception if explicit FTPS is not strictly enforced. |
5. Recommendations and Remediation
 * Enforce Multi-Factor Authentication (MFA) & Network Restrictions (VULN-01, VULN-02):
   * Require MFA (TOTP or hardware keys) for all accounts accessing /staff/login.php.
   * Restrict access to the /staff/ directory to the hospital's internal network or require a VPN connection prior to reaching the login page.
 * Implement Proper Rate-Limiting & Account Lockout Controls (VULN-02):
   * Deploy progressive delays, CAPTCHA challenges after 3 failed attempts, and temporary account lockouts paired with clear HTTP 429 Too Many Requests status codes.
   * Ensure the application uses parameterized queries (prepared statements) on the Staff ID and Password fields to prevent SQL injection.
 * Disable Unencrypted FTP or Enforce SFTP/FTPS (VULN-03):
   * Close port 21/tcp if external file transfers are unnecessary, or migrate exclusively to SFTP (SSH File Transfer Protocol) over an encrypted channel.



