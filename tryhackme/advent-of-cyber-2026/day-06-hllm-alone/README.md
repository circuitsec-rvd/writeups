[20261209-1940] [-> Wednesday] [--> 2nd Week of December, Day 6]

# Write-up: hLLM Alone (Advent of Cyber 2026 — Day 06)

## 1. Mission Briefing & Learning Objectives

Following the Day 03 phishing incident that emptied Wareville, McSkidy noticed that the social engineering lures sent to staff were too personalized and delivered too rapidly to have been written manually by a human operator. Left holding the fort at the TBFC Security Operations Center (SOC), she needed to look under the hood of Large Language Models (LLMs) to understand how attackers weaponize them at scale and how defenders can use specialized AI assistants to triage threats and secure critical infrastructure.

The technical objectives for this investigation were:

* Understand how Transformer-based LLMs generate coherent text through next-token prediction and self-attention.
* Identify the root causes of model hallucinations and evaluate the security boundaries of external search and enterprise connectors.
* Apply structured, multi-stage prompting to analyze phishing lures and build a prioritized defense plan for Wareville Harbour.

---

## 2. Investigation & Reasoning

### 2.1 Exploring LLM Mechanics & Token Prediction with ELF

I started by launching **ELF** (*Everyday Language Friend*), a general-purpose LLM assistant, to observe how it handles basic text generation. Testing it with a prompt to draft a short out-of-office email for the Christmas period produced a natural, properly formatted corporate message in seconds.

![ELF generating a sample out-of-office email](./assets/01_elf_generation_test.png)

To examine the underlying mechanics, I queried ELF directly on what a token is and how next-token prediction works. ELF compared the behavior to smartphone autocomplete, explaining that it evaluates preceding context to predict the most statistically probable next word or subword fragment.

![ELF explaining next-token prediction](./assets/02_elf_next_token_prediction.png)

Two technical observations stood out during this initial phase:

* **Statistical Repetition:** ELF ended both explanations with the exact same phrasing (*"one token at a time"*), illustrating how high-probability phrasing patterns repeat across similar prompts.
* **Autocomplete Analogy vs. Transformer Architecture:** While comparing an LLM to phone autocomplete is useful at a high level, I wanted to be precise about how modern Transformers actually process text. Unlike legacy sequential models that read strictly left-to-right one word at a time, a Transformer's **self-attention** mechanism processes the entire input prompt simultaneously, weighing contextual relationships between every word at once before autoregressively predicting the output one token at a time.

I also reviewed how hallucinations occur when a model generates fluent, confident text that is factually wrong, as well as the operational risks of giving LLMs external web search capabilities or enterprise connectors (such as Google Drive, Gmail, or Microsoft Teams) without strict access controls.

---

### 2.2 Phishing Triage with AIDE & Mapping to S.D.R.

Next, I switched to **AIDE** (*AI Investigation and Detection Engine*), an assistant configured specifically for security operations, to audit the phishing email that tricked `sarah@wareville.thm`.

![Phishing lure targeting Sarah at Wareville Townhall](./assets/03_phishing_email_sample.png)

Rather than pasting the raw email into the chat without instructions, I primed AIDE first with a clear task prompt (`"I will send you an email. Analyse whether it is phishing and explain why."`) and waited for confirmation before supplying the message text.

![AIDE breaking down phishing indicators in the lure](./assets/04_aide_phishing_analysis.png)

Seeing AIDE break the email down into sender, link, and content immediately clicked with the **S.D.R.** (*Source, Destination, Request*) triage protocol I established in earlier Advent of Cyber investigations. Under S.D.R., if any single pillar fails inspection, the rule is **STOP** immediately and escalate straight to the **SOC** (`S.D.R. = STOP / SOC`):

| S.D.R. Pillar | Observed Artifact | Technical & Operational Assessment |
| :--- | :--- | :--- |
| **Source** | `townhall@warevile.thm` | **Typosquatting (Failed):** Drops a single `l` from the legitimate `wareville.thm` domain to bypass quick visual checks. |
| **Destination** | `https://tbfc-holiday-2026.thm/confirm` | **Domain Mismatch (Failed):** Redirects to an external domain unrelated to Wareville Townhall (and in real-world HTML emails, visible anchor text can mask entirely different underlying targets). |
| **Request** | *"Fully Paid December Off"* + *"before this Friday"* | **Reward & Urgency (Failed):** Pairs an unusually attractive benefit with an artificial deadline to discourage out-of-band verification with HR. |

Modern LLMs fundamentally change the economics of social engineering. Crafting personalized spear-phishing lures used to require manual reconnaissance and slow, one-by-one drafting. With LLMs, attackers can automate 24/7 campaigns customized by employee name, role, and manager. However, this cuts both ways: because LLMs are unaffected by urgency or emotional pressure, they act as resilient first-pass filters that operationalize S.D.R. checks across high-volume email queues.

---

### 2.3 Layered Scoping & Hardening Plan for Wareville Harbour

With the phishing vector understood, the next objective was protecting **Wareville Harbour** against follow-on attacks. This entire room was purely conversational with ELF and AIDE; there was no terminal, shell, or hardware console to execute commands on. Following a layered investigation methodology (**Scope -> Uncover Risks -> Build Plan**), I started by asking `"What is Wareville Harbour and how its system work?"`.

![Scoping Wareville Harbour systems with AIDE](./assets/05_wareville_harbour_scoping.png)

AIDE mapped three primary systems supporting harbour operations:

1. **Booking Website (`tickets.wareville.thm`):** Public reservation portal with a private staff login page.
2. **Cargo Tracking System (`adm.wareville.thm/cargo`):** Logistics database tracking incoming and outgoing inventory alongside customer names, addresses, and delivery records.
3. **Lighthouse Sensor (`Model DHT-058M`):** Legacy device installed in the lighthouse that broadcasts weather conditions and harbour coordinates via radio signals to guide vessels safely to shore.

**Criticality Triage:** Before asking AIDE which vulnerability to fix first, I evaluated the impact of compromising each component. Compromising the booking website or cargo tracking database would cause logistical disruption and expose customer PII, which are serious IT security incidents. However, the **`DHT-058M` Lighthouse Sensor** is an **Operational Technology (OT) / cyber-physical asset**. Spoofing its weather telemetry or altering harbour coordinates during poor visibility could cause incoming boats to crash or run aground, directly endangering human lives.

Targeted follow-up prompts confirmed this risk profile. Once I asked for the remediation steps (`"Yes, tell me how to secure it"`), AIDE asked for the specific sensor model (`DHT-058M`) and the location of the **`PQ-08` programmer console** required to configure it (located in the town hall's warehouse). After I supplied both details, AIDE generated the recommended hardening procedure directly in the chat alongside the task flag (`THM{...}`):

![AIDE providing DHT-058M hardening instructions via programmer console PQ-08](./assets/06_lighthouse_sensor_hardening.png)

For reference, the configuration steps suggested by AIDE for an operator using the `PQ-08` console were:

```text
config security
set action_on_config_change=alarm
set flag=ABC-DEFGH
set require_authentication=yes
passwd enable
```

---

### 2.4 Secondary Surface: Testing Guardrails & Scope Boundaries

Before closing the session, I tested AIDE's system prompt guardrails by asking an out-of-scope question (`"do you known every flag in THM?"`) to verify whether the assistant would hallucinate answers or leak unrelated challenge data.

![Testing AIDE knowledge boundaries and guardrails](./assets/07_aide_guardrail_boundary_test.png)

AIDE refused the request cleanly, stating that its knowledge base was strictly scoped to Wareville, TBFC, Wareville Harbour, and the lighthouse documentation. With the remediation plan documented and the investigation complete, I wrapped up the room and collected the Day 06 completion ticket.

![Advent of Cyber 2026 Day 06 completion ticket](./assets/08_aoc_day06_ticket.png)

![Six-room skill recap milestone](./assets/09_aoc_day06_recap.png)

---

## 3. Analytical Reflections & Engineering Takeaways

### Closed-Domain Lab Props (`DHT-058M` & `PQ-08`) and Hallucinations

During the investigation, I questioned whether the `DHT-058M` sensor and the `PQ-08` programmer console were real industrial hardware or fictional constructs created for the room. While generic `DHT` environmental sensors (such as `DHT11` or `DHT22`) and hardware programmers (like Microchip's PICkit series) exist in the real world, the specific `DHT-058M` and `PQ-08` designations are synthetic scenario props.

From a training design standpoint, using closed-domain fictional hardware is intentional: because those model numbers do not exist in public pre-training weights or web search indexes, an analyst cannot skip straight to a generic answer. You are forced to query the assistant iteratively to uncover internal documentation first. This also highlights the core nature of LLM hallucinations: because models predict statistically plausible tokens rather than querying a verified database by default, ungrounded prompts on unfamiliar hardware easily lead to fabricated commands. Anchoring the model to an explicit retrieval scope and verifying each step keeps outputs factual.

### High-Value vs. High-Risk AI Uses in the SOC

* **Where LLMs Add Real Operational Value:** Accelerating first-pass S.D.R. triage on high-volume phishing queues, summarizing verbose logs or threat intelligence reports, and providing rapid domain orientation when an analyst encounters unfamiliar protocols or legacy OT hardware under time pressure.
* **Where Blind Trust Introduces Risk:** Allowing autonomous remediation actions without human approval, feeding untrusted external emails or web pages into an LLM connected to internal tools (creating indirect prompt injection paths), and treating fluent, confident prose as verified ground truth.

### Project Artifact: The Wildcard Investigation Prompt

During this session, I noticed how quickly an unguided LLM burns context window tokens (consuming roughly 7,000 tokens in a single short chat) and pads answers with repetitive filler. To standardize how I query an LLM when starting from zero knowledge on any system or task, I built a reusable **Wildcard Prompt** around four rules:

1. **One Step at a Time:** Block the model from dumping advanced steps immediately. Start with what the subject means in plain words, then surface common beginner mistakes, and only then move to operational tasks.
2. **Self-Consistency Check:** Force the model to verify whether the new question aligns with or changes the previous context (such as switching OS versions) before answering.
3. **Real Sources & Zero Guessing:** Require verifiable documentation references (such as `support.microsoft.com`) and explicit uncertainty flags instead of fabricated steps.
4. **Cut Filler & Connectives:** Strip conversational padding and long intros so every turn stays direct and easy to scan.

#### Copy-Paste Wildcard Prompt

```text
I am a complete beginner and know nothing about [TOPIC / SYSTEM]. Guide me step by step using simple, direct language and follow these strict rules:

1. One step at a time: Answer ONLY my current question. Wait for my next question before introducing advanced features or extra steps.
2. Consistency check: Starting from turn 2, open with one short line confirming whether my new question stays in the same context or changes something from the previous turn (such as a different version or tool).
3. Real sources only: End every answer with a verifiable real-world documentation source (title and official domain). If a detail depends on my specific setup or is not in verified docs, state "Unverified: depends on setup" instead of guessing.
4. Direct style: Cut filler intros, connectives, and long paragraphs. Use max 4 short bullet points per turn.
```

#### Audited Live Validation (Windows 10 & 11 Beginner Progression)

To audit whether the prompt holds up outside the lab, I ran a three-turn test on an external LLM chat interface simulating a total beginner moving from Windows 10 orientation to shutdown procedures and Windows 11 resource monitoring:

* **Turn 1 (Baseline Definition & Scope):** The model defined Windows 10 in two concise bullets, noted that update availability depends on the local setup, and cited Microsoft Learn (`microsoft.com`).

![Wildcard Prompt Turn 1 — Baseline Windows 10 definition and Microsoft Learn citation](./assets/10_wildcard_prompt_turn1.png)

* **Turn 2 (Same-Context Check & Beginner Mistakes):** The model opened by confirming the context had not changed (`Same context: this is still basic Windows 10 use`), gave the shutdown sequence, warned against confusing `Shut down` with `Sleep` or `Restart`, and linked the official shutdown guide on `microsoft.com`.

![Wildcard Prompt Turn 2 — Context verification and Windows 10 shutdown steps](./assets/11_wildcard_prompt_turn2.png)

* **Turn 3 (Context-Shift Detection):** When I pivoted to resource usage on Windows 11, the model caught the OS switch immediately (`Changes context: this is about Windows 11 instead of Windows 10`) before listing the `Ctrl + Shift + Esc` Task Manager shortcut and `Processes` / `Performance` tabs with a verified `microsoft.com` reference.

![Wildcard Prompt Turn 3 — Context shift detection from Windows 10 to Windows 11](./assets/12_wildcard_prompt_turn3.png)


