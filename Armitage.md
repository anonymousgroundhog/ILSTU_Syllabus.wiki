# Armitage Student Guide

> **Scope / ethics:** Use Armitage only against systems you own or are explicitly authorized to test (your lab, a CTF, or a signed engagement). Unauthorized access is illegal.

## 1. What Armitage Is
- GUI frontend for the Metasploit Framework. Written in Java (by Raphael Mudge).
- Point-and-click interface — no CLI memorization needed for common tasks.
- Team collaboration feature — multiple operators share one session (useful for deconfliction in labs).

## 2. Setup / Prerequisites
- Requires Metasploit + PostgreSQL DB running.
- Start DB: `msfdb init` then `systemctl start postgresql`.
- Pre-installed on Kali Linux. Launch via `armitage` or the application menu.
- Connect dialog: host/port/user/pass — starts the RPC daemon (`msfrpcd`).
- Lab setup: isolated VM network (host-only), vulnerable targets (Metasploitable2/3).

## 3. Interface Layout (3 panels)
- **Targets panel** (top-right): hosts shown as icons. OS indicated by graphic. Red lightning = compromised.
- **Modules panel** (left): searchable tree — exploits, auxiliary, payloads, post.
- **Tabs / Console panel** (bottom): msfconsole tab, output, logs, shells.
- Menu bar: Armitage / View / Hosts / Attacks / Workspaces / Help.

## 4. Workspaces
- Separate scopes/engagements. Switch context to filter hosts by network range.
- Create: Workspaces → Manage.

## 5. Host Discovery + Scanning
- **Add hosts manually**: Hosts → Add Hosts (IP/range).
- **Nmap scan**: Hosts → Nmap Scan → scan types (Quick, Intense, etc.). Imports results and populates the Targets panel.
- **MSF scans**: Hosts → MSF Scans → auxiliary discovery modules.
- **Import**: existing Nmap XML / Nessus results.

## 6. Enumeration
- Right-click host → Services → view open ports/banners.
- Service info guides exploit choice.
- OS fingerprint shows as icon + attribute.

## 7. Attacks
- **Find Attacks**: Attacks → Find Attacks → matches exploits to known services. Adds an "Attack" menu per host.
- **Launch exploit**: right-click host → Attack → pick module → config dialog (options, payload, LHOST/LPORT, RHOST autofilled).
- **Check** box: tests exploitability without firing (when the module supports it).
- **Hail Mary**: Attacks → Hail Mary auto-fires all matching exploits. Loud, lab-only, high detection. Teach as a last-resort/demo, not a real-engagement default.

## 8. Payloads + Sessions
- Meterpreter is the default — in-memory, feature-rich.
- Success turns the host icon to red lightning + assigns a session ID.
- Concept: **reverse vs bind** shell.
- Manage: right-click compromised host → Meterpreter menu.

## 9. Post-Exploitation (Meterpreter menu)
- **Interact**: command shell, Meterpreter console, desktop (VNC).
- **Access**: escalate privilege (getsystem), dump hashes, steal token, persist.
- **Explore**: file browser, process list, screenshot, keylog, webcam.
- **Pivot**: route through a compromised host to reach an internal subnet. New scans then run via the pivot.

## 10. Credentials + Loot
- View → Credentials: harvested hashes/passwords.
- View → Loot: downloaded files/data.
- Pass-the-hash reuse across hosts.

## 11. Collaboration (team server)
- `teamserver <IP> <pass>` starts a shared Metasploit instance.
- Shared targets, sessions, downloads, event-log chat.
- Deconfliction: see who owns which session.

## 12. Reporting / Housekeeping
- Export DB data, activity log.
- Dynamic Workspaces for scope grouping.
- Clear sessions, remove hosts.

## 13. Concepts to Reinforce
- Exploit vs payload vs auxiliary vs post module.
- Listener/handler lifecycle.
- Detection footprint — Hail Mary and loud scans are noisy.
- Legal/ethics: scope, authorization, data handling.

## 14. Lab Exercises (suggested)
1. Scan Metasploitable2 and map services.
2. Find Attacks, then exploit one known-vulnerable service.
3. Get Meterpreter, then screenshot + hashdump.
4. Pivot to a second isolated host.
5. Team server with 2 students sharing one session.
