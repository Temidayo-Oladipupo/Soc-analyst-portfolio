# Case 01: Account-suspended email (invented)

**Type:** Phishing | **Verdict:** [Malicious, Suspicious or Benign] | **Confidence:** [High, Medium or Low]

*This case uses an invented email. No real company or personal data is included.*

## Summary
[One or two sentences: what kind of attack, your verdict, and whether anyone interacted.]

## The email
```
From: "Maplebank Security" <alerts@maplebank-secure.example>
Reply-To: support.team.help@gmail.com
Return-Path: <x7@mailer77.example>
Authentication-Results: spf=fail; dkim=none; dmarc=fail
Received: from unknown (203.0.113.45) by mx.google.com
Subject: URGENT: Account suspended, verify within 24 hours

Dear customer,
Your account has been suspended due to suspicious activity.
Verify now or it will be permanently closed.

<a href="http://maplebank.example.account-verify.example/login">www.maplebank.example/verify</a>
<a href="http://203.0.113.50/secure">Confirm your identity</a>
<a href="https://short.example/Xk29a">Unlock account</a>
```

## Sender analysis
[Compare From, Reply-To, Return-Path and the Received line.]

## Authentication
[SPF, DKIM and DMARC results. Say none or fail precisely.]

## Links
[Each link on its own: real domain, visible text, protocol. Write domains in defanged form.]

## Content
[The lure, the deadline and the pressure tactics.]

## Assessment
[What the evidence shows for this email.]

## ATT&CK mapping
[Code, the evidence for it, and what is not shown.]

## Recommended actions
[What should happen next.]

## Limitations
[What you did not check.]
