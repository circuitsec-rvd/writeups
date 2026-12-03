[20261203-1735]
[-> Thursday]
[--> 1st Week of December, Day 5]

---

# Write-up: Gone Phishing (Advent of Cyber 2026 — Day 03)

### 1. Mission Briefing

> **Scenario:**
> "McSkidy wakes up on December 1st to find Wareville completely deserted — not from a firewall breach or exploited vulnerability, but because every resident received a personalized phishing email promising a fully paid December holiday off from their employer. Only McSkidy remained at the TBFC SOC to investigate the malicious traffic hammering the town's systems."
>
> **Objective:**
> "Analyze why phishing succeeds against human cognition, identify psychological persuasion levers (authority, tempting reward, urgency), formulate a repeatable triage mnemonic, and audit a live 11-message inbox inside McSkidy's SOC console."

---

### 2. Pre-Lab Intelligence & Methodology (Tasks 01 – 03)

#### A. Task 01: Home Alone in Wareville (Initial Lure Triage)
Opening the interactive *"You've won a prize!"* prompt triggered a simulated TryHackMe notification claiming an **iPhone 17 Pro Max ($1,999 retail value)** with a 47-minute countdown timer.

![Simulated TryHackMe prize draw phishing lure exploiting branding and urgency](./assets/task01_prize_lure.png)

- **Red Flags Identified:** Out-of-band delivery inside a task prompt instead of the official user dashboard, artificial urgency via countdown timer, and an unprompted request to confirm personal details to claim a prize.
- **Triage Reasoning (Initial Hypothesis vs. Final Classification):** Because the notification matched the exact event I was playing, my initial instinct was to classify it as **spear phishing**. Reviewing the lure mechanics, however, clarified that it is **contextual mass phishing**: the attacker uses a shared event theme to broadcast the exact same message to thousands of participants at once, without prior OSINT profiling of a specific individual.

#### B. Task 02: Why Phishing Works (Social Engineering & Persuasion Levers)
Phishing bypasses perimeter defenses (firewalls, IDS/IPS) by targeting human judgment rather than software vulnerabilities. Even heavily defended organizations fail when administrative workflows rely on unchecked human trust. In the 2013–2015 **Business Email Compromise (BEC)** scheme, an attacker registered a company matching hardware supplier Quanta Computer and sent forged **invoices** backed by counterfeit contracts, persuading Google and Facebook to wire over **$120 million** without touching a single firewall.

Modern campaigns work because they are engineered to catch people at their **worst moment** (distracted, tired, or rushed), weaponizing high-pressure marketing triggers:
1. **Authority:** Impersonating leadership or an employer (`Wareville` management) to exploit top-down compliance habits.
2. **Tempting Reward & Reciprocity:** Offering an unexpected gift (*"fully paid December off"*) that lowers natural skepticism.
3. **Urgency & Scarcity:** Enforcing short deadlines so the target fears missing out if they pause to verify through an independent channel.

With **Generative AI**, attackers now generate grammatically flawless, localized messages at scale. Broken spelling is no longer a reliable filter, leaving human awareness as the final line of defense alongside SOC monitoring and least-privilege controls.

- **Task 02 Verification Answers:**
  - Attack category targeting human behavior rather than software: `Social Engineering`
  - Persuasion lever created by time pressure: `Urgency`
  - Primary target of phishing campaigns: `People`

#### C. Task 03: Five Technical Red Flags & Verification Chain
To turn awareness into a repeatable triage process, every suspicious message is audited in strict order (**Verify Source -> Verify Destination -> Verify Request**):

1. **Real Sender vs. Display Name:** Attackers set trusted display labels (such as `TBFC HR`) while sending from an unrelated external address.
2. **Lookalike Domains (Typosquatting & Homoglyphs):** Registering domains visually close to the real organization, such as `warevilIe.thm` (capital `I` replacing lowercase `l`), `wareville-hr.thm`, or `warevile.thm`.
3. **Mismatched Link Destinations:** Hyperlinks can display a benign label or URL in the message body while routing clicks to an external server or URL shortener. Always **hover** on desktop or **long-press** on mobile to inspect the true destination URI before clicking.
4. **Artificial Urgency & Pressure:** Legitimate organizations rarely demand immediate credential entry under 5-minute ultimatums.
5. **Generic Greetings (Context-Dependent):** Mass salutations (`Dear Customer`), though increasingly masked by AI personalization.

- **Operational Takeaway (2016 US Presidential Campaign Incident):** In March 2016, a senior official on Hillary Clinton's presidential campaign forwarded a fake Google security alert to internal IT support for verification. Although the sender label, greeting, and grammar looked clean, the button pointed to a shortened `bit.ly` link. A support aide accidentally replied `"legitimate"` instead of `"illegitimate"`, leading to credential capture and a major leak that shaped global political events. A single slip in a manual validation chain can compromise an entire organization; which is why high-value accounts require phishing-resistant authentication (**FIDO2/Passkeys**) rather than relying solely on human review.
- **Task 03 Verification Answers:**
  - Desktop action used to preview a link's true destination without clicking: `Hover`
  - Deceptive domain substituting a capital `I` for a lowercase `l` (`warevilIe.thm`): `Lookalike domain`
  - Independent verification path used to confirm an unexpected urgent request: `Second channel`

---

### 3. Operational Triage Framework: The `S.D.R. = STOP` Mnemonic

To execute the verification sequence rapidly during live alert triage without consulting external notes, I created the **S.D.R. = STOP** mnemonic (if `S`, `D`, or `R` fails, the verdict equals `STOP`):

- **S (Source):** Expand the display label and audit the true sender domain for spoofing, homoglyphs (`I` vs. `l`), or signs of a compromised legitimate mailbox (BEC / insider threat).
- **D (Destination):** Hover (desktop) or long-press (mobile) every link and button to inspect the underlying target URI before interacting.
- **R (Request):** Evaluate the ask independently of tone or clean grammar; treat urgency, financial/gift-card favors, and unexpected rewards as triggers to verify via an independent **second channel**.
- **STOP:** If any single check (`S`, `D`, or `R`) fails, abort interaction and report to the SOC immediately.

---

### 4. Task 04: Wareville Inbox Triage (11-Message Live Simulation)

#### A. Calibration Walkthrough & Complete Inbox Audit (10/11 Correct)
Baseline rule for TBFC internal infrastructure: every legitimate internal email and link must resolve strictly to **`wareville.thm`**. During the initial calibration check (`TBFC Human Resources`, `hr@wareville.thm`, link `https://wareville.thm/hr/benefits`), all `S.D.R.` checks passed cleanly.

I then triaged all 11 messages in McSkidy's live queue:

| # | Display Name & Subject | Real Sender Address | Destination URL (Hover) | Key Signals / Persuasion Levers | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Google AI Talent Team**: *Social Media Manager Opportunity, Google AI* | `noreply-events@zoom-webinars.us` | `https://zoom-webinars.us/apply?ref=gai` | **False Negative (Calibration Case):** Sender domain is unrelated third-party (`zoom-webinars.us`), not `@google.com`; generic greeting (`"Hi there"`); artificial scarcity (`"spots... are limited"`). | **Phishing** *(Missed)* |
| **02** | **TBFC Cloud Drive**: *Your TBFC Cloud Drive Account Has Been Blocked* | `alerts@warevilIe.thm` | `https://warevilIe.thm-file-restore.net/confirm?id=88213` | **Homoglyph Attack:** Capital `I` replacing lowercase `l` (`warevilIe`), external `.net` domain, generic `"Dear Customer"`, 24-hour deletion threat. | **Phishing** *(Caught)* |
| **03** | **TBFC Rewards**: *You've Won! Claim Your TBFC Rewards Seasonal Bundle* | `rewards@giftclaim-portal.biz` | `https://giftclaim-portal.biz/claim?id=128934` | Unrelated `.biz` domain, unprompted `$250` prize, missing recipient name, 48-hour countdown pressure. | **Phishing** *(Caught)* |
| **04** | **TBFC IT Helpdesk**: *Scheduled Maintenance This Weekend, No Action Needed* | `helpdesk@wareville.thm` | `https://wareville.thm/status` | Authentic `wareville.thm` sender and destination, personalized (`"Hi McSkidy"`), informational only (`no action needed`). | **Legitimate** *(Caught)* |
| **05** | **TBFC Cloud Drive**: *Upgrade to 250GB Storage Today* | `sales@cloud-storage-upgrade.web.id` | *(External upgrade portal)* | Unrelated `.web.id` domain impersonating internal TBFC storage, generic `"Dear Customer"`, discount urgency. | **Phishing** *(Caught)* |
| **06** | **Alicia Moreno**: *Invite: 1:1 Catch-Up, Thursday 10am* | `alicia.moreno@wareville.thm` | `https://wareville.thm/calendar/invite/2214` | Verified internal `@wareville.thm` address, legitimate internal calendar URI, expected routine 1:1 context. | **Legitimate** *(Caught)* |
| **07** | **TBFC Perks Membership**: *Your TBFC Perks Membership Has Been Suspended* | `billing@tbfc-perks-reactivate.net` | *(External billing link)* | External `.net` domain, generic `"Dear Member"`, fear of account suspension paired with `$1.99/yr` payment harvest. | **Phishing** *(Caught)* |
| **08** | **Diane Okafor, CFO**: *Quick Favor, Need This Handled Today* | `diane.okafor.cfo@outlook-mail.thm` | *(No link; reply-based BEC)* | **Executive Impersonation / Gift Card Fraud:** Fake external domain (`outlook-mail.thm`), executive authority, gift card purchase request, secrecy instruction (`"keep this between us"`). | **Phishing** *(Caught)* |
| **09** | **TBFC Cloud Drive Billing**: *We Spotted Unusual Activity on Your TBFC Cloud Account* | `billing@cloud-tbfc-renew.info` | *(External renewal link)* | Lookalike `.info` domain, generic `"Hello"`, fear (`unusual activity` + permanent file loss) combined with `80% off` tonight-only urgency. | **Phishing** *(Caught)* |
| **10** | **Sam Whitfield**: *Quick one, can we move our 2pm?* | `sam.whitfield@wareville.thm` | *(No links or attachments)* | Authentic `@wareville.thm` colleague, contextual scheduling adjustment (`2pm` to `3pm`), zero links or credential/payment requests. | **Legitimate** *(Caught)* |
| **11** | **Wareville Townhall**: *You've Earned It: A Fully Paid December Off!* | `townhall@warevile.thm` | `https://tbfc-holiday-2026.thm/confirm` | **Typosquatting (`warevile.thm` missing one `l`):** Mismatched link (`tbfc-holiday-2026.thm`), improbable reward (`entire December off`), Friday deadline. This was the exact lure that emptied Wareville. | **Phishing** *(Caught)* |

![Email 01: Google AI Talent Team lure via zoom-webinars.us analyzed as a false-negative calibration case](./assets/email01_google_ai_false_negative.png)

![Email 02: Homoglyph domain spoofing warevilIe.thm with capital I replacing lowercase l](./assets/email02_homoglyph_domain.png)

![Email 08: Executive BEC impersonating CFO Diane Okafor requesting gift cards and secrecy](./assets/email08_cfo_giftcard_bec.png)

![Email 11: Typosquatted townhall@warevile.thm message responsible for emptying Wareville](./assets/email11_wareville_townhall_lure.png)

![Final completion screen confirming inbox triage defense](./assets/task04_you_held_the_line.png)

---

### 5. Post-Mortem on Email 01 & Analytical Reflections

#### A. Root-Cause Analysis of My False Negative (Email 01)
I intentionally document my single miss on **Email 01 (`Google AI Talent Team`)** because it exposes a common cognitive trap during triage: **rationalizing an obvious anomaly instead of enforcing hard domain rules**.
- *What happened:* My first instinct flagged the sender (`noreply-events@zoom-webinars.us`) as odd for a Google recruitment message. Rather than stopping on the failed **Source (`S`)** check, I rationalized the mismatch (*"maybe Google's recruiting team uses an external Zoom webinar platform to schedule interviews"*) and marked it as legitimate.
- *Corrective Lesson:* Major organizations do not conduct primary talent outreach from unverified third-party webinar domains (`zoom-webinars.us`) using generic `"Hi there"` greetings. Enforcing **strict zero-trust on the `S` (Source) check**, where any domain mismatch immediately triggers `STOP` without rationalizing excuses, allowed me to classify the remaining **10/10 emails** accurately.

#### B. Key Defensive Engineering Takeaways
1. **Compromised Legitimate Accounts & Insider Risk:** Never trust a message solely because the sender domain passes technical checks (`SPF/DKIM/DMARC`). An executive or colleague's mailbox can be hijacked via BEC or misused internally; whenever a request involves money, gift cards, or policy exceptions (as in Email 08), **out-of-band second-channel verification** is mandatory.
2. **Urgency & Secrecy as High-Confidence Indicators:** Attackers isolate targets using phrases like *"keep this between us"* (Email 08) or short expiration timers (Emails 02, 03, 09, 11) specifically to prevent peer or supervisor verification.
3. **Technical Controls Must Backstop Human Judgment:** Training users with frameworks like `S.D.R. = STOP` sharply reduces click rates, but defense-in-depth requires **FIDO2/WebAuthn Passkeys** (which cryptographically bind authentication to the legitimate domain, neutralizing lookalike sites like `warevilIe.thm` and `warevile.thm` even if a user clicks).
