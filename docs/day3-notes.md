## Scans (from Kali, against my own EC2 instance)
- Scan 1: nmap -sS (SYN scan, default 1000 common ports, default speed)
  - 22 and 80 open, 998 ports filtered (no response).
  - Took about 15 seconds. My SSH session stayed up.
- Scan 2: nmap -sS -sV -p 22,80,443
  - 22/tcp open: ssh, shows the exact OpenSSH version and Ubuntu package build.
  - 80/tcp open: http, nginx with no version number.
  - 443/tcp filtered.
- No scripts, no -A, default timing.
- Sanitized output: docs/scans/scan1-tcp-common-ports.txt and docs/scans/scan2-service-detection.txt

## Findings
- SSH discloses its exact version. Low severity. The real fix is keeping packages patched.
- Nginx hides its version, so the Day 2 server_tokens off setting works.
- Only 22 and 80 are reachable, which matches the design.

## What this scan does not show
- This is not a true "before" state. Days 1 and 2 had already changed the server.
- Earlier state, from my own outputs:
  - Day 1 (sshd -T): <fill in the values you saw>
  - Day 2 (ss -tlnp): <fill in which ports were listening>
- I scanned from the one IP my security group allows for SSH. A scan from another IP would probably show 22 filtered. I have not tested this.
- I did not check the UFW log, so I can't say which layer dropped the probes to 443 and the other ports.

## Defenses
- fail2ban sshd jail: Total banned 0 after both scans.
- Expected: it reacts to failed SSH logins, and a port scan makes none. It does not protect against port scanning.

## 443 decision
- I removed the 443 rule from the security group, <before / after> the two scans (pick one).
- Reason: nothing listens on 443, so the rule only widened the attack surface.
- Add it back when TLS is set up.
