[20261201-1147]
[-> Tuesday]
[--> 1st Week of December, Day 3]

---
# Write-up: Snow Trail (Advent of Cyber 2026 — Day 0)

### 1. Mission Briefing

> **Case briefing:**
> "Wareville's gone quiet, too quiet. The streets are empty, the shops are deserted, and there isn't a single soul in sight, something drew everyone away while they slept, and by the time the sun came up, a breach had hit the TBFC offices.
> Now you're the only one left to deal with it. Your digital assistant has pulled the evidence together and is sending it your way, one piece at a time. Five clues, hidden inside, waiting to be found."
>
> **Objective:**
> "Read each task carefully, choose the right device to process the evidence, and add all five clues to the case file."

---

### 2. Initial Context and Attack Vector Triage

Upon starting the investigation in Wareville, the town was deserted and the TBFC offices had suffered a security breach. The digital assistant sent five pieces of evidence to the corporate email (`McSkid@tbfc.com`), requiring each file to be processed on a device with appropriate computing capacity to extract five clues about the attacker.

Before interacting with any attachment or command, I verified the authenticity of the senders in the inbox. I identified a malicious email coming from an external domain impersonating an internal campaign (`TBFC Holiday`), promising an all-expenses-paid trip to Mount Hackebent and a December bonus. While analyzing the message body, I mapped classic social engineering triggers employed by the attacker: artificial urgency (a 23:59 deadline under threat of losing the spot to a waitlist), victim isolation via a request for secrecy, and redirection to an external credential-harvesting page. Once this phishing email was confirmed as the probable initial access vector, I isolated the message and proceeded to execute only instructions originating from the official TBFC domain.

---

### 3. Evidence Extraction and Decision-Making Process

**Clue 1: Identifying the Exact Time of the Breach (Workstation)**
The first task required repairing and analyzing a 4K security camera recording to pinpoint the exact moment of the breach. Because the file was large and demanded high GPU and CPU processing power, I immediately ruled out the laptop and standard terminals to avoid performance bottlenecks or read failures. I routed the evidence to the **Workstation**, executed the video repair, and extracted the exact breach timestamp at **5 minutes and 43 seconds**, appending the record to the case file.

**Clue 2: Tracing the Source IP Address (Server)**
In the second stage, the official assistant sent a filtering command (`grep`) parameterized with the timestamp obtained from the video to inspect `/var/log/network.log`. I evaluated the available assets in the environment and discarded end-user terminals and network peripherals, since centralized traffic logs reside on server infrastructure. I accessed the **Server**, executed the query in the terminal, and identified the IP address used by the attacker: **197.45.82.16**.

**Clue 3: Recovering the Suspect Profile (Laptop)**
In the third task (`Task 3: Recover browser profile`), the instructions stated that a computer damaged during the attack inside the meeting room could not be moved and required a portable, battery-powered computer to connect to the damaged machine and recover the intruder's profile. I picked up the **Laptop**, connected it to the damaged workstation in the meeting room, and ran the *Recovery* module. The procedure restored `evidence_alias.txt` (Case ID `BR-2047`, dated `01-12-2026`, recovered by Forensics Unit 7), revealing the suspect's alias: **GBies**.

![Recovering evidence_alias.txt on the Laptop](./assets/evidence_alias.png)

**Clue 4: Geolocating the Attacker (Desktop)**
In the fourth task (`Task 4: Restore evidence image`), I received a corrupted/scrambled image (`IMG_7783.jpg`, resolution `4032 x 3024`, `3.15 MB`) with instructions to rebuild it on a device capable of handling heavy processing without overheating. My initial hypothesis was to send the file back to the Workstation, assuming the task required the most powerful machine in the office. Upon verifying that the terminal was incompatible with that execution, I adjusted the approach and redirected the file to the **Desktop**. Processing via *Image Rebuilder* completed cleanly on that station and reconstructed the map, revealing that the attacker's origin was located in **Wareville** itself, confirming that the operation originated from within the target's own town.

![Reconstructing the Wareville map on the Desktop](./assets/wareville_map.png)

**Clue 5: Persistence via QR Code and IoT Network Containment (Mobile Phone)**
The final piece of evidence consisted of a QR Code sticker placed next to the evidence file in the physical environment. I used the **mobile phone** camera to scan the code and identified a redirect to `qr.link/resolve`, displaying an unauthorized access alert and the `GB` signature across compromised machines. Subsequently, a final contact from the assistant indicated that the attacker still maintained control over devices connected to the local network. I performed a physical and logical triage of the office equipment to separate networked assets from isolated appliances and executed containment by disconnecting the **smart speaker**, the **thermostat**, and the **printer**, leaving only the coffee machine powered on since it lacked a network interface.

---

### 4. Key Findings and Lessons Learned

**Containment of Persistence on IoT Devices**
During the final triage stage, I identified that the attacker did not restrict access to TBFC's core servers and workstations, but also compromised smart devices connected to the same internal network. While assessing the environment's attack surface, I mapped which assets held network connectivity and immediately disconnected the smart speaker, thermostat, and printer to prevent them from acting as persistence footholds or pivot points for lateral movement after server remediation. Because IoT devices frequently run outdated firmware, weak default credentials, and limited logging, physical network isolation proved essential to sever external access. The coffee machine remained operational after confirming it was an offline embedded appliance with no network interface, posing no risk to the environment.

**Preserving Integrity in Forensic Recovery**
While analyzing the compromised system in the meeting room, I connected a dedicated portable computer to the affected unit to extract the deleted `evidence_alias.txt` file. This procedure reinforced a core incident response principle: never run recovery tools directly on the active disk of a suspect machine, preventing the overwriting of unallocated sectors and preserving the chain of custody. By coupling an external extraction station to read residual data, I ensured evidence integrity without altering the original state of the compromised drive.

---

### 5. Conclusion

With all five clues added to the case file, the origin of the intrusion mapped, and every compromised IoT device isolated from the TBFC network, the incident was successfully contained and the investigation concluded.
