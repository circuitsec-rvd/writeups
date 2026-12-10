[20261210-1913] [-> Thursday] [--> 2nd Week of December, Day 7]

# Write-up: Home (Page) Alone (Advent of Cyber 2026 — Day 7)

## 1. Mission Briefing & Learning Objectives

Following the email triage in Day 06, the town of Wareville was lured away on holiday by a mass phishing campaign, leaving McSkidy alone to defend the infrastructure. The investigation now pivots to the malicious link embedded inside Sarah's email (`https://tbfc-holiday-2026.thm/confirm`) to understand the underlying mechanics of web requests, client-side rendering, and credential harvesting.

The technical objectives for this lab are:
* Deconstruct the core building blocks of a web page (`HTML`, `CSS`, and `JavaScript`) and observe how browsers parse and render them.
* Trace the full lifecycle of a web request, from `DNS` resolution and `TLD` hierarchy down to `HTTP`/`HTTPS` headers, methods, and status codes.
* Analyze the phishing portal from three distinct angles (victim, developer, and network analyst) to identify how attackers abuse web forms for credential theft and internal reconnaissance.

---

## 2. Investigation & Reasoning

### Three Perspectives on the Phishing Portal

The lab introduces an interactive simulator examining `https://tbfc-holiday-2026.thm/confirm` across three views: **The Site**, **The Code**, and **The Request**. Before inspecting the underlying protocol, it is worth noting that the attackers already disabled live access to the external infrastructure, leaving McSkidy with a preserved local copy from the TBFC office to dissect.

![Three Perspectives Overview](./assets/01_lab_overview_three_perspectives.png)

#### 1. The Victim View (`The Site`)
Rendering the page in a browser presents a convincing festive HR portal titled **TBFC Holiday Gift Portal**, pre-populated with `Full Name: Sarah`. While the red highlight around the password prompt (`For account verification, please enter your current system password`) is the most obvious red flag, inspecting the remaining fields reveals a deeper objective.

![Phishing Site Victim View](./assets/02_phishing_site_victim_view.png)

Even if an employee refused to enter their password or submitted a fake string, the form still harvests high-value intelligence:
* `Department / Team`
* `Which systems and applications do you use daily?`
* `What security tools does your team use?`

This turns a basic credential-harvesting lure into an active reconnaissance form, allowing the threat actors (identified in the briefing as the **Get Bandits** duo, **Green Echo** and **Red Techno**) to map TBFC's internal software stack and endpoint defenses before launching follow-on attacks. Additionally, testing the form in a browser configured with a password manager like **KeePassXC** provides an immediate operational safeguard: because the domain `tbfc-holiday-2026.thm` does not match any legitimate corporate TBFC credential entry, auto-fill refuses to trigger, alerting the user before any data is typed.

#### 2. The Developer View (`The Code`)
Switching to the source code exposes the HTML structure driving the lure. The page relies on inline CSS within a `<style>` block to mimic a clean, trustworthy HR interface, and wraps all input fields inside a single form element:

```html
<form method="POST" action="/submit">
  <label>Full Name</label>
  <input type="text" value="Sarah" />
  ...
  <label>For account verification, please enter your current system password</label>
  <input type="password" />
  ...
  <button type="submit">Claim My Gift -></button>
</form>
```

Using `method="POST"` ensures that clicking **Claim My Gift** packages every filled input field into the HTTP request body and transmits it directly to the `/submit` endpoint on the attacker's server. Noticeably, the page requires zero `JavaScript` to function. While complex web applications rely on JavaScript for dynamic API calls, DOM manipulation, and telemetry, a static credential harvester intentionally avoids client-side scripts to stay lightweight, evade heuristic script scanners, and ensure compatibility across any browser.

![Annotated HTML Source Code](./assets/03_phishing_html_source_annotated.png)

#### 3. The Network Analyst View (`The Request`)
Inspecting the network layer shows the exact sequence required before a single pixel renders on screen:

1. **DNS Resolution:** Because machines route packets via IP addresses rather than human-readable domain names, the browser queries a `DNS resolver` for `tbfc-holiday-2026.thm`. When the domain is not present in local browser or OS cache, the resolver traverses the DNS hierarchy (root servers, `.thm` Top-Level Domain servers, and authoritative name servers) and returns `10.10.87.42`.
2. **HTTP Request:** The browser establishes a connection to `10.10.87.42` and issues an HTTP `GET` request for `/confirm`, passing metadata headers including `Host: tbfc-holiday-2026.thm` and `User-Agent: Mozilla/5.0`.
3. **HTTP Response:** The server replies with status code `200 OK`, sets `Content-Type: text/html` alongside a `Set-Cookie: session=abc123; HttpOnly` header, and delivers the `1842`-byte HTML payload.

![DNS Lookup and HTTP Transaction](./assets/04_dns_lookup_http_transaction.png)

| Artifact / Field | Observed Value | Operational Significance |
| :--- | :--- | :--- |
| **Malicious Domain** | `tbfc-holiday-2026.thm` | Lookalike domain outside the official corporate namespace. |
| **Resolved IP** | `10.10.87.42` | Target hosting server returned by the DNS resolver. |
| **Initial Request** | `GET /confirm HTTP/1.1` | Fetches the phishing landing page. |
| **Form Submission** | `POST /submit` | Exfiltrates credentials and internal stack answers. |
| **User-Agent Header** | `Mozilla/5.0` | Leaks client browser and OS fingerprint to the attacker, enabling targeted follow-up payloads or filtering. |
| **Response Status** | `200 OK` | Confirms successful delivery of the HTML payload. |

### Hands-On Verification: Structural HTML vs. Styled CSS

To verify how browsers separate document structure from presentation, I built the lab's local Wareville welcome page (`webpage.html`) in **Kate**.

First, rendering the raw HTML tags (`<h2>`, `<p>`, `<img>`) without any CSS rules produces a default left-aligned layout with Times New Roman typography and a stark white background:

![Unformatted HTML Baseline](./assets/05_local_html_unformatted_baseline.png)

Next, wrapping the `<style>` block inside the `<head>` section applies layout constraints (`max-width: 600px; margin: 40px auto;`), color palettes (`#f0f4f8` background, `red` heading), and typography rules without altering a single character of the underlying `<body>` content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>AoC Website</title>
<style>
  body {    /* #f0f4f8 is light-blue in hex */
    background-color: #f0f4f8;
    text-align: center;
    font-family: "Comic Sans MS", cursive;
    max-width: 600px;
    margin: 40px auto;
  }
  h2 {
    color: red;
  }
</style>
</head>
<body>
  <img src="[https://tryhackme.com/img/favicon.png](https://tryhackme.com/img/favicon.png)" width="100px">
  <h2>Welcome to Wareville!</h2>
  <p>
  This town is home to the places that keep the Christmas running:
  the town hall, harbour, power grid, TBFC office, and more.
  Don't forget to visit The Rusty Packet, our local pub!
  </p>
</body>
</html>
```

![Styled HTML with CSS](./assets/06_local_html_css_styled.png)

This architectural separation explains why phishing sites look legitimate at a glance: attackers clone an organization's CSS stylesheet to replicate exact brand colors and fonts while pointing the underlying HTML `<form action="...">` to an external server.

---

## 3. Analytical Reflections & Engineering Takeaways

### Why User Awareness Alone Fails (SOC & Perimeter Controls)

Relying on employees to spot an anomalous `type="password"` field on a visually polished portal creates a brittle single point of failure. In a mature enterprise environment like TBFC, multiple automated layers should block this connection before the browser ever renders the page:

1. **Protective DNS / DNS Sinkholing (RPZ):** Every web request begins with a DNS lookup. Enterprise DNS resolvers configured with Response Policy Zones (RPZ) and threat intelligence feeds can automatically block resolution for Newly Registered Domains (NRDs) and lookalike domains (`tbfc-holiday-2026.thm`) outside the company's authoritative zone, returning `NXDOMAIN` or routing the request to an internal sinkhole.
2. **Secure Web Gateway (SWG) & Egress Filtering:** If a workstation bypasses internal DNS, an egress web proxy inspecting the HTTP `Host` header (or TLS `SNI` extension during the handshake) can enforce domain categorization policies, blocking uncategorized external sites from receiving corporate traffic.
3. **Egress Data Loss Prevention (DLP) & Anomaly Monitoring:** Monitoring outbound HTTP `POST` requests to external domains—especially submissions containing internal tool names or credential patterns—allows the SOC to detect and sever active data exfiltration even if a user falls for the lure.
4. **Phishing-Resistant Authentication (FIDO2 / WebAuthn):** Replacing static passwords with origin-bound passkeys eliminates credential replay from fake portals at the protocol level, as the authenticator cryptographically binds the challenge to the genuine corporate origin.

### HTTPS Confidentiality vs. Endpoint Trust

A subtle detail visible in the simulator's URL bar is the padlock icon next to `[https://tbfc-holiday-2026.thm/confirm](https://tbfc-holiday-2026.thm/confirm)`. `HTTPS` encrypts the transport channel between the client and the server using TLS, preventing passive eavesdroppers on the network from reading the `POST` body. However, encryption only guarantees that the tunnel is private—it does not validate the trustworthiness of the destination server. Attackers routinely provision valid TLS certificates for phishing domains specifically to display the browser padlock and lower victim suspicion.
