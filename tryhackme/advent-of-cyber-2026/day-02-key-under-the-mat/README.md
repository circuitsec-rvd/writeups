[20261202-1910]
[-> Wednesday]
[--> 1st Week of December, Day 4]

---

# Write-up: Key Under the Mat (Advent of Cyber 2026 — Day 02)

### 1. Mission Briefing

> **Scenario:**
> "McSkidy's dashboard had been blinking non-stop since dawn. Dozens of alerts poured in overnight, but one alert made her stomach drop: unauthorised access confirmed on SleighTrack, the town's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and tampered with shipment routes for three entire regions."
>
> **Objective:**
> "Analyze password weaknesses across Wareville's elf accounts using the offline PassSec simulator (`The Break-In`, `The Stalker's Notebook`, and `The Spare Key`), demonstrate how credential stuffing and OSINT profiling escalate a single breach into full account takeover, and remediate the exposure with a password manager and MFA."

![Common human password failure patterns mapped during baseline review](./assets/common_password_errors.png)

---

### 2. Mission 01: The Break-In (Attacker Checklist & Entropy Triage)

#### A. Understanding the Attacker's Execution Order
Rather than starting with raw brute force, credential attacks follow a cost-ordered checklist from fastest/cheapest to slowest/most expensive:

1. **Top Leaked & Common Passwords:** (`123456`, `password`, `qwerty`) — cracked in milliseconds.
2. **Dictionary Words, Names, Teams & Pets:** Single lexical entries — cracked in seconds.
3. **Word + Number or Year:** (`sunset2019`) — exploits predictable human habits.
4. **Predictable Symbol Substitutions (*Leetspeak*):** (`P@ssw0rd!`, `Adm1n2020`) — automatically reversed by rule sets (`a -> @`, `o -> 0`, `s -> $`, `i -> 1`).
5. **Exhaustive Brute Force (Last Resort):** Trying every character combination; only feasible against short strings.

During the interactive walkthrough:
* `sunset2019` bypassed the top leaked list and raw dictionary checks, but failed immediately at **Word + Year**.
* `P@ssw0rd!` failed at **Letter-for-Symbol Swaps**, confirming that predictable substitutions add negligible cryptographic strength.
* Four unrelated CSPRNG-selected words (`river otter maple cloud`) neutralized every shortcut on the checklist, forcing an infeasible exhaustive search.

#### B. 20-Password Audit Challenge (Score: 20/20)
I evaluated all 20 candidate credentials against the attacker checklist before submitting:

| # | Candidate Password | Classification | Technical Reasoning |
| :--- | :--- | :--- | :--- |
| 01 | `acorn feather quartz willow` | **Survives** | Four unrelated words; high length and no semantic link for dictionary shortcuts. |
| 02 | `Adm1n2020` | **Cracked** | Predictable leetspeak (`1 -> i`) on a dictionary word + year suffix. |
| 03 | `7yQ$mK2pLxRt9nZ` | **Survives** | 15-character high-entropy random string across all character classes. |
| 04 | `kX9!q` | **Cracked** | Random character mix, but 5 characters is too short to resist raw brute force. |
| 05 | `velvet cactus harbor plum` | **Survives** | Long multi-word passphrase with unrelated random nouns. |
| 06 | `Soccer2019` | **Cracked** | Common noun + year pattern (`Word + Year` rule). |
| 07 | `123456` | **Cracked** | Top global leaked password; instant hit on step 1. |
| 08 | `iloveyou` | **Cracked** | Ubiquitous leaked phrase; instant hit on step 1. |
| 09 | `jL8wQznFtkPa3xR` | **Survives** | 15-character random alphanumeric string with mixed case. |
| 10 | `Tiger2024` | **Cracked** | Dictionary noun + year pattern. |
| 11 | `P@ssword` | **Cracked** | Single leetspeak swap (`@ -> a`) on the most common dictionary target. |
| 12 | `xhqzvupmertbn` | **Survives** | 13 random lowercase characters; no dictionary words or patterns. |
| 13 | `elephant` | **Cracked** | Single plain dictionary word. |
| 14 | `quiet glacier violin nine` | **Survives** | Four unrelated words providing strong length and unpredictability. |
| 15 | `zprmvqxutbnhskcw` | **Survives** | 16 random lowercase characters; demonstrates that length + randomness alone defeats shortcuts. |
| 16 | `qwerty123` | **Cracked** | Classic keyboard walk pattern + sequential digits. |
| 17 | `dolphin` | **Cracked** | Single plain dictionary word. |
| 18 | `b3Kx9mQwZaFtrQp` | **Survives** | 15-character random mixed-case alphanumeric string. |
| 19 | `gecko harbor lantern comet` | **Survives** | Unrelated multi-word passphrase with zero predictable structure. |
| 20 | `otter maple river cloud` | **Survives** | High-length random word combination forcing infeasible brute force. |

![PassSec Mission 01 — 20/20 Password Checklist Audit Results](./assets/mission01_break_in_audit.png)

---

### 3. Mission 02: The Stalker's Notebook (OSINT Profiling & Targeted Wordlists)

#### A. Case Study: Elf Maya R. (`@maya`)
When generic wordlists fail against a user who avoids global top-10 passwords, attackers pivot to **Open-Source Intelligence (OSINT)** to build a target-specific wordlist (similar to automated tools like **CUPP** or **CeWL**). Reviewing Maya's public posts exposed high-value personal anchors:
* Pet name: `Coco`
* Birth year derived from upcoming 32nd birthday: `1994`
* Hometown & favorite sports team: `Bristol`, `Tigers`

Even though Maya applied a leetspeak substitution (`o -> 0`) to create `C0co1994`, automated rule engines generated permutations of her personal attributes (`Coco1994`, `Maya1994`, `Tigers94`, `C0co1994`) and compromised the account immediately. Replacing personal anchors with four unrelated CSPRNG words (`KettleHarborVioletSpoon`) completely severed the OSINT attack path.

![Elf Maya R. OSINT attribute extraction and automated guess list match](./assets/mission02_maya_osint_match.png)

#### B. Targeted OSINT Exploitation (Score: 3/3)
I audited three additional public elf profiles to extract credential candidates and map secondary social engineering vectors:

| Target Profile | Extracted OSINT Anchors | Cracked Password | Attempts | Secondary Spear-Phishing Vector Identified |
| :--- | :--- | :--- | :--- | :--- |
| **Elf Jake T.** (`@jaket`) | Car name (`Bessie`), graduation year (`2015`), city (`Denver`), routine (`Friday pizza`), band (`Nickels`) | `Bessie2015` | 1/5 | Geo-targeted relocation lure ("New Denver resident welcome") or Friday pizza discount pretext. |
| **Elf Priya K.** (`@priya.k`) | Cat name (`Milo`), wedding year (`2019`), hobbies (`cycling 50 miles`, `wine night`), travel (`Bali`) | `Milo2019` | 1/5 | Endurance cycling milestone reward or travel/hospitality loyalty phishing pretext. |
| **Elf Tom R.** (`@tomr`) | First name (`Tom`), championship year (`2011`), routine (`coffee shop`), `new job`, `gaming setup` | `Tom2011` | 5/5 | Onboarding IT/HR phishing pretext exploiting anxiety around his first day at a new job. |

![Elf Jake T. OSINT credential compromise](./assets/mission02_jake_profile.png)

![Elf Priya K. OSINT credential compromise](./assets/mission02_priya_profile.png)

![Elf Tom R. OSINT credential compromise](./assets/mission02_tom_profile.png)

---

### 4. Mission 03: The Spare Key (Credential Stuffing, Blast Radius & MFA)

#### A. Credential Stuffing Simulation (`sam.rivera@example.com` / `Sunshine2015`)
Using a leaked credential pair from a low-criticality breach (`PizzaGo_users.txt`, 48,213 records), I tested the exact same credentials across Elf Sam's other services:

| Service | Login Result | Security Posture & Blast Radius Assessment |
| :--- | :--- | :--- |
| **MailBox** | **Compromised** | **Critical Single Point of Failure:** Email acts as the master recovery key for every linked account via password-reset flows, exposing personal/corporate communications and contacts. |
| **Snapgram** | **Compromised** | **Social & Extortion Pivot:** Full access to private messages, photos, and social graph enables impersonation, blackmail, and lateral phishing against Sam's contacts. |
| **NorthBank** | **Blocked** | Survived purely by luck because Sam happened to set a different password. |
| **ShopMart** | **Blocked** | Survived purely by luck due to a non-reused credential. |
| **CloudDrive** | **Blocked by MFA** | Password matched (`Sunshine2015`), but login was halted by **Two-Step Verification (MFA)** requiring a 6-digit possession code sent to Sam's phone (`••92`). |

![Snapgram account takeover demonstrating lateral social engineering and extortion risk](./assets/mission03_snapgram_takeover.png)

![CloudDrive login halted by Multi-Factor Authentication despite valid password](./assets/mission03_clouddrive_mfa_block.png)

#### B. Containment & Remediation via Password Vault
I provisioned a password manager vault for Elf Sam and rotated every reused credential (`MailBox`, `Snapgram`, and `PizzaGo`) to unique, high-entropy CSPRNG strings (`#DLAgg$J5YEpd@`, `uoD8m59Z9jSw5n`, `uGL7Posb%fZLSd`). Re-running the credential stuffing attack with the leaked `Sunshine2015` credential failed across all services, isolating the `PizzaGo` breach strictly to its origin.

![Elf Sam's Password Vault configured with unique high-entropy credentials per service](./assets/mission03_sam_vault_remediation.png)

---

### 5. Analytical Reflections & Engineering Takeaways

Even though the simulated exercises in Day 02 are introductory, analyzing the underlying mechanics highlights several critical security engineering principles:

* **Why Length Without Randomness Still Fails:** A sequential string like `1234567890123456` has 16 characters, yet its effective entropy is near zero because deterministic patterns are covered by early wordlists and keyboard-walk generators. Length only scales security exponentially ($H = L \times \log_2 N$) when characters or words are drawn independently.

* **Human Inability to Generate True Entropy:** Cognitive biases prevent humans from acting as reliable random generators. We lean toward semantic associations, avoid repeated adjacent characters, and apply predictable positional habits (capitalizing the first letter, appending digits/symbols at the end). True randomness requires a **CSPRNG**.

* **Entropy Alone Cannot Defeat Password Reuse:** Even a 30-character random password collapses to zero protection across other services if reused and leaked in a single third-party breach. Strict **1:1 credential isolation** (via a password manager) plus **MFA** on high-value accounts (especially primary email) eliminates blast radius.

* **OS Endpoint & Mobile PIN Threat Models:** Credential strength must match the underlying verification architecture. Offline-crackable secrets (such as full-disk encryption passphrases like LUKS/BitLocker, `.kdbx` vault master passwords, or Windows NTLM hashes) require high cryptographic entropy because attackers can test billions of guesses per second on GPUs. Conversely, hardware-enforced PINs (mobile Secure Enclave/Titan M2 or Windows Hello TPM) rely on silicon rate-limiting and wipe policies, though short numeric PINs remain vulnerable to shoulder surfing prior to physical theft.

* **Future Project Roadmap (Offline Portuguese Password & Entropy Simulator):** Inspired by *PassSec*'s client-side privacy model, I plan to build an open-source, zero-telemetry password and entropy awareness game in **Portuguese** (starting as a desktop/web application on GitHub and later expanding to mobile) with randomized attack scenarios and real Shannon entropy calculations to help non-English-speaking users understand credential defense intuitively.
