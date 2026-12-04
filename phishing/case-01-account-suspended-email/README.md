# Case 01: Account-suspended email (invented)

**Type:** Phishing | **Verdict:** Malicious | **Confidence:** High

*This case uses an invented email. No real company or personal data is included.*

## Summary
Phishing email, impersonating a bank, using a suspended account as bait with the aim to lure the reader to a fake login. The evidence points to deliberate impersonation. It is unknown if the reader clicked or entered any details. 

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
The From domain, maplebank-secure[.]example, is a lookalike made by adding a word to the real name, maplebank[.]example. The Reply-To is a free Gmail address, the Return-Path points to mailer77[.]example, and the Received line shows an unknown server at 203[.]0[.]113[.]45. Three fields point to three different places, and none of them is the bank. Together they show a sender hiding its real identity.

## Authentication
SPF failed, which means the server that sent this email was not authorised to send for the domain it claims. DKIM was none, which means the email carried no signature at all, so nothing confirmed who really sent it. DMARC failed because neither check matched the from domain. Taken together, the email could not be verified as coming from the domain shown in the From line.

## Links
1. hxxp://maplebank[.]example[.]account-verify[.]example/login
   The real domain is account-verify[.]example. The bank's name is
   only a decoy at the front. The link uses http, not https, and
   the text shown to the reader (www[.]maplebank[.]example/verify)
   is not where the link goes.
2. hxxp://203[.]0[.]113[.]50/secure
   A bare IP address with no domain name. A real bank would use
   its own name.
3. hxxps://short[.]example/Xk29a
   A URL shortener, which hides the real destination. The https
   does not make it safe.

## Content
The email says the account is suspended and will be permanently
closed unless the reader verifies within 24 hours. It starts with
"Dear customer" instead of a name. The threat and the deadline aim to make the reader act before thinking.

## Assessment
The failed checks, the three conflicting sender details, the
deceptive links and the urgent threat all point the same way. The
email is not polished, which suggests a bulk attempt sent to many
people and not a careful attack on one.

## ATT&CK mapping
T1598 (Phishing for Information). The links lead to what looks like
a fake login page, so the motive appears to be collecting login
details from readers. This is consistent with T1598.003. I can't confirm whether
anyone clicked the links.

## Recommended actions
Do not click anything. Report the email to the bank. Block the sender domain and the link destinations and remove the message from other mailboxes. If anyone has clicked the links, reset their passwords and check their accounts
for suspicious activity.

## Limitations
I did not visit the destination pages or test them in a sandbox,
so I don't know what they collect. I did not check when the
domains were registered. Whether anyone clicked is unknown.
