---
title: "Linux Privilege Escalation: My Go-To Checklist"
slug: linux-privilege-escalation-checklist
section: Research
tags: ["linux", "privesc", "ctf"]
summary: "A practical Linux privilege escalation checklist for labs and CTFs: sudo, SUID, cron, capabilities, writable paths, and kernel checks, with hardening tips."
status: published
---

# Linux Privilege Escalation: My Go-To Checklist

![Linux privilege escalation flow](assets/privesc-flow.svg)

Privilege escalation is enumeration plus patience. The system usually tells you where it is weak; your job is to listen in the right order.

## 1. Who am I?

```bash
id
whoami
hostname
uname -a
```

## 2. Sudo rights

```bash
sudo -l
```

Look for binaries you can run as root, especially editors, pagers, and interpreters. GTFOBins is your reference in labs.

## 3. SUID binaries

```bash
find / -perm -4000 -type f 2>/dev/null
```

Unusual SUID binaries are gold. Standard ones need known weaknesses or misconfiguration.

## 4. Cron jobs

```bash
cat /etc/crontab
ls -la /etc/cron.d/
```

Writable scripts executed by root on a schedule are a classic path.

## 5. Capabilities

```bash
getcap -r / 2>/dev/null
```

`cap_setuid` on an interpreter can be as good as root in a lab.

## 6. Writable paths and PATH hijacking

```bash
echo $PATH
find / -writable -type d 2>/dev/null | head
```

If root runs a command without a full path and your directory comes first, you may control what executes.

## 7. Interesting files

```bash
find / -name "*.txt" -o -name "*.bak" 2>/dev/null | head -50
ls -la /home/
```

Backups, notes, and config files often contain credentials in CTFs and real misconfigurations.

## Hardening

- Least privilege sudo rules, no shell escapes
- Remove unnecessary SUID bits
- Root cron scripts must not be user-writable
- Audit capabilities and writable system paths
- Patch the kernel and monitor privilege changes

*Educational content for labs and CTFs. Test only on systems you own or are authorized to assess.*
