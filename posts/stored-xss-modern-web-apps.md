---
title: "Stored XSS in Modern Web Apps: From Discovery to Exploitation"
slug: stored-xss-modern-web-apps
section: Research
tags: ["xss", "web-security", "bug-bounty"]
summary: "How stored XSS works in modern web apps, how to find it safely in labs, impact, and the defenses that actually stop it: output encoding, sanitization, and CSP."
status: published
---

# Stored XSS in Modern Web Apps: From Discovery to Exploitation

![Cover](assets/cover-xss.webp)

![Stored XSS flow](assets/xss-flow.svg)

Stored Cross-Site Scripting happens when user input is saved by the application and later rendered in another user's browser without proper encoding. Unlike reflected XSS, the payload waits. Every visitor who opens the page becomes a victim.

## Where to look

- Comments, profiles, support tickets, product reviews
- Admin panels that display user data
- Markdown editors, rich text fields, file names
- Any place data crosses from a low-privilege user to a high-privilege viewer

## Safe lab test

In a lab you own, start with a harmless marker and check how it renders:

```html
<b>oxjoe8-test</b>
```

If the tag renders as bold, HTML injection is possible. Then confirm script context carefully in the lab only:

```html
<script>alert(document.domain)</script>
```

Modern frameworks usually encode by default. Bugs appear when developers bypass that protection:

```javascript
// Dangerous pattern
element.innerHTML = userComment;

// Safer pattern
element.textContent = userComment;
```

## Impact

- Session hijacking when cookies are not HttpOnly
- Actions performed as the victim, including admin actions
- Phishing inside a trusted page
- Wormable spread in social features

## Prevention

1. Encode output for the exact context: HTML, attribute, JavaScript, URL.
2. Use framework auto-escaping; avoid `innerHTML` and `dangerouslySetInnerHTML` with user data.
3. Sanitize rich HTML with a maintained library such as DOMPurify.
4. Set cookies `HttpOnly`, `Secure`, and `SameSite`.
5. Add a strict Content Security Policy as defense in depth.

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

## Final thought

Stored XSS is a trust bug: the application trusts stored data because it came from its own database. Encode on output, every time, no exceptions.

*Educational content. Test only on systems you own or are authorized to assess.*

## Deep dive: contexts matter

The same payload behaves differently depending on where it lands:

- **HTML context:** tags and event handlers matter.
- **Attribute context:** breaking out of quotes matters.
- **JavaScript context:** string escapes matter.
- **URL context:** `javascript:` schemes matter.

That is why one generic filter fails. Encoding must match the context where data is rendered.

## Blind stored XSS

Sometimes the payload fires in a place you cannot see, like an admin panel. In authorized testing, blind XSS is confirmed with a callback you control, proving execution in the victim browser. Defenders should treat user data in admin views as hostile by default.

## Checklist for hunters (labs and authorized programs)

1. Map every input that is stored and displayed elsewhere.
2. Test rendering in each viewer role, especially admin.
3. Check markdown, SVG uploads, and file names.
4. Confirm impact without harming real users.
5. Report with a clear reproduction and fix: output encoding plus CSP.

## Checklist for developers

- Escape by default, sanitize rich text with DOMPurify.
- Never build HTML strings from user data.
- Review every `innerHTML` in code review.
- Add CSP and test it in report-only mode first.
