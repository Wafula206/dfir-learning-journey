# Month 1 — Linux Architecture & Environment Assessment

Part of a 12-month Digital Forensics and Incident Response (DFIR)
learning journey.

## 1. System Overview
- OS: Kali Linux
- Kernel: ![alt text](image.png)
- systemd: 260
- Timezone: East Africa Time (EAT, UTC+3), Network Time Protocol (NTP) synchronized
- Current user: standard non-root user (uid=1000)
- Sudo access: yes (user is in the sudo group)

## 2. Filesystem Hierarchy
| Directory | Purpose | DFIR relevance |
|---|---|---|
| /etc | configuration files | account configs (passwd, shadow), service configs |
| /var/log | log files | primary evidence source |
| /home | user home directories | bash history, SSH keys |
| /tmp | temporary files | attacker staging area |
| /proc | live process info | volatile — lost on reboot |
| /bin, /usr/bin | programs | tools (ls, grep, journalctl) |
| /root | root user's home | root-only |

## 3. Users & Authentication
- Current user: non-root, uid=1000, member of sudo group (username redacted)
- `/etc/passwd`: field 2 is `x` for all users → password hashes are in `/etc/shadow`
- `/etc/shadow` (values redacted):
  - root → `!` (locked — password login disabled)
  - daemon/bin/sys → `*` (no valid password — service accounts)
  - standard user → active password hash, prefix `$6$` (SHA-512), value redacted
- Access control: `/etc/shadow` is root-only. Without sudo → "no read permission."
  With sudo → "ASCII text" (readable).
- `su` vs `sudo`:
  - `su` (no arg) → asks for root's password → fails (root locked)
  - `su <user>` → asks for that user's password → succeeds for standard user
  - `sudo <cmd>` → asks for current user's password, checks sudoers → succeeds (user in sudo group)

## 4. Running Processes & Services
- Notable processes: 
![alt text](image-1.png)
- Running services: ![alt text](image-2.png)
- SSH status: <<running or not running — from `systemctl status ssh --no-pager`>>
- DFIR relevance: running services reveal attack surface; unexpected processes may indicate compromise.

## 5. Evidence Sources Identified
- systemd journal: persistent at `/var/log/journal/` (933 MB)
- Auth sources: Pluggable Authentication Modules (PAM) for sudo/su, systemd-logind, sshd (if running)
- Timezone: EAT (UTC+3), NTP synchronized → timestamps reliable
- Limitations: <<e.g., SSH not running → no sshd auth events>>
- Generated evidence: failed `su`, successful `su <user>`, `sudo` uses — all in journal

## 6. Error Diagnosis Practice
- Command: `sudo cat shadow head -10`
- Error: `cat: invalid option -- '1'`
- Cause: syntax error — `cat` does not accept `-10`; `head` does.
- Correct: `sudo head -10 /etc/shadow` OR `sudo cat /etc/shadow | head -10`
- Lesson: distinguish permission error ("no read permission") vs path error ("No such file") vs syntax error ("invalid option")

## 7. What I Learned / Questions
- Surprise: root is locked by default on Kali, so `su` to root fails even with the correct password.
- Question: how do I distinguish a normal running service from a suspicious one?

## 8. Sensitive Data Handling Policy
- Never record plaintext passwords, full password hashes, SSH private keys,
  API tokens, or real IP addresses in documentation.
- Record only: the type of credential, the prefix/format, and its meaning.
- Example: "user has an active SHA-512 hash (prefix $6$), value redacted."
- Applies to notebooks, project reports, GitHub commits, and screenshots.

## 9. Glossary of Terms
- DFIR — Digital Forensics and Incident Response
- SOC — Security Operations Centre
- SIEM — Security Information and Event Management
- IOC — Indicator of Compromise
- PAM — Pluggable Authentication Modules
- NTP — Network Time Protocol
- UID — User Identifier
- GID — Group Identifier