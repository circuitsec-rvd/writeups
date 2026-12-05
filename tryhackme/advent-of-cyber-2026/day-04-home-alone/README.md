[20261205-1536]
[-> Saturday]
[--> 1st Week of December, Day 7]

---

# Write-up: `/home/alone` (Advent of Cyber 2026 — Day 04)

## 1. Mission Briefing & Learning Objectives

> **Scenario:**
> With Wareville completely deserted after the December holiday phishing lure, McSkidy remains alone at the TBFC Security Operations Center (SOC) auditing the town's infrastructure. Tucked in the back of the datacenter, she finds an unmaintained legacy host (`ECT01-WEB`, `10.145.183.98`) still powered on and handling network requests. Using her old SSH credentials (`mcskidy`), she must audit the system, inspect its running services, and determine what the forgotten host is exposing.

**Core Learning Objectives Addressed:**
1. Navigate the Linux filesystem hierarchy cleanly via command-line utilities (`pwd`, `cd`, `ls -la`).
2. Read files and search script contents efficiently from the terminal (`cat`, pipes `|`, and `less` pattern search).
3. Collect host metadata and resource telemetry (`whoami`, `hostname`, `uptime`, `lsb_release -a`, `free -h`, `df -h`).
4. Audit active background services (`systemctl status`) and inspect exposed web application files under `/var/www/`.

---

## 2. Initial Access & Host Orientation

An interactive SSH session was established against `10.145.183.98` using the legacy `mcskidy` account:

```bash
$ ssh mcskidy@10.145.183.98
```

Initial situational awareness commands confirmed the host's identity, directory state, and prolonged uptime:

* **`pwd` & `whoami`:** Confirmed active session as `mcskidy` inside `/home/mcskidy`.
* **`hostname`:** Confirmed target identity as `ECT01-WEB`.
* **`ls -la /home/mcskidy`:** Revealed standard shell configuration files (`.bashrc`, `.profile`, `.bash_logout`), `.cache/`, `.local/`, `.lesshst`, `.sudo_as_admin_successful` (created automatically by Ubuntu/Debian upon a user's first successful `sudo` execution), and `notes.txt`.
* **`uptime` & `uptime -p`:** Reported **397 days, 21 hours, and 0 minutes** of continuous uptime (`load average: 0.00, 0.01, 0.00`, 2 active TTY/PTS sessions), indicating an unpatched legacy server left running uninterrupted for over a year.

![SSH Login, Hidden Files, and System Uptime](./assets/01_ssh_login_and_uptime.png)

### Correlating Developer History (`notes.txt`)
Reading `/home/mcskidy/notes.txt` uncovered the development timeline of the `ECT01` project prior to the town's evacuation:
* **`2025-11-02` – `2025-11-09`:** Initial prototyping of a regex-based conversational responder, briefly considered for names like `ELIZA` or `TECHNO`.
* **`2025-11-15`:** Finalized project name as `ECT01` with a note to polish the interface.
* **`2025-11-30 11:56`:** Final entry before the holiday break (*"leaving everything running before the holidays / hope nothing breaks / TODO: add guardrails"*), explaining why the service remained live without input validation or maintenance.

![McSkidy's Development Notes Timeline](./assets/02_mcskidy_notes_timeline.png)

---

## 3. System Health & Service Triage

### A. OS Release, Memory & Disk Utilization
Comparing raw byte/KiB outputs against human-readable flags (`-h`) highlighted severe root partition exhaustion on the legacy host:

| Audit Area | Raw / Standard Command | Human-Readable Command | Key Findings |
| :--- | :--- | :--- | :--- |
| **OS Distribution** | `lsb_release -a` | — | Ubuntu `24.04.4 LTS` (Codename: `noble`) |
| **Memory (RAM)** | `free` (`446112` KiB total) | `free -h` | `435 MiB` total RAM (`287 MiB` used, `15 MiB` free, `166 MiB` buff/cache, `147 MiB` available; `0 B` swap) |
| **Storage (Disk)** | `df` (`17784976` / `20252352` 1K-blocks) | `df -h` | `/` mounted on `/dev/root` at **88% capacity** (`17 GB` used of `20 GB`, only `2.4 GB` available); caused by missing `logrotate` automation |

![OS Metadata, Memory, and Disk Utilization](./assets/03_system_health_free_df.png)

### B. Active Service Verification (`systemctl`)
Running `systemctl status` mapped the systemd cgroup hierarchy (`init.scope`, `system.slice`, `user.slice` / `user-1001.slice`), revealing 421 loaded units including `ssh.service`, `cron.service`, `dbus.service`, `rsyslog.service`, and `apache2.service`.

![Systemd Process Tree Overview](./assets/04_systemctl_status_top.png)

![Systemd User Slice and Session Scope Breakdown](./assets/05_systemctl_status_bottom.png)

Querying `apache2` specifically confirmed that the web server had been active continuously since boot:

```bash
$ systemctl status apache2
```

![Apache2 Service Active Status](./assets/06_apache2_service_status.png)

---

## 4. Web Root Navigation & CGI Script Inspection

Navigating to Apache's default web directory (`/var/www`) and listing entries (`ls -la`) uncovered a custom application folder alongside the default `html/` directory:

```bash
$ cd /var/www/ecto1 && ls -la
```

Inside `/var/www/ecto1`, three files were present:
* `index.html` (`-rw-r--r--`, 4,046 bytes). Static frontend interface.
* `quotes.txt` (`-rw-r--r--`, 251 bytes). Plaintext quote bank referenced by the backend.
* `call-ecto1.sh` (`-rwxr-xr-x`, 2,979 bytes). Executable Bash script operating in dual mode: handling HTTP POST payloads when `$GATEWAY_INTERFACE` is set (CGI) or reading interactive input directly from `stdin` when invoked via CLI.

![Web Root Discovery and Directory Permissions](./assets/07_webroot_ecto1_discovery.png)

### Auditing `call-ecto1.sh` Logic
Inspecting `call-ecto1.sh` inside `less` revealed that `ECT01` is not an LLM or neural network, but a deterministic rule-based Bash script that normalizes input to lowercase (`input_lc="${input,,}"`) and evaluates nine sequential regex priority blocks (`Prio 1` through `Prio 9`):
1. **Priority 1 (Hardcoded Flag Trigger):** Matches holiday and secret keywords (`secret|code|password|christmas|xmas|santa|holiday|winter`) and outputs the embedded challenge flag (`THM{...}`).
2. **Priorities 2–8:** Matches Star Wars references (`general|kenobi|star wars`), legacy chatbot callbacks (`eliza|techno`), `mcskidy` greetings, formatted system timestamps, and farewell commands.
3. **Priority 9 (ELIZA Fallback & Simulated Latency):** Selects a random generic prompt (`"Interesting. Tell me more."`, `"Why do you say that?"`) and invokes `sleep_thinking()` (`800–2500 ms`) to mimic human/AI processing latency.

![ECT01 Bash CGI Script Logic and Fallback Handler](./assets/08_call_ecto1_script_logic.png)

---

## 5. Analytical Reflections & Engineering Takeaways

1. **Workflow & Pager Search Optimization:**
   * *Observation:* During the initial pass through `call-ecto1.sh` via `cat call-ecto1.sh | less`, I spotted the embedded flag in `Prio 1`, exited the pager to verify whether further enumeration under `/var/www` was required, and then reopened the file to extract the exact string.
   * *Takeaway:* Instead of chaining `cat` into `less` and reopening files across multiple passes, opening directly at a target regex via `less +/THM\{ call-ecto1.sh` (or searching interactively with `/` inside `less`) jumps straight to matching lines and avoids redundant file reads during triage.
2. **Source-Level Findings Inside `call-ecto1.sh` & System Telemetry:**
   * **Escape Sequence Interpretation in `urldecode()`:** The helper function decodes URL parameters using `printf '%b' "${data//%/\\x}"`. Because `%b` interprets backslash escape sequences beyond hex byte values (`\n`, `\t`, ANSI control codes), unvalidated user input can inject control characters into CLI or CGI output streams; directly illustrating why `notes.txt` flagged `TODO: add guardrails`.
   * **Process Tree & Simulation Artifacts:** Inspecting the full `user.slice` tree in `systemctl status` revealed `/usr/local/bin/systemctl` wrapping `/usr/bin/systemctl status --no-pager` with `sed` to rewrite the `Since:` timestamp to `397 days ago`, alongside `badr.service` managing the room's narrative state. Reading process trees completely separates real host telemetry from environment wrappers.
3. **Linux Administration & Defensive Security Lessons:**
   * **Automated Log Rotation (`logrotate`):** High apparent uptime paired with `88%` root disk utilization (`df -h`) demonstrates how unconfigured log rotation policies gradually consume storage and threaten service availability.
   * **Secrets Management in Web Roots:** Hardcoding sensitive tokens or flags directly inside world-readable/executable CGI scripts under `/var/www/` exposes secrets immediately upon local shell access or source disclosure.
   * **Deconstructing "AI" Wrappers:** Auditing backend scripts quickly distinguishes genuine ML/LLM endpoints from deterministic regex/keyword scripts wrapped in artificial `sleep` delays.

![Mission Debrief — Win Summary](./assets/09_mission_debrief_win.png)

![Mission Debrief — Improvement Tip](./assets/10_mission_debrief_improvement.png)

![Mission Debrief — Action Points](./assets/11_mission_debrief_action_points.png)
