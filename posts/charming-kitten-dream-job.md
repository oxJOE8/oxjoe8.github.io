---
title: "Charming Kitten and the Dream Job Trap: Anatomy of an APT Campaign"
slug: charming-kitten-dream-job
section: Research
tags: ["apt", "charming-kitten", "social-engineering", "dll-side-loading", "malware"]
summary: "How Charming Kitten used fake LinkedIn recruiters, a fake careers site, DLL side-loading and cloud-hidden C2 to target aerospace and defense staff — and where defenders can break the chain."
status: published
---

# Charming Kitten and the Dream Job Trap: Anatomy of an APT Campaign

![Dream Job kill chain diagram](assets/charming-kitten-chain.svg)

The most effective intrusion in this story never exploits a buffer. It exploits a career. **Charming Kitten**, an Iranian APT group also tracked as TA455, ran a campaign from at least September 2023 targeting aerospace, aviation, and defense personnel across the Middle East — including Israel and the UAE, and possibly Turkey, India, and Albania. The lure was simple and human: a dream job.

This writeup breaks down the campaign as documented by ClearSky Cyber Security and later adversary-simulation research, then focuses on what defenders can actually detect. It is an original analysis for education and defense.

## TL;DR

- **Actor:** Charming Kitten (TA455)
- **Targets:** aerospace, aviation, and defense staff
- **Lure:** fake LinkedIn recruiters offering attractive roles
- **Delivery:** fake careers website, then a malicious ZIP archive
- **Execution:** DLL side-loading through a legitimate-looking application
- **Malware:** SnailResin
- **C2:** hidden behind legitimate cloud services and Cloudflare
- **Core lesson:** trust abuse at every step beats a single technical exploit

## Stage 1 — The recruiter who does not exist

The campaign begins on LinkedIn. The operators created fake recruiter profiles with plausible names and a fabricated company, **Careers 2 Find**. Targets received personalized approaches about roles matching their expertise, such as aircraft systems positions.

Why this works:

- A job approach is flattering, not alarming. Curiosity replaces suspicion.
- LinkedIn is a trusted platform, so the first contact inherits that trust.
- Personalization signals legitimacy: the role matches the victim's real background.

Defensive signal: unsolicited recruiters pushing the conversation off-platform quickly, with a company that has no verifiable footprint, should be verified through official channels before any file is opened.

## Stage 2 — The fake careers website

Victims were directed to a lookalike recruitment site, `careers2find[.]com`, hidden behind Cloudflare so the real hosting stayed obscured. The site presented a convincing job posting. Engaging with it led to a PDF with instructions and a ZIP archive, `SignedConnection[.]zip`.

The instruction PDF is a quiet masterpiece of social engineering: it tells the victim exactly how to extract and run the files "safely." When instructions come from the attacker, every step the victim follows feels like due diligence while actually completing the infection.

## Stage 3 — DLL side-loading: the trusted app carries the payload

Inside the ZIP sat a legitimate-looking executable, `SignedConnection.exe`, alongside ordinary runtime DLLs — and one malicious library, `secur32.dll`.

Windows loads DLLs using a search order. When an application starts, it may load a DLL from its own folder before the system directory. That is **DLL side-loading**:

1. The victim extracts the ZIP and runs the executable.
2. The executable requests `secur32.dll`.
3. Windows finds the attacker's copy in the application folder first.
4. Malicious code runs inside a trusted-looking process.

No exploit is required. The operating system is doing exactly what it was designed to do; the attacker simply arranged the furniture.

```text
# Generic detection idea (Sigma-style pseudocode)
title: DLL Loaded From User-Writable Path
selection:
  EventType: ImageLoad
  ImageLoaded|endswith: '\secur32.dll'
  ImageLoaded|contains:
    - '\Users\'
    - '\Downloads\'
    - '\AppData\'
condition: selection
level: high
```

## Stage 4 — SnailResin and cloud-hidden command and control

The loaded DLL delivered **SnailResin** malware. Reported behaviors include discovering the victim's public IP through a legitimate service, fetching encoded C2 information from a compromised GitHub account, and communicating through infrastructure hidden behind Cloudflare. Data was encoded to blend with ordinary traffic.

This is the modern pattern: instead of obviously malicious servers, the malware rides services every network already allows. Blocking GitHub or Cloudflare outright is rarely possible, so detection has to focus on behavior, not just destinations.

Simulation research on this chain describes the implant pattern in detail:

- HTTPS communication that tolerates certificate problems so a fake server still works
- A check-in handshake, then JSON-based tasking from the C2
- Randomized sleep with jitter, so beaconing does not look metronomic
- Hidden `cmd.exe` or PowerShell execution with output captured back to the operator
- Native file reading and Base64 encoding for exfiltration

```text
# Behavioral hunt: trusted app spawning shells
parent_process IN (downloaded_or_unsigned_executables)
AND child_process IN ("cmd.exe", "powershell.exe")
AND child_window = hidden
AND network_connections_to_new_domains = true
```

## Why the chain is resilient

Each stage borrows trust from something legitimate:

- **People trust:** a recruiter, a career opportunity, helpful instructions
- **Platform trust:** LinkedIn, GitHub, Cloudflare, IP-lookup services
- **Software trust:** a signed-looking application and standard DLL names
- **Traffic trust:** HTTPS to cloud infrastructure, encoded payloads, jittered timing

Removing any single stage breaks the attack, but no single control covers all four. That is why the defense has to be layered.

![Where defenders can break the chain](assets/charming-kitten-detection.svg)

## Detection and prevention checklist

**For individuals**

- Verify recruiters through the company's official site and known contacts.
- Be suspicious of hiring processes that require running downloaded software.
- Never run executables from ZIP files sent during recruitment.

**For organizations**

- Train staff in targeted sectors on recruitment-themed spear phishing.
- Use application control to block unsigned DLLs loading from user-writable folders.
- Alert on legitimate applications spawning hidden shells.
- Monitor egress to cloud services for unusual user agents, beacon jitter patterns, and first-seen destinations.
- Hunt for `secur32.dll` and similar system-named DLLs outside system paths.
- Keep a reporting path that rewards employees for flagging suspicious recruiters.

## Mapping to MITRE ATT&CK

- **T1585.001** — Establish Accounts: Social Media Accounts
- **T1566.003** — Phishing: Spearphishing via Service
- **T1204.002** — User Execution: Malicious File
- **T1574.002** — Hijack Execution Flow: DLL Side-Loading
- **T1071.001** — Application Layer Protocol: Web Protocols
- **T1102** — Web Service (C2 information via legitimate services)
- **T1059.001 / T1059.003** — PowerShell / Windows Command Shell
- **T1041** — Exfiltration Over C2 Channel

## Final thought

Charming Kitten did not need a zero-day. They needed a convincing profile, a fake website, a ZIP file, and a DLL name Windows trusts. The Dream Job campaign is a reminder that the perimeter now includes your LinkedIn inbox — and that the strongest control is a human who pauses before running the file, backed by tooling that notices when a trusted app starts behaving like an implant.

## Sources and further reading

- ClearSky Cyber Security, "Iranian Dream Job" report (November 2024)
- S3N4T0R, "Charming Kitten APT Adversary Simulation," Medium (December 2026): https://medium.com/@S3N4T0R/charming-kitten-apt-adversary-simulation-6b3e12c1f0c0
- MITRE ATT&CK: Charming Kitten group profile

*Original educational analysis based on public reporting. Test only in labs you own or are authorized to assess.*
