# Day 2: Firewall, fail2ban, Nginx headers

## UFW
- State before: inactive
- Defaults: deny incoming, allow outgoing
- Rules: 22/tcp and 80/tcp, IPv4 and IPv6
- SSH allowed from anywhere in UFW; the security group is the IP gate (my IP changes)
- 443 not opened: nothing listens on it (HTTPS not set up)
- Tested: new SSH login and website worked after enabling

## fail2ban
- Installed; sshd jail with systemd backend
- Settings: maxretry 3, findtime 10m, bantime 1h
- Test: 3 failed logins, banned in under a second, unbanned exactly 1 hour later (log shows both)
- Finding: the ban also dropped my open sessions, so a second open session is not a safety net
- Lesson: run ban tests from a second IP, e.g. a phone hotspot
- Value: reduces log noise and scanner traffic; password login is already off

## Nginx headers
- Before: Server header showed the version; no security headers
- After: version hidden, X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy set
- CSP: enforcing; script-src 'self'; style-src allows 'unsafe-inline' because the page has inline styles
- HSTS skipped: no HTTPS yet
- Known: no favicon (404 expected)

## Open items
- No HTTPS yet (no domain, so self-signed or none)
- Security group still allows 443 although nothing listens
- Inline styles could be moved to a CSS file later
