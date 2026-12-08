# Hardened EC2 Web Server

Hardened Ubuntu EC2 web server: SSH lockdown, firewall, fail2ban, Nginx headers, Nmap verification.

Authorized lab use only. Everything in this repo was done on my own AWS server, within AWS's penetration testing policy. Do not scan or test systems you do not own or have written permission to test.

A small Ubuntu web server on AWS EC2, hardened in layers and then scanned from outside with Nmap to check the result. Every step, finding and limitation is documented, including what is still missing.

Author: Tsewang, first-year BSc Cybersecurity student at IIMS College, Kathmandu. This is Week 2 of an 8-week portfolio to prepare for a first cybersecurity internship.

## 1. Overview

- What it is: one EC2 instance serving a static website with Nginx, hardened at the network, firewall and service level.
- Why: to practice defense in layers and to learn how a server looks from the outside.
- Method: harden first, then scan my own server with Nmap, then write down honestly what the scan did and did not show.
- Status: HTTPS is not set up yet. I found that gap myself on Day 2. It is the next project.

## 2. Architecture

![Detailed architecture diagram](docs/images/architecture-detailed.png)

- Layer 1: AWS security group. SSH from my IP only, HTTP open to everyone.
- Layer 2: UFW firewall on the server. Default deny for incoming traffic.
- Layer 3: settings of each service (sshd, fail2ban, Nginx).
- Monitoring: CloudTrail event history and an AWS Budgets cost alert.
- Editable diagram sources: `docs/architecture.drawio` and `docs/architecture-detailed.drawio`.

## 3. Setup

- Server: Ubuntu 26.04 on an EC2 t3.micro.
- Web server: Nginx serving a static site on port 80 only.
- Access: SSH from a Kali machine with a key file. The key is never stored in this repo.
- No domain. My public IP changes, so the security group is the only IP-based gate for SSH.

## 4. What I hardened

SSH (`config/sshd-hardening.conf`)
- No root login.
- Key-only login.
- Maximum 3 authentication tries.

AWS security group
- SSH on port 22 allowed from my IP only.
- HTTP on port 80 allowed from anywhere.
- The HTTPS port 443 rule was removed on Day 3, because nothing listens on it.

UFW
- Default: deny incoming, allow outgoing.
- Allowed in: 22/tcp and 80/tcp, for IPv4 and IPv6.
- Logging level: low.

fail2ban (`config/fail2ban-jail.local`)
- sshd jail using the systemd backend.
- 3 failed logins within 10 minutes lead to a 1 hour ban.

Nginx (`config/nginx-dharkey.conf`)
- `server_tokens off` to hide the version.
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- An enforcing `Content-Security-Policy`.
- HSTS skipped, because there is no HTTPS yet.

## 5. How I tested it

fail2ban
- Made 3 failed SSH logins on purpose.
- The log showed a ban within a second and an unban exactly 1 hour later (UTC).

Nginx headers
- Captured the response headers before and after the change with `curl -sI`. See `docs/day2-notes.md`.

Nmap scans of my own instance
- Scan 1: a SYN scan of the 1000 most common ports at default speed.
- Scan 2: service detection on ports 22, 80 and 443.
- No scripts and no aggressive options.
- Commands (replace the placeholder with your own server):

```
sudo nmap -sS -oN scan1-raw.txt <your-server>
sudo nmap -sS -sV -p 22,80,443 -oN scan2-raw.txt <your-server>
```

- Only scan servers you own. AWS allows port scanning your own EC2 instance without prior approval, but it forbids anything that performs or simulates a denial-of-service attack. My notes on the policy are in `docs/day3-notes.md`. Read the current policy before you scan.
- Raw output contains the real IP and hostname, so it stays outside the repo. The files in `docs/scans/` are sanitized.

Checks you can run on the server

```
sudo ufw status verbose
sudo fail2ban-client status sshd
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|maxauthtries'
```

## 6. Results

- Port 22 open (SSH) and port 80 open (HTTP).
- Port 443 filtered, and the other 998 scanned ports filtered with no response.
- Nginx showed no version number, so the Day 2 setting works.
- SSH showed its exact OpenSSH version and Ubuntu package build.
- fail2ban showed 0 total bans after both scans.
- Sanitized output: `docs/scans/scan1-tcp-common-ports.txt` and `docs/scans/scan2-service-detection.txt`.

## 7. Findings and limitations

Findings
- SSH announces its exact version. Low severity. The real fix is keeping packages patched.
- fail2ban did nothing against the port scan. It reacts to failed logins, not to scans.
- A fail2ban ban also dropped my open SSH sessions. A second open session is not a safety net against a ban.

Limitations
- The scan is not a true "before" state, because Days 1 and 2 had already changed the server.
- I scanned from the one IP my security group allows for SSH. I did not test from another IP.
- I did not check the UFW log, so I cannot say which layer (security group or UFW) dropped the filtered probes.
- The Content-Security-Policy allows inline styles, because the page uses them. That weakens it.
- No HTTPS and no HSTS yet.
- A CloudWatch billing alarm was not possible on my account plan, so I used an AWS Budgets email alert instead. It only notifies me and does not cap spending.

## 8. Repository contents

- `config/`: sshd, fail2ban and Nginx configuration files.
- `docs/day1-notes.md` to `docs/day4-notes.md`: daily notes, in the order I did the work.
- `docs/scans/`: sanitized Nmap output.
- `docs/images/`: architecture diagrams as PNG.
- `docs/*.drawio`: editable diagram sources, for diagrams.net.
- Security of this repo: no keys, no tokens, no account IDs. IP addresses are replaced with `x.x.x.x`.

## 9. What I learned and what is next

Learned
- How a SYN scan works, and what open, closed and filtered mean.
- A silent drop from a firewall shows up as filtered, not closed.
- A defense that works well against one attack can do nothing against another.
- Reading a cloud provider's testing policy comes before running a scanner.

Next
- Set up HTTPS as a separate project, then add HSTS carefully.
- Learn how TLS works, then re-scan and compare with these results.
- Check the UFW logs to see which layer drops which probe.
- Build on this in later weeks: a scanner project, a web app assessment and a Wazuh project.
