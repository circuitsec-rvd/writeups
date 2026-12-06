[20261205-2055]
[-> Saturday]
[--> 1st Week of December, Day 7]

---

# Write-up: Open House (Advent of Cyber 2026 — Day 05)

### 1. Mission Briefing

> **Scenario:**
> "Everyone in Wareville received the same phishing email, yet each person believed it came from their own employer. To uncover how an external attacker crafted messages convincing enough to empty the entire town without breaching a single server, McSkidy investigates *The Wareville Gazette*'s public footprint to reconstruct the attacker's Open-Source Intelligence (OSINT) pipeline."
>
> **Objective:**
> "Audit *The Wareville Gazette*'s public web portal (`10.145.162.12`) using passive OSINT techniques: inspect `/robots.txt` for unlinked paths, enumerate the internal `/archive/` contributor page, inspect `WarevilleGazetteAnnualReport2025.pdf` and extract its hidden metadata with `exiftool`, correlate the leaked username with public staff profiles, automate `Disallow` path checks as proposed in the TryHackMe mission debrief, and define a pre-publication anti-leak checklist."

---

### 2. Investigation & Reasoning

#### A. Public Staff Directory (`http://10.145.162.12/`)
If the attacker emptied Wareville without compromising any server, every piece of context used to make the phishing emails believable had to be sitting in plain sight on public pages.

Browsing *The Wareville Gazette* portal (*Front Page*, *Our Team*, *Harbour*, *Town Council*, *Notices*) provided local context (such as ongoing coverage of the *Harbour Redevelopment* project and *Winter Markets*). Opening **Our Team** exposed the entire newsroom roster, job titles, and a deterministic corporate email format (`firstname.lastname@gazette.thm`):

| Staff Member | Role | Exposed Email Address |
| :--- | :--- | :--- |
| Marguerite Holloway | Editor | `marguerite.holloway@gazette.thm` |
| **Jamie Frostwood** | **Features Editor** | **`jamie.frostwood@gazette.thm`** |
| Priya Danniston | Harbour Correspondent | `priya.danniston@gazette.thm` |
| Ade Marchetti | Business Desk | `ade.marchetti@gazette.thm` |
| Tomas Bell | Photography | `tomas.bell@gazette.thm` |
| Nell Okonkwo | Subscriptions | `nell.okonkwo@gazette.thm` |

![The Wareville Gazette public staff directory exposing names, roles, and email pattern](./assets/01_staff_directory_our_team.png)

Most people treat a work email on a public page as harmless contact information, never realizing how concrete a target it becomes once paired with a role and internal details.

---

#### B. `robots.txt` & Unlinked Contributor Archive (`/archive/`)
Checking `http://10.145.162.12/robots.txt` revealed a single disallowed path:

```text
User-agent: *
Allow: /
Disallow: /archive/
```

![Inspecting /robots.txt and finding Disallow: /archive/](./assets/02_robots_txt_disallow.png)

`robots.txt` works strictly on **good faith** by legitimate search engine crawlers (Googlebot, Bingbot) so internal pages stay out of search results. It enforces zero authentication. Leaving `/archive/` unlinked from the main navigation menu (*Security Through Obscurity*) does nothing once `robots.txt` points directly to the folder.

Navigating manually to `http://10.145.162.12/archive/` opened an internal **Contributor Archive** page containing internal byline handles, personal bios, and filed board documents:
* `mholloway`: Marguerite Holloway (edited the Gazette since 2011; lives on the harbour road).
* **`jfrostwood`**: Jamie Frostwood (written for the Gazette since 2019, took over the features desk in 2023; covers the town council, harbour redevelopment, and winter markets; keen sea swimmer, reluctant cyclist).
* `pdanniston`: Priya Danniston (reports on the harbour and the fishing fleet; joined in 2022).
* `amarchetti`: Ade Marchetti (covers business and the local economy; compiles annual circulation figures).
* **Filed Document:** `Annual Report 2025 (PDF)` (`WarevilleGazetteAnnualReport2025.pdf`).

![Unlinked Contributor Archive page at /archive/ showing internal handles, bios, and board PDF](./assets/03_contributor_archive_page.png)

---

#### C. Annual Report Content & PDF Metadata (`exiftool`)
Opening `WarevilleGazetteAnnualReport2025.pdf` revealed internal board-only circulation figures (*"Prepared for the board. Not for circulation."*): print subscriptions declined slightly while online readership grew for the fourth consecutive year, online subscribers passed 4,000 in August, the *Harbour Redevelopment* series ran for eleven weeks, two new contributors joined the features desk in spring, and the subscriber portal was brought in-house in March to replace a third-party system used since 2019.

![Wareville Gazette Annual Report 2025 PDF marked Prepared for the board and Not for circulation](./assets/04_annual_report_2025_pdf.png)

Downloading the PDF and running `exiftool` locally exposed hidden authoring metadata embedded by the word processor:

```bash
exiftool WarevilleGazetteAnnualReport2025.pdf
```

| Metadata Field | Extracted Value | Investigative Significance |
| :--- | :--- | :--- |
| **Author** | `jfrostwood` | Links the internal board report directly to Jamie Frostwood's workstation username. |
| **Creator / Producer** | `Microsoft Word` | Confirms the desktop software used by editorial staff. |
| **Create / Modify Date** | `2025:11:14 09:42:17+00:00` | Reveals exact document creation timestamp. |
| **Title / Subject** | `The Wareville Gazette - Annual Report 2025` / `Circulation and readership review` | Confirms internal report classification. |

![ExifTool terminal output revealing Author jfrostwood and Microsoft Word metadata](./assets/05_exiftool_metadata_extraction.png)

#### Complete OSINT Correlation & Verification Answers
Combining all four public artifacts builds a high-trust phishing dossier against **Jamie Frostwood** without touching any restricted system:
1. **Staff Page:** Name (`Jamie Frostwood`), role (`Features Editor`), and email (`jamie.frostwood@gazette.thm`).
2. **`robots.txt`:** Exposed `/archive/`.
3. **PDF Content & Metadata:** Proved `jfrostwood` authored board reports in `Microsoft Word` and leaked internal operational changes (the March subscriber portal migration).
4. **Archive Bio:** Exposed personal hooks (*keen sea swimmer*, *reluctant cyclist*) and active beats (*town council*, *harbour redevelopment*, *winter markets*).

---

### 3. TryHackMe Debrief Challenge: Low-Effort `robots.txt` Automation

In the TryHackMe mission debrief (*Action points*), the platform proposed automating checks across all `Disallow` paths in `robots.txt` and logging their HTTP status codes so nothing gets missed on larger sites. To keep the solution as simple and low-effort as possible, I used a single shell `for` loop combining `grep` and `cut`:

![TryHackMe Mission Debrief Action Points proposing automated robots.txt Disallow verification](./assets/06_debrief_action_points.png)

```bash
for p in $(curl -s http://10.145.162.12/robots.txt | grep '^Disallow:' | cut -d' ' -f2); do echo "$p -> $(curl -s -o /dev/null -w '%{http_code}' http://10.145.162.12$p)"; done
```

```text
/archive/ -> 200
```

Any `Disallow` rule returning `200 OK` instead of `403` or `404` immediately flags an unauthenticated directory exposed through obscurity.

---

### 4. Practical Questions & Defensive Takeaways

#### A. Why ExifTool Warns That PDF Metadata Removal Is Reversible
While testing metadata cleanup locally (`exiftool -all= WarevilleGazetteAnnualReport2025.pdf`), the `Author` field disappeared from standard output, but ExifTool warned that PDF edits are reversible. Because PDFs store edits as incremental update blocks appended to the end of the file, the original metadata bytes remain inside the binary (`exiftool -pdf-update:all=` restores them). Permanently scrubbing a PDF before public release requires linearizing or re-rendering the file (such as `qpdf --linearize input.pdf output.pdf`) after stripping tags.

#### B. Why Email Exposure Feeds Targeted Phishing & Pre-Publication Checklist
Most people leak OSINT because they view an email address, a short bio, or an office PDF as isolated trivia rather than concrete building blocks for impersonation. Unlike a software vulnerability, **OSINT leaks cannot be patched once published**.

Before uploading files or staff pages to a public server:
* [ ] **Treat public uploads as permanent:** Never host internal drafts, board reports, or contributor notes on public web servers, even without menu links.
* [ ] **Never use `robots.txt` as access control:** Protect internal paths with real authentication or IP allowlists instead of `Disallow` entries.
* [ ] **Replace individual emails with role-based aliases:** Publish generic desk addresses (`newsdesk@`, `editorial@`, `subscriptions@`) instead of exposing `firstname.lastname@` patterns.
* [ ] **Scrub document metadata before publishing:** Strip `Author`, `Creator`, timestamps, and internal paths from PDFs, Office files, and images (`exiftool -all=` followed by `qpdf --linearize` for PDFs).
* [ ] **Keep public bios strictly professional:** Avoid posting personal hobbies, neighborhood streets, internal software tools, or system migration timelines in public staff profiles.
* [ ] **Audit `robots.txt` externally:** Run automated `Disallow` status checks against your own domain to catch exposed directories before attackers do.
