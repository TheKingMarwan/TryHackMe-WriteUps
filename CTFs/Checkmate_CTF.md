# Operation Checkmate — A Password Security Assessment of Marco Bianchi's Infrastructure

A black-box password-security assessment (TryHackMe room: **Checkmate**) built around a single systems administrator, Marco Bianchi, who reused weak, predictable, and pattern-based passwords across four separate services: a firewall management console, an internal employee portal, a social-media-style platform, and SSH access to the underlying host. Starting from nothing but a guided progress-tracker site, each level's password was recovered using a different technique — default credentials, OSINT-driven wordlist crawling, personal-information-based profiling, hash cracking, and finally a fully custom wordlist built from Marco's own publicly stated password-creation "rule" — closing with a successful SSH compromise using that self-disclosed pattern.

*All five level passwords (Levels 1–5) are the room's actual flag/answer values and have been redacted below as `[REDACTED]` throughout — only the methodology, commands, and tooling are shown in full.*

---

## Attack Chain Summary

1. **Recon** → the main tracker application at port `5000` laid out all five challenge levels and their target hostnames/ports (`firewall.thm:5001`, `jobs.thm:5002`, `social.thm:5003`, plus SSH), confirming the scope and sequence of the engagement.
2. **Level 1 — Default Credentials** → `firewall.thm:5001` (FirewallOS management console) was secured only by its out-of-the-box default admin credentials, never changed after deployment.
3. **Level 2 — OSINT-Driven Wordlist (CeWL)** → `jobs.thm:5002` (Engineering Careers employee portal) suggested the username `marco` directly on its own login form; its *public*, unauthenticated careers page was crawled with `cewl` to build a company-specific keyword wordlist, which cracked the account password via `hydra`.
4. **Level 3 — Personal-Information Profiling (CUPP)** → `social.thm:5003`'s login page explicitly hinted to derive Marco's password from his `jobs.thm` employee profile; his name, surname, nickname, and birthdate were fed into `cupp.py` to generate a targeted wordlist, which `hydra` cracked against the social platform's login form.
5. **Level 4 — Hash-Named File Disclosure** → once logged into `social.thm`, Marco's uploaded profile picture was stored under a filename equal to the **SHA256 hash of its original filename**; opening the image directly exposed that hash in the browser, and cracking it against `rockyou.txt` with `hashcat` recovered the original filename.
6. **Level 5 — Self-Disclosed Password Pattern → Custom Wordlist → SSH Compromise** → a social post on `social.thm` had Marco describe his own password-construction rule in plain English (capitalize a company keyword, append a year/number, append `!`); this rule was combined with the company keyword list already harvested in Level 2 and a generated range of plausible years to build a precise custom wordlist, which `hydra` then used to brute-force the `marco` SSH account directly — completing the room.

---

## Methodology & Findings

### Step 1: Recon — The Tracker Application (Port 5000)

- **Action:** Accessed the primary application at `http://10.112.160.152:5000` as instructed by the room description.
- **Finding:** The site functioned purely as a guided progress tracker, listing all five levels with their descriptions and target services, checking each one off (`Access Granted ✅`) as it was completed:
  - Level 1 → `firewall.thm:5001` — default credentials
  - Level 2 → `jobs.thm:5002` — company-keyword password
  - Level 3 → `social.thm:5003` — personal-info-derived password
  - Level 4 → `social.thm:5003` — hash-named profile picture
  - Level 5 → SSH (`marco`) — self-disclosed password pattern
- **Why it mattered:** This confirmed both the scope of the engagement (four distinct services, one shared identity — Marco) and the intended order of attack, letting each subsequent step be approached with a clear, narrowing objective rather than blind enumeration.

---

### Step 2: Level 1 — FirewallOS Management Console, Default Credentials (`firewall.thm:5001`)

- **Action:** Opened `http://10.112.160.152:5001/login`, which presented a **FirewallOS Management Console** sign-in page for appliance `FW-EDGE-01`.

  ![FirewallOS sign-in page showing an initial invalid-credentials attempt](Screenshots/Screenshot4.png)

- **Attempted tooling:** Before confirming the credentials were simply the default pair, several `hydra` brute-force attempts were made directly against the form's POST endpoint using `rockyou.txt` against the `admin` username, iterating on the correct module syntax along the way (misplaced port in the target string, port passed inside the module options instead of via `-s`, and finally the correct form):
  ```bash
  hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.112.160.152 -s 5001 \
    http-post-form "/login:username=^USER^&password=^PASS^:Invalid credentials."
  ```
- **Finding:** The console had never had its factory-default administrator credentials changed since deployment — a direct instance of the "tight deadlines and operational pressure" the room's scenario describes.
- **Result:** Logging in with the default credential pair granted full access to the FirewallOS dashboard, including its firewall policy table (`Allow-HTTP`, `Allow-SSH`) and live appliance status:

  ![FirewallOS dashboard after successful admin login](Screenshots/Screenshot5.png)

- **Level 1 answer:** `[REDACTED]`
- **Why it mattered:** This was the most basic and most dangerous finding in the chain — a critical security-boundary device (the firewall itself) left reachable with factory credentials, meaning anyone could discover and use them with zero reconnaissance at all.

---

### Step 3: Level 2 — Employee Portal, Company-Keyword Password via CeWL (`jobs.thm:5002`)

- **Action:** Opened `http://10.112.160.152:5002`, the public **Engineering Careers** site for Marco's employer. The homepage itself — reachable with no authentication — was full of company branding keywords used as marketing tags (`innovation`, `excellence`, `security`, `digital`, `cloud`, `future`, `talent`):

  ![Public Engineering Careers homepage showing company keyword tags](Screenshots/Screenshot6.png)

- **Username source:** The site's "Employee Login" panel itself suggested the username `marco` directly on the form — the same "placeholder/form hint leaks a valid identity" pattern seen in prior engagements.
- **First attempt — generic wordlist (unsuccessful at reasonable speed):**
  ```bash
  hydra -l marco -P /usr/share/wordlists/rockyou.txt 10.112.160.152 -s 5002 \
    http-post-form "/login:username=^USER^&password=^PASS^:Invalid credentials."
  ```
  A full 14.3-million-entry rockyou.txt run against a single-field company password was a poor fit for the likely pattern — company-themed shared hosting passwords are rarely found verbatim in a general leaked-password corpus.
- **Pivot — CeWL keyword harvesting:** Rather than brute-forcing blindly, the public careers page itself was crawled with `cewl` to build a wordlist made entirely of words that actually appear on Marco's employer's own site:
  ```bash
  cewl 10.112.160.152:5002 -w 5002_crawled_wordlist.txt
  ```
  This produced a tightly-scoped ~100-word list of company-specific terms (`Apply`, `Security`, `Engineering`, `Careers`, `excellence`, `Cloud`, `Remote`, `Innovation`, `Operations`, `Specialist`, `Support`, `Platform`, `DevOps`, `Talent`, etc.) instead of a generic human-password corpus.
- **Result:** Re-running Hydra against the login form with the crawled wordlist succeeded almost immediately:
  ```bash
  hydra -l marco -P 5002_crawled_wordlist.txt 10.112.160.152 -s 5002 \
    http-post-form "/login:username=^USER^&password=^PASS^:Invalid credentials."
  ```
  ```
  [5002][http-post-form] host: 10.112.160.152   login: marco   password: [REDACTED]
  ```
- **Level 2 answer:** `[REDACTED]`
- **Why it mattered:** This demonstrated that a targeted, context-derived wordlist (built from the target's *own* public content) massively outperforms a generic password corpus when the victim's password is a plain, unmodified company keyword — and confirmed the crawled keyword list (`company_words.txt`) as reusable raw material for Level 5's more complex pattern-based attack.

---

### Step 4: Level 3 — Social Platform, Personal-Information Profiling via CUPP (`social.thm:5003`)

- **Action:** Opened `http://10.112.160.152:5003/login`, a Facebook-style **social** platform login page, which displayed an explicit hint: *"Use the details from jobs.thm to generate Marco's password."*

  ![social.thm login page showing the hint to derive Marco's password from jobs.thm](Screenshots/Screenshot8.png)

- **Information gathered:** Returning to the now-accessible `jobs.thm:5002` employee portal (using the Level 2 credentials), Marco's own **Employee Profile** page exposed exactly the personal details the hint pointed to:

  ![Marco Bianchi's employee profile showing name, surname, nickname, and birthdate](Screenshots/Screenshot7.png)

  | Field | Value |
  |---|---|
  | First Name | Marco |
  | Surname | Bianchi |
  | Nickname | marky |
  | Birthdate (DDMMYYYY) | 14021995 |

- **Tooling — CUPP (Common User Passwords Profiler):** These exact details were fed into Kali's pre-installed `cupp.py` in interactive mode to generate a personal-information-based wordlist:
  ```bash
  cupp -i
  > First Name: Marco
  > Surname: Bianchi
  > Nickname: marky
  > Birthdate (DDMMYYYY): 14021995
  [+] Saving dictionary to marco.txt, counting 3158 words.
  ```
- **Result:** The generated 3,158-entry wordlist was used directly against the social platform's login form:
  ```bash
  hydra -l marco -P marco.txt 10.112.160.152 -s 5003 \
    http-post-form "/login:username=^USER^&password=^PASS^:Invalid credentials."
  ```
  ```
  [5003][http-post-form] host: 10.112.160.152   login: marco   password: [REDACTED]
  ```
- **Level 3 answer:** `[REDACTED]`
- **Why it mattered:** This step chained two separately-compromised services together — the employee portal's own exposed personal data became the direct input for cracking the social platform's password, illustrating how a seemingly low-impact information disclosure (an employee profile page) can directly enable compromise of an entirely different system.

---

### Step 5: Level 4 — Hash-Named Profile Picture Disclosure (`social.thm:5003`)

- **Action:** Now logged into `social.thm` as `marco`, Marco's profile picture was opened directly in a new browser tab to inspect it in isolation.
- **Finding:** The platform renames every uploaded image to the **SHA256 hash of its original filename**, saved in the format `(SHA256).png` — and opening the image directly exposed that hashed filename plainly in the browser's own address bar / tab title, with no further digging required:
  ```
  d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b.png
  ```
- **Identification and cracking:** The 64-character hex string was first fingerprinted with `hashcat --identify`, which — given its structure alone — matched eight possible modes (SHA2-256, SHA3-256, Keccak-256, GOST variants, salted/iterated SHA256 combinations). Mode `1400` (raw SHA2-256) was tried first as the most common/likely candidate:
  ```bash
  hashcat --identify "d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b"
  hashcat -a 0 -m 1400 "d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b" \
    /usr/share/wordlists/rockyou.txt
  ```
  ```
  d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b:[REDACTED]
  ```
  The hash cracked successfully against `rockyou.txt` in under 2 seconds at only 512/14,344,384 candidates tried (0.00% progress) — confirming it as a plain, unsalted SHA256 of a common dictionary word, with no custom cost factor or iteration slowing the attack down (unlike the bcrypt hash cracked earlier in this engagement, this hash type has none of bcrypt's deliberate slowness).
- **Level 4 answer:** `[REDACTED]` *(submitted without a file extension, per the room's expected answer format)*
- **Why it mattered:** A filename-obfuscation scheme intended to prevent guessing an uploaded file's original name instead became directly reversible the moment the underlying string was a common, crackable dictionary word rather than something high-entropy (e.g. a random token or a long personal phrase) — hashing alone, without a per-file salt, provided no real protection against a 14-million-word dictionary attack.

---

### Step 6: Level 5 — Self-Disclosed Password Pattern → Custom Wordlist → SSH Compromise

- **Action:** Browsing Marco's `social.thm` feed (now that the account was fully accessible) surfaced a post where Marco publicly described his own password-creation habit:

  > *"My tip for strong passsord: I take a **company keyword**, **capitalize** it, then append the **year** like 2024 or any other number and an **exclamation mark**."*

  ![social.thm feed post revealing Marco's self-described password pattern, tagged with keywords](Screenshots/Screenshot9.png)

  The post itself was tagged with several of the same company keywords already harvested in Level 2 (`security`, `excellence`, `innovation`, `digital`, `cloud`).

- **Wordlist construction:** The company keyword list from Level 2 (`company_words.txt`, originally `5002_crawled_wordlist.txt` from `cewl`) was reused and transformed to match Marco's exact stated rule:

  1. **Capitalize the first letter of every keyword** with `awk`:
     ```bash
     awk '{print toupper(substr($0,1,1)) substr($0,2)}' company_words.txt > company_words_cap.txt
     ```
  2. **Generate a plausible range of years, each suffixed with `!`:**
     ```bash
     seq 2000 2026 | awk '{print $0"!"}' > seq.txt
     ```
  3. **Combine every capitalized keyword with every year+`!` suffix** using hashcat's combinator attack (`-a 1`), purely as a wordlist generator (`--stdout`, no hash involved):
     ```bash
     hashcat --stdout -a 1 company_words_cap.txt seq.txt > final_wordlist.txt
     ```
     Producing 2,943 precisely-shaped candidates matching the stated rule exactly (`Apply2000!`, `Apply2001!`, … `Support2024!`, etc.).

- **Result:** This custom wordlist was used directly against the SSH service with the known username `marco`:
  ```bash
  hydra -l marco -P final_wordlist.txt ssh://10.112.160.152
  ```
  ```
  [22][ssh] host: 10.112.160.152   login: marco   password: [REDACTED]
  ```
  The successful password matched the exact rule Marco had publicly described — a capitalized company keyword, followed by a year, followed by `!`.
- **Level 5 answer:** `[REDACTED]`
- **Why it mattered:** This was the clearest demonstration in the entire engagement of why a *stated password-creation habit*, even without revealing the password itself, is itself a critical piece of information disclosure — turning what would otherwise be a reasonably large brute-force search space into a precisely-bounded ~2,900-candidate wordlist that cracked the final, highest-value target (direct SSH access to the host) almost instantly.

---

## Root Causes

| # | Root Cause | Affected Service |
|---|---|---|
| 1 | Factory-default administrator credentials never changed after deployment | FirewallOS (`firewall.thm:5001`) |
| 2 | Password chosen as a plain, unmodified company-branding keyword | Employee Portal (`jobs.thm:5002`) |
| 3 | Password directly derivable from personal information exposed elsewhere (own employee profile) | Social Platform login (`social.thm:5003`) |
| 4 | Filename obfuscation relying on an unsalted hash of a guessable/dictionary string | Social Platform uploads (`social.thm:5003`) |
| 5 | Password-creation *habit* publicly disclosed, collapsing the brute-force search space to a small, structured set | SSH (`marco@10.112.160.152:22`) |

## Closing Notes

Every one of the five findings traces back to the same single root cause described in the room's own scenario: **a systems administrator under operational pressure reused weak, predictable, pattern-based credentials across every system he touched.** No step in this chain required a software vulnerability, a misconfigured permission, or an exploit of any kind — each compromise was purely a function of *password choice and personal/organizational information exposure*, reinforcing that credential hygiene and OSINT-awareness are frequently the deciding factor in real-world compromise, even when every other layer of a system's technical security is otherwise sound.
