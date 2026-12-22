---
title: "Stored XSS in Modern Web Apps: From Discovery to Exploitation"
slug: stored-xss-modern-web-apps
section: Research
tags: ["xss", "web-security", "bug-bounty"]
summary: "How stored XSS works in modern web apps, how to find it safely in labs, impact, and the defenses that actually stop it: output encoding, sanitization, and CSP."
status: published
---

# Stored XSS in Modern Web Apps: From Discovery to Exploitation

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
