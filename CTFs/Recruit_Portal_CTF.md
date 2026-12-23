# From Leaked Logs to Admin Takeover — Recruit

Black-box penetration test of the new TryHackMe **Recruit** HR recruitment portal (in a room), simulating a real-world external attacker with no prior credentials or access. Starting from nothing but the application's front door, I chained together an information-disclosure bug in a backend mail log, a scheme-confused Local File Inclusion (LFI) vulnerability in a "fetch external CV" feature, SQL injection in the post-authentication dashboard search, and plaintext password storage to escalate from anonymous visitor all the way to **administrator**.

*Kindly note that `[REDACTED]` below refers to the flag/credential values!*

---

## Attack Chain Summary

1. **Reconnaissance** → Nikto scan reveals `/sitemap.xml`
2. **Information Disclosure** → sitemap leads to a leaked `mail/mail.log`, confirming HR credentials live in a config file on disk, and admin credentials live server-side
3. **LFI via CV Fetcher** → `file.php?cv=` is meant to fetch *external* CVs over HTTP, but actually resolves local filesystem paths — used to read `config.php` directly off disk
4. **Initial Foothold** → HR credentials recovered from `config.php`, used to log into the portal
5. **SQL Injection** → authenticated `dashboard.php?search=` parameter is injectable
6. **Privilege Escalation** → `sqlmap` dumps the `recruit_db.users` table, revealing the administrator's password **stored in plaintext**
7. **Full Compromise** → logged in as administrator

---

## Methodology & Findings

### Step 1: Reconnaissance — Finding `sitemap.xml`

- **Action:** Ran `nikto` against the target before touching anything manually.
- **Finding:** Nikto flagged the presence of `/sitemap.xml`, which isn't linked anywhere in the visible UI.
- **Exploitation:** Browsed directly to `/sitemap.xml`, which enumerated a set of backend paths that weren't otherwise discoverable from the front-end navigation.

---

### Step 2: Information Disclosure — Leaked Mail Log

- **Action:** Walked the paths disclosed by the sitemap and found `mail/mail.log` being served directly over HTTP — a server log file that should never have been web-accessible.
- **Finding:** The log contained an internal email exchange confirming:
  - HR staff credentials were stored in a configuration file *on the web application itself*.
  - Administrator credentials were stored *server-side only* (not on the web root).
- **Why it mattered:** This single leaked log file told me exactly where to look next, turning a blind filesystem search into a targeted one.

---

### Step 3: LFI in the CV Fetcher (`file.php?cv=`)

- **Action:** Recruit includes a "fetch candidate CV from URL" feature (`file.php?cv=<source>`), intended to pull a CV document from an external link supplied by a candidate.
- **Initial attempt (dead end, ~4 hours):** Assumed the parameter expected a normal `http://` URL scheme and tried pointing it at local HTTP endpoints — this never worked, since the endpoint doesn't proxy or render HTTP responses the way a browser does.
- **Breakthrough:** Realized the fetcher was resolving the supplied value as a **raw filesystem path** rather than making an outbound HTTP request. Since the stack was a known Apache/Ubuntu server (confirmed earlier via response headers), I supplied the Apache local-file scheme directly:
  ```
  file.php?cv=file:///var/www/html/config.php
  ```
- **Why this worked:** Browsing to the same path over `http://` would have caused the PHP interpreter to *execute* `config.php` (returning only its rendered output, which for a config file is typically blank). Using the `file://` scheme instead causes the fetcher to read the file's **raw source**, bypassing PHP execution entirely and exposing hardcoded credentials in plaintext.
- **Result:** `config.php` revealed the HR account's login credentials.

> **Lesson learned:** the long detour trying `http://` before landing on `file://` is worth keeping in the writeup — it's a genuinely common point of confusion (assuming a "fetch a URL" feature only accepts HTTP) and a useful reminder to enumerate *all* URI schemes a vulnerable fetcher might honor, not just the obvious one.

---

### Step 4: Initial Foothold — HR Login

- **Action:** Used the recovered HR credentials against the login form:
  ```bash
  curl -X POST http://10.113.169.123/ \
    --data "username=hr&password=hrpassword123&login=" \
    -b "PHPSESSID=<session>"
  ```
- **Confirmation:** Server responded `302 Found` → `Location: dashboard.php`, and the returned markup now included a `logout.php` link in the nav bar — confirming an authenticated session.
- **Flag:** `THM{[REDACTED]}` *(first flag, awarded on initial HR login)*

---

### Step 5: SQL Injection in Dashboard Search

- **Action:** Once authenticated, `dashboard.php` exposed a candidate search bar. The URL pattern `dashboard.php?search=<value>` was an immediate red flag for a classic GET-based SQLi entry point.
- **Confirmation & Exploitation:**
  ```bash
  sqlmap -u "http://10.113.169.123/dashboard.php?search=1" \
    -p search \
    --cookie="PHPSESSID=<session>" \
    --dbs
  ```
  Enumerated schemas: `information_schema`, `mysql`, `performance_schema`, `phpmyadmin`, **`recruit_db`**, `sys` — confirming `recruit_db` as the application's own database.

- **Table enumeration:**
  ```bash
  sqlmap -u "http://10.113.169.123/dashboard.php?search=1" \
    -p search \
    --cookie="PHPSESSID=<session>" \
    -D recruit_db --tables
  ```
  Found two tables: `candidates`, `users`.

---

### Step 6: Privilege Escalation — Dumping the `users` Table

- **Action:**
  ```bash
  sqlmap -u "http://10.113.169.123/dashboard.php?search=1" \
    -p search \
    --cookie="PHPSESSID=<session>" \
    -D recruit_db -T users --dump
  ```
- **Vulnerability:** The `users` table stored the **administrator's password in plaintext** — no hashing algorithm applied whatsoever.
- **Result:** Administrator credentials recovered directly, no cracking required.

---

### Step 7: Full Compromise — Administrator Login

- **Action:** Logged into the portal using the recovered administrator credentials.
- **Result:** Full administrative access to the Recruit platform, completing the attack chain from anonymous visitor to full application compromise.
- **Flag:** `THM{[REDACTED]}` *(final flag, awarded on administrator login)*

---

## Root Causes & Recommendations

| Finding | Root Cause | Fix |
|---|---|---|
| Leaked `mail/mail.log` | Log files served from a web-accessible directory | Store logs outside the web root; block `.log` extensions at the web server level |
| LFI in `file.php?cv=` | No scheme allow-listing on the "fetch CV" feature | Restrict to `http(s)://` only, validate against an allow-list, never resolve `file://` or other local schemes |
| Plaintext credentials in `config.php` | Credentials hardcoded in a web-root file | Use environment variables / secrets manager outside the web root |
| SQL Injection in `dashboard.php?search=` | Unsanitized user input concatenated into a SQL query | Use parameterized queries / prepared statements |
| Plaintext passwords in `users` table | No password hashing implemented | Hash with bcrypt/argon2 + per-user salt before storage |
