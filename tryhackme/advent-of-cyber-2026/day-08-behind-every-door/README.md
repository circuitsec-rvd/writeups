# Behind Every Door (Day 8): Directory Brute Forcing and `.env` File Exposure

## 1. Metadata

| Field | Value |
|---|---|
| Platform | TryHackMe (Advent of Cyber — Day 8) |
| Lab / challenge | Behind Every Door |
| Difficulty declared by the platform | Easy |
| Category declared by the platform | Web enumeration / Directory Brute Forcing [Observed in the lab objective] |
| Execution date | 2026-12-13 |
| Document date | 2026-12-17 |
| Track | Application/product (web) |
| Status | Complete |
| Author | circuitsec-rvd |

## 2. Scope, authorization, and rules

- **Environment:** Authorized laboratory on the TryHackMe platform (`Advent of Cyber`, Day 8).
- **Target(s) in scope:** Web server of the fictional website *The Wareville Gazette* at `http://<REDACTED:target_ip>`.
- **Relevant platform rules:** [NOT SPECIFIED IN THE LAB].
- **Out of scope / not tested:** No other host or service outside the web application, on the target IP, was tested.

## 3. Summary

The lab assessed the *The Wareville Gazette* web application, where there were no visible links on the homepage to the administrative panel and no `robots.txt` file was available. Using the *directory brute forcing* technique with the `Gobuster` tool, the hidden `/admin/` directory was discovered and, by adding the `.env` extension to the search, the exposed configuration file `/config.env` was found. Reading this file revealed credentials in plain text that allowed authentication to the *Staff Portal* (`/admin/`), exposing the *Staff Dashboard* and internal article drafts. The root cause involves security through obscurity (the absence of links does not prevent discovery) combined with the public exposure of a sensitive configuration file.

### 3.1 Event chain

1. Initial inspection of the web application and absence of `robots.txt` (404 response) → **evidence:** [NOT RECORDED]
2. Directory enumeration with `Gobuster v3.8.2` and the `common.txt` wordlist identifying `/admin` (Status 301) → **evidence:** `img/01-enum-gobuster-dir.png` (**Observed**)
3. Enumeration with the `-x env` extension (`Gobuster v3.8.2`) identifying `/config.env` (Status 200, Size 76) → **evidence:** `img/02-enum-gobuster-env.png` (**Observed**)
4. Direct access to `http://<REDACTED:target_ip>/config.env` exposing `APP_NAME`, `CMS_USERNAME`, and `CMS_PASSWORD` → **evidence:** `img/03-expl-config-env.png` (**Observed**)
5. Authentication on the *Staff Login* page (`/admin/`) and access to the *Staff Dashboard* with the challenge flag → **evidence:** `img/04-enum-staff-login.png` and `img/05-foothold-staff-dashboard.png` (**Observed**)

## 4. Objectives

- **Lab objectives:** Explain what a hidden web page or directory is; understand the concept of *directory brute forcing*; use a real tool (`Gobuster`) to discover hidden pages; find an exposed configuration file and use it to authenticate to an administrative panel.
- **My objectives:** Practice web enumeration with `Gobuster` in the local environment and understand the difference between a *dictionary attack* and *pure brute force*, as well as the use of extensions (`-x`) during enumeration.

## 5. Environment and tools

| Tool | Version | Purpose |
|---|---|---|
| Gobuster | v3.8.2 | Directory and file enumeration (with and without the `env` extension) |
| Web browser | [NOT RECORDED] | Application inspection, reading `config.env`, and logging in to `/admin/` |
| SecLists (`Discovery/Web-Content/common.txt`) | [NOT RECORDED] | Wordlist used by Gobuster (`4751` entries in the simple scan; `9502` with `-x env`) |

- **Analyst system:** Linux with declarative management and a non-standard structure (non-FHS), with tools and wordlists isolated in dedicated storage, without using standard paths such as `/usr/share/wordlists`
- **Target architecture (if relevant):** [NOT RECORDED]

## 6. Methodology, enumeration, and analysis

### 6.1 Initial page reconnaissance

**Question:** Are there visible links, a login form, or a `robots.txt` file indicating internal areas on the website?

- **Observed during analysis:** All links on the homepage pointed to `#`, the search bar did not redirect to new areas, and the `/robots.txt` file returned HTTP `404`.
- **Decision:** Since there were no explicit references, proceed with automated directory enumeration (*directory brute forcing*).

### 6.2 Directory enumeration (Gobuster without an extension)

**Question:** Are there hidden directories on the web server that are present in the `common.txt` wordlist?

*Exact command in the terminal:* `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt`.

```text
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
[+] Url: http://<REDACTED:target_ip>
[+] Method: GET
[+] Threads: 10
[+] Wordlist: <REDACTED:nix_store_path>/seclists/Discovery/Web-Content/common.txt
[+] Negative Status codes: 404
[+] User Agent: gobuster/3.8.2
[+] Timeout: 10s
Starting gobuster in directory enumeration mode
.hta (Status: 403) [Size: 279]
.htaccess (Status: 403) [Size: 279]
.htpasswd (Status: 403) [Size: 279]
admin (Status: 301) [Size: 316] [--> http://<REDACTED:target_ip>/admin/]
index.html (Status: 200) [Size: 5548]
server-status (Status: 403) [Size: 279]
Progress: 4751 / 4751 (100.00%)
```

![Gobuster directory enumeration results](assets/01-enum-gobuster-dir.png))

*Figure 1 — Gobuster directory enumeration results identifying `/admin` (HTTP 301).*

**Interpretation:** The server returned `301` for `/admin`, redirecting to `/admin/` (the *Staff Login* page confirmed in `img/04-enum-staff-login.png`). The paths `.hta`, `.htaccess`, `.htpasswd`, and `server-status` returned `403 Forbidden`, not allowing direct reading.

![Staff Login page](assets/04-enum-staff-login.png)

*Figure 4 — Staff Login page accessed through the `/admin/` directory.*

**Decision:** Access `/admin/` in the browser and, when presented with the authentication screen without credentials, perform a new scan searching for configuration files with the `.env` extension.

### 6.3 File enumeration with an extension (`-x env`)

**Question:** Is there an exposed `.env` file in the web server's root directory?

*Exact command in the terminal:* `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env`

```text
Gobuster v3.8.2
[+] Url: http://<REDACTED:target_ip>
[+] Wordlist: <REDACTED:nix_store_path>/seclists/Discovery/Web-Content/common.txt
[+] Extensions: env
[... N lines omitted ...]
.hta (Status: 403) [Size: 279]
.hta.env (Status: 403) [Size: 279]
.htaccess.env (Status: 403) [Size: 279]
.htaccess (Status: 403) [Size: 279]
.htpasswd (Status: 403) [Size: 279]
.htpasswd.env (Status: 403) [Size: 279]
admin (Status: 301) [Size: 316] [--> http://<REDACTED:target_ip>/admin/]
config.env (Status: 200) [Size: 76]
index.html (Status: 200) [Size: 5548]
server-status (Status: 403) [Size: 279]
Progress: 9502 / 9502 (100.00%)
```

![Gobuster extension-aware enumeration](assets/02-enum-gobuster-env.png))

*Figure 2 — Gobuster extension-aware enumeration identifying `config.env` (HTTP 200).*

**Interpretation:** Adding the `env` extension doubled the number of requests (`4751` → `9502`) and revealed the `config.env` file with status `200 OK` and a size of `76` bytes.
**Decision:** Open `http://<REDACTED:target_ip>/config.env` in the browser to inspect its contents.

### 6.4 Reading the exposed file and authentication

**Observed (`img/03-expl-config-env.png`):** The browser displayed three variables in plain text:

```text
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=<REDACTED:username>
CMS_PASSWORD=<REDACTED:password>
```

![Exposed config.env file contents](assets/03-expl-config-env.png)

*Figure 3 — Contents of `config.env` exposing CMS credentials in plaintext.*

These credentials were entered into the *Staff Login* form (`/admin/`), resulting in access to the *Staff Dashboard* (`img/05-foothold-staff-dashboard.png`), which displayed `3` drafts (*Drafts*), `128` published articles, and `1` pending review, in addition to the challenge flag `<REDACTED:flag>`.

![Authenticated Staff Dashboard](assets/05-foothold-staff-dashboard.png)

*Figure 5 — Staff Dashboard accessed using the credentials exposed in `config.env`.*

## 7. Tested hypotheses and rabbit holes

| # | Hypothesis | Why it seemed promising | Test performed | Observed result | Status |
|---|---|---|---|---|---|
| H1 | `robots.txt` would list hidden paths | Common in web applications for indexing control | Access to `/robots.txt` | `404` response | Discarded |
| H2 | Homepage links and search would lead to internal areas | News applications commonly have category/search links | Manual navigation through links and search | Links pointed to `#` and the search did not leave the page | Discarded |
| H3 | The `.hta`, `.htaccess`, `.htpasswd`, and `server-status` files would be accessible | They were returned as found by Gobuster | Gobuster scan / direct access | `403 Forbidden` status | Discarded |

## 8. Finding and root cause

- **Observed symptom:** The administrative panel (`/admin/`) and the configuration file (`config.env`) were directly accessible through HTTP GET requests without adequate protection.
- **Mechanism:** Although there were no links to `/admin/` or `config.env` on the homepage, the lack of access control on the `config.env` file allowed any visitor who knew or guessed its name to read the CMS credentials in plain text.
- **Root cause:** Reliance on security through obscurity (assuming that unlinked files/pages will not be found) and storage/exposure of an `.env` file in a public web server directory.
- **Confidence level:** **Confirmed** by the Gobuster output and browser screenshots (`165733`, `165749`, `165652`, `165846`).

## 9. Evidence and reproducible steps

| Step | Action | Evidence | File |
|---|---|---|---|
| 1 | Directory scan with `Gobuster v3.8.2` (`common.txt`) | Identification of `/admin` (Status 301) | `img/01-enum-gobuster-dir.png` |
| 2 | Access to the *Staff Login* form at `/admin/` | Login screen requesting `USERNAME` and `PASSWORD` | `img/04-enum-staff-login.png` |
| 3 | File scan with the `-x env` extension | Identification of `config.env` (Status 200, Size 76) | `img/02-enum-gobuster-env.png` |
| 4 | Reading `/config.env` in the browser | Exposure of `APP_NAME`, `CMS_USERNAME`, and `CMS_PASSWORD` | `img/03-expl-config-env.png` |
| 5 | Login to the *Staff Portal* | Access to the *Staff Dashboard* and display of `<REDACTED:flag>` | `img/05-foothold-staff-dashboard.png` |

**Prerequisites for reproduction:** The challenge target machine started on the TryHackMe network, with `Gobuster` and the `common.txt` wordlist (SecLists) available.

### 9.1 Challenge

- **File:** `img/06-debrief-action-points.png`
- **What it shows:** The TryHackMe platform's *Your mission debrief* screen displaying the **Practice extension-aware enumeration** *Action point*, which recommends adding extensions such as `-x env, php, or txt` during `Gobuster` scans to identify sensitive files alongside directories.

![TryHackMe mission debrief action point](assets/06-debrief-action-points.png)

*Figure 6 — TryHackMe debrief highlighting the "Practice extension-aware enumeration" action point.*

- **Additional completion file:** `img/07-conclusao-day08.png` (the *Day 8 · Behind Every Door* completion screen, *8 of 24 rooms completed*).

![TryHackMe Day 8 completion screen](assets/07-conclusao-day08.png)

*Figure 7 — TryHackMe completion screen for Day 8: Behind Every Door.*

## 10. Demonstrated impact and limitations

- **Demonstrated:** Discovery of the administrative panel (`/admin/`), unauthenticated reading of administrative credentials in `config.env`, and successful authentication to the *Staff Dashboard*, with visibility into the list of internal drafts (*Two Strangers Spotted Casing Downtown Storefronts*, *Winter Farmers Market Vendor List Finalized*, *City Council Budget Follow-Up*) and the challenge flag.
- **Not demonstrated (possible, but not tested):** Actual publication/editing of articles and access to the *Articles*, *Staff*, and *Settings* tabs. They are not interactive in the lab.
- **Test limitations:** Fictional environment controlled as an educational laboratory.

## 11. Mitigations and Remediation

<!-- Link each measure to the root cause or identified risk. Distinguish structural remediation, containment, investigation, and defense in depth. -->

| Root cause | Recommended remediation | Type | How to verify the remediation |
|---|---|---|---|
| Exposure of `config.env` in the public web directory | Move configuration/environment files outside the *web root* and block access to `.env` files on the web server | Root cause | Repeat the HTTP request to `/config.env` and confirm a `403` or `404` response |
| Reliance on security through obscurity for the `/admin/` panel | Maintain strong authentication (and do not rely on the path being hidden) | Defense in depth | Verify that `/admin/` requires valid credentials even when the path is known |
| Lack of scan monitoring | Monitor patterns of fast and repetitive requests typical of *directory brute forcing* | Mitigation | Run an authorized test scan and validate that an alert is generated in the logs |
| Exposure of administrative credentials in plain text (`CMS_USERNAME` and `CMS_PASSWORD`) | Immediately reset/rotate the exposed credentials. Check whether the same secrets may have been reused in other accounts or services and rotate those as well, where applicable. | Containment | Confirm that the previous credentials no longer allow authentication and that any reused credentials have been replaced. |
| Possibility of authenticated sessions remaining active after credential compromise | Revoke all active sessions associated with the compromised account, including session cookies, access tokens, and *refresh tokens*, where applicable. Password reset alone does not guarantee that existing sessions are invalidated. | Containment | Confirm that previously established sessions no longer allow access and that old tokens cannot be used to renew sessions. |
| Possible misuse of the credentials before containment | Review authentication and audit logs from the earliest possible date of exposure until containment. Investigate successful logins, access origins, established sessions, and administrative operations performed through the compromised account. | DFIR investigation | Correlate events by time, account, source IP, session, and action performed. Document confirmed, suspicious, or inconclusive activities. If sufficient logs are unavailable, record the investigation limitation. |
| Possibility of other secrets being exposed in the same environment | Check for configuration files, credentials, and other secrets in public directories, repositories, deployment artifacts, and accessible backups. Remove additional exposures and replace compromised secrets. | Eradication | Repeat authorized checks in the identified locations and confirm that the files and secrets are no longer publicly accessible. |
| Availability of administrative audit logs not demonstrated in the lab | Ensure that authentication events and administrative operations are logged and retained, including identity, time, origin, result, and action performed. Centralize the logs and restrict unauthorized modifications to them. | Defense in depth | Perform test administrative operations and confirm that the corresponding events are recorded, preserved, and available for retrospective investigation. |
| Possibility of excessive administrative privileges | Apply the principle of least privilege, review the administrative account's permissions, and implement MFA for privileged access. | Defense in depth | Verify that the account has only the necessary permissions and that administrative access requires the authentication factors defined by the security policy. |

**Lab limitation:** The additional measures for containment, session revocation, and retrospective investigation are recommendations for a real-world credential compromise scenario. They were not performed or validated in this challenge environment.

## 12. Lessons learned

- Adding targeted extensions (such as `-x env`) to `Gobuster` is essential: the directory-only scan revealed `/admin`, but did not detect `config.env`.
- Security through obscurity does not protect resources: even without visible links or a `robots.txt` file, the `/admin/` panel was located within seconds using a common wordlist (`common.txt`).
- For standard paths that do not follow FHS; the path/environment variable (`$WORDLISTS_PATH`) must be used.

## 13. References

- **Lab material:** TryHackMe — *Advent of Cyber, Day 8: Behind Every Door*.
- **Tool used:** Gobuster v3.8.2 (terminal output).
- **Wordlist used:** SecLists `Discovery/Web-Content/common.txt`.

---

## Observed exploitation, foothold, and escalation

### Observed exploitation
- **Exploited precondition:** Public exposure of `config.env` (Section 8).
- **What was done:** Discovery using `Gobuster v3.8.2` with `-x env`, reading the file in plain text through the browser, and using the credentials in the login form at `/admin/`.

### Foothold
- **Context obtained:** Authenticated session as user `<REDACTED:username>` in the *Staff Dashboard* of *The Wareville Gazette CMS* (`img/05-foothold-staff-dashboard.png`).

### Escalation
- **From → to:** Not applicable in this lab (the objective was access to the administrative panel).

## Detection and monitoring

| Observed behavior | Data source that would record it | Did it exist in the lab? | Detection idea | Validated? |
|---|---|---|---|---|
| Fast scan with `4751` to `9502` consecutive GET requests (`User-Agent: gobuster/3.8.2`) | Web server access logs (HTTP) | TO BE CONFIRMED | Alert on a high volume of `404`/`403` responses originating from the same IP within a short period or on the presence of a *fuzzing* tool's `User-Agent` | No |

## Glossary

| Term | Short definition |
|---|---|
| Directory brute forcing | An automated technique of sending requests for thousands of possible directory and file names from a *wordlist* to a web server to discover unlinked paths. |
| Gobuster | A command-line tool written in Go for *brute forcing* directories, files, DNS subdomains, and *virtual hosts*. |
| Wordlist | A plain-text file containing one candidate (directory name, file name, or password) per line. |
| Dictionary attack | An attack that first tests realistic/common guesses based on a list, rather than all possible combinations. |
| Pure brute force | A method that exhaustively tests all possible combinations in sequence, making it slower. |

---
