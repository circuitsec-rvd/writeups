[20261201-1525]
[-> Tuesday]
[--> 1st Week of December, Day 3]

---

# Write-up: Who's Home? (Advent of Cyber 2026 — Day 01)

### 1. Mission Briefing

> **Scenario:**
> "McSkidy stops and takes a deep breath. She has managed to regain access to her SOC (Security Operations Centre), but it seems her worries were true... she's HOME ALONE! With everyone gone, she would expect the cyberspace across Wareville to be silent, but that's not quite the case. From her SOC she has detected signs that she's not quite alone here. This could mean either one of her townspeople also did not fall for the suspicious holiday offer, or... we have an unwanted guest in Wareville. One that means the town harm, and McSkidy is the only one able to stand in their way."
>
> **Objective:**
> "Assess user accounts on the ElfOS workstation (`MCSKIDY-PC`), review account creations and logon events using Local Users and Groups and Event Viewer, identify the unauthorized persistence account, and disable it."

---

### 2. Full Environment Enumeration and Artifact Triage

Before looking at any guided hints, I performed a complete sweep of `MCSKIDY-PC` across user management tools, internal messages, desktop notices, deleted files, and local applications to establish a full operational baseline.

#### A. Local Users and Groups Audit (`lusrmgr.msc`)
I enumerated all **8 local user accounts** and **4 local groups** (`Administrators`, `Backup Operators`, `Guests`, and `Users`):

* **`Administrator` (Built-in):** Active (`Account is disabled` unchecked) with `Password never expires` enabled, and member of `Administrators`. Flagged as a high-risk exposure since built-in administrative accounts should remain disabled unless actively used for recovery.
* **`Guest` (Built-in):** Properly disabled (`Account is disabled` checked) and restricted to `Guests`. Ruled out as an attack vector.
* **`McSkidy_Admin`:** Active SOC Lead account, member of `Administrators`. Verified as legitimate.
* **`vihari`:** Active IT Lead account, member of `Administrators`. Verified as legitimate.
* **`svc_backup`:** Nightly Backup Service Account with `Password never expires` enabled, member of `Backup Operators`. Expected behavior for automated backup routines.
* **`holly`:** Standard user (`Users` group) belonging to Town Records.
* **`buzz`:** Active standard user (`Users` group) with no account description. Flagged for further verification.
* **`betti_user`:** Active user with **no account description**, `Password never expires` enabled, and direct membership in the privileged **`Administrators`** group. Immediately flagged as the primary unauthorized persistence candidate.

![Built-in Administrator account properties showing active status](./assets/administrator_properties.png)

#### B. Internal Mail Triage (`mcskidy@tbfc.example`)
I reviewed all six messages in the inbox to correlate staff schedules and identify external threats:

1. **Phishing Lure (`TBFC People & Culture` — 30 Nov, 07:58):** Already flagged by McSkidy (`Flagged by McSkidy: phishing`). Originated from `rewards@tbfc-holidays.example` with a `Reply-To` header pointing to `noreply@tbfc-holiday-rewards.example` and a credential-harvesting URL (`https://tb-fc-holiday-rewards.example/claim-december?user=mc_skitty`).
2. **HR Announcement (`TBFC HR` — 30 Nov, 15:42):** Named **Vihari** (IT Lead) as Employee of the Month and explicitly noted that Vihari would log in remotely over the holidays to keep an eye on systems.
3. **Out-of-Office Auto-Reply (`Holly` — 30 Nov, 14:10):** Stated Holly would be away until **January 2** with no access to her email or computer.
4. **Secret Santa (`TBFC Secret Santa` — 25 Nov, 10:00):** Confirmed **Buzz** was the new intern (with a £10 gift limit).
5. **Venue Change (`TBFC Events` — 29 Nov, 11:05) & Town Hall Closure (`Wareville Town Hall` — 28 Nov, 09:30):** Operational notices confirming the Christmas party moved to Wareville Town Hall at 7pm and Town Hall closure from December 24–26.

#### C. Desktop Notice Board Inspection
I checked the pinned sticky notes on the workstation's **Notice Board**, uncovering critical operational rules:
* *"Reminder: the built-in Administrator account is for emergencies ONLY. Nobody should be using it! – Vihari"*
* *"Backups run every night at 2am. Please don't switch the workstation off! – IT"*
* *"Welcome to our new intern, Buzz! Be nice, it's his first week."* (confirming why `buzz` had a newly created account without a custom description yet).
* *"Holly is off until 2 Jan. Don't call unless the town is on fire."*
* Additional reminders: £10 Secret Santa limit (no singing fish), gingerbread theft warning, Christmas party venue at 7pm, and screen lock reminder.

![Notice Board warning regarding built-in Administrator usage and nightly backups](./assets/notice_board.png)

#### D. Recycle Bin Forensics (Root Cause Discovery)
I inspected the **Recycle Bin** and found three deleted files:
* `secret_santa_ideas.txt` (`C:\Users\McSkidy_Admin\Documents`, deleted `25/11/2026 10:12`)
* `old_party_playlist.txt` (`C:\Users\McSkidy_Admin\Documents`, deleted `26/11/2026 12:04`)
* `todo.txt` (`C:\Users\buzz\Desktop`, deleted `30/11/2026 16:48`)

Opening `todo.txt` revealed the root cause of the initial compromise:
> *"Admin password is STILL the default. Change it after the holidays!"*

This confirmed that the built-in `Administrator` account was left active with factory default credentials.

![Deleted todo.txt in Recycle Bin exposing default Administrator password](./assets/recycle_bin_todo.png)

#### E. Local Application Inspection (`Snake.exe`)
During workstation enumeration, I noticed a local game executable (`Snake`) on the desktop. To rule out hidden steganography, Easter egg clues, or an embedded backdoor trigger, I launched and tested the application directly (reaching a high score of 17). No hidden flags or operational artifacts were embedded in the binary itself, though its execution later correlated with an entry in the `Application` event log.

---

### 3. Event Viewer Forensics (`Application`, `Security`, and `System`)

I reviewed all three primary log channels in **Event Viewer**:

1. **Application Log:**
   * Confirmed `Nightly backup completed` events on `30/11/2026` and `01/12/2026` (`1198 files copied`), while noting missing completion records on `28/11` and `29/11` despite `svc_backup` logon entries.
   * Spotted an informational entry (`Event ID 3`) noting `Snake.exe` was run during working hours for 47 minutes.
2. **System Log:**
   * Reviewed standard OS startup events; no anomalous service installations or driver crashes were present.
3. **Security Log (`Event ID 4624` — Logon & `Event ID 4720` — User Account Created):**
   * Reconstructed the exact chronological sequence of events on `MCSKIDY-PC`:

| Timestamp | Event ID | Logon Type | Account / Action | Forensic Assessment |
| :--- | :--- | :--- | :--- | :--- |
| `18/11/2026 11:20:14` | `4720` | — | Account creation baseline | Initial workstation provisioning. |
| `28/11/2026 02:00:05` | `4624` | Scheduled | `svc_backup` | Legitimate 2:00 AM nightly backup logon. |
| `29/11/2026 02:00:02` | `4624` | Scheduled | `svc_backup` | Legitimate 2:00 AM nightly backup logon. |
| `29/11/2026 23:41:09` | `4624` | `10` (Remote) | `Administrator` | **Initial Breach:** Unauthorized remote logon exploiting the default password on the active built-in `Administrator` account. |
| `29/11/2026 23:47:36` | `4720` | — | `Administrator` created `betti_user` | **Persistence Creation:** Attacker created a rogue local account and added it to `Administrators`. |
| `29/11/2026 23:52:10` | `4624` | `10` (Remote) | `betti_user` | **Persistence Validation:** Attacker verified remote access using `betti_user` five minutes after creation. |
| `30/11/2026 02:00:04` | `4624` | Scheduled | `svc_backup` | Legitimate 2:00 AM nightly backup logon. |
| `30/11/2026 08:30:02` | `4624` | `2` (Local) | `holly` | **Anomalous Activity:** Local console logon recorded despite Holly's out-of-office notice stating she had no computer access until Jan 2. |
| `30/11/2026 08:47:15` | `4624` | `2` (Local) | `McSkidy_Admin` | Legitimate local logon by SOC Lead. |
| `30/11/2026 09:58:40` | `4624` | `2` (Local) | `vihari` | Legitimate local logon by IT Lead. |
| `30/11/2026 10:05:22` | `4720` | — | `vihari` created `buzz` | Legitimate account creation for the new intern `buzz`. |
| `30/11/2026 22:15:31` | `4624` | `10` (Remote) | `vihari` | Matches HR email confirming Vihari's remote holiday monitoring. |
| `01/12/2026 02:00:03` | `4624` | Scheduled | `svc_backup` | Legitimate 2:00 AM nightly backup logon. |
| `01/12/2026 03:12:47` | `4624` | — | `betti_user` | **Overnight Intrusion Activity:** Off-hours logon by the unauthorized persistence account. |
| `01/12/2026 08:00:12` | `4624` | `2` (Local) | `McSkidy_Admin` | Current investigation session start. |

![Event ID 4624 showing unauthorized remote logon to built-in Administrator](./assets/event_4624_admin_remote.png)

![Event ID 4720 showing Administrator creating the rogue betti_user account](./assets/event_4720_betti_created.png)

![Event ID 4624 showing remote logon validation on betti_user](./assets/event_4624_betti_remote.png)

---

### 4. Containment and Remediation

1. **Disabled Rogue Persistence Account:** In **Local Users and Groups** (`lusrmgr.msc`), opened `Users -> betti_user -> Properties`, checked **Account is disabled**, and clicked **Apply**. Disabling rather than deleting preserved the account's **SID** (*Security Identifier*) so historical Event Viewer entries remain tied to `betti_user`.
2. **Recommended Hardening Actions:**
   * Immediately change the built-in `Administrator` password and disable the account when not required for emergency maintenance.
   * Audit `holly`'s account activity and reset her credentials due to the suspicious local logon on `30/11/2026 08:30:02` while she was on leave.
   * Review why the nightly backup jobs on `28/11` and `29/11` logged authentication (`4624`) without a corresponding completion event in the `Application` log.

---

### 5. Key Takeaways

* **Holistic Triage Eliminates False Positives:** Cross-referencing HR emails, out-of-office replies, and desktop notices before reading raw logs made it straightforward to clear `buzz` and `vihari`'s late-night remote login while isolating `betti_user` and flagging `holly`'s anomalous login.
* **Disable Over Delete in DFIR:** Disabling an unauthorized account halts access immediately without stripping the SID mapping from Windows Security logs.
* **Default Credentials Remain a Top Initial Access Vector:** Leaving the built-in `Administrator` enabled with a default password allowed direct remote entry (`Logon Type 10`) without needing to exploit software vulnerabilities.
