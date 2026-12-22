---
title: "Nmap Masterclass: Scanning Like a Pro Pentester"
slug: nmap-masterclass-scanning
section: Research
tags: ["nmap", "recon", "pentesting"]
summary: "A practical Nmap workflow: host discovery, port scanning, service detection, scripts, timing, and how to read results like a pentester."
status: published
---

# Nmap Masterclass: Scanning Like a Pro Pentester

![Cover](assets/cover-nmap.webp)

![Nmap scan flow](assets/nmap-flow.svg)

Nmap is not just a port scanner. Used well, it is a map of the attack surface: what is alive, what is exposed, and what deserves a closer look.

## Step 1 — Host discovery

```bash
nmap -sn 192.168.1.0/24
```

## Step 2 — Fast top ports

```bash
nmap -F target.lab
```

## Step 3 — Full TCP scan with service detection

```bash
nmap -sC -sV -p- -oA full-scan target.lab
```

- `-sC` runs default scripts
- `-sV` detects service versions
- `-p-` scans all 65535 TCP ports
- `-oA` saves output in all formats

## Step 4 — UDP top ports

```bash
sudo nmap -sU --top-ports 100 target.lab
```

UDP is slow, so scan the top ports first. DNS, SNMP, and TFTP hide here.

## Step 5 — Targeted scripts

```bash
nmap --script vuln target.lab
nmap --script http-enum -p 80,443 target.lab
```

Scripts are powerful and noisy. Use them with authorization and a reason.

## Timing and stealth

```bash
nmap -T2 -sS target.lab
```

Slower timing reduces detection and load. Faster timing finishes sooner but can miss results and trigger defenses.

## Reading results like a pentester

- Open port means reachable, not vulnerable. Verify the service.
- Version banners guide research, but banners can lie.
- Filtered ports tell a firewall story.
- Save outputs; your future self needs evidence.

## Prevention for defenders

- Expose only required ports.
- Patch exposed services first.
- Monitor for scan patterns and new listening services.
- Segment management interfaces away from user networks.

*Educational content. Scan only systems you own or are authorized to assess.*

## Deep dive: scan types explained

- **SYN scan `-sS`:** half-open, fast, needs privileges, less likely to be logged by simple apps.
- **Connect scan `-sT`:** full TCP handshake, works without privileges, noisier.
- **UDP scan `-sU`:** slow because silence is ambiguous; rate-limit carefully.
- **Version scan `-sV`:** probes services to identify software and version.
- **OS detection `-O`:** fingerprints the TCP/IP stack; useful, not always accurate.

## Useful combinations

```bash
# Quick recon
nmap -sC -sV -oA quick target.lab

# All ports, then deep-dive open ones
nmap -p- --min-rate 1000 target.lab
nmap -sC -sV -p 22,80,443,8080 target.lab

# Web-focused
nmap -p 80,443,8000,8080,8443 --script http-title,http-headers target.lab
```

## Common mistakes

- Scanning everything at maximum speed and missing results.
- Trusting banners without verification.
- Forgetting UDP services like DNS and SNMP.
- Not saving output files for reporting.

## Defender view

Scans are reconnaissance. Alert on broad port sweeps, correlate with later exploitation attempts, and keep an inventory so new open ports stand out immediately.
