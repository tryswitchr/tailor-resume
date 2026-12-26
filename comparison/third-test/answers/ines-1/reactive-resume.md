# What it asked

I saved **`tailored.pdf`**: one A4 page, built from a copy (`tailored.html`), with your originals unchanged. This was a standard-depth pass (say "quick" or "deep" to change it). It's a safe first draft using only what's in your resume and notes, and your answers below can make it much stronger.

## What changed
- **Headline:** "Security Engineer" is now "Security Engineer · code review, secrets and incident response".
- **Profile:** rewritten to lead with code review, secrets and fixing test findings, and to name Semgrep, Burp Suite, AWS and Python.
- **Marola bullets:** same wording, reordered so application security comes first and questionnaires last.
- **Skills:** regrouped with application security first. Nothing added or removed.

## How you match

| Requirement | Weight (3 = central) | What you have now | Status |
|---|---|---|---|
| Based in Portugal or Spain | must | Porto | ✅ Met |
| 3+ years in application security | 3 | Security role since Feb 2022, but a broad one | ❓ Unclear |
| Threat modelling | 3 | Nothing | ❌ Missing |
| Code reviews | 3 | Reviews before major releases | ✅ Shown |
| Training developers | 3 | Only staff habits around suspicious links | ❌ Missing |
| Static analysis and secret scanning in CI | 3 | Semgrep listed, secrets cleaned up, no mention of CI | 🟡 Close |
| Penetration test programme | 3 | Fixing findings from the yearly outside test | 🟡 Close |
| Incident response | 2 | You get the call | ✅ Shown |
| Scripting language | 2 | Python, listed with no example | ✅ Listed |
| AWS | 2 | Listed with no example | ✅ Listed |
| OWASP Top 10 | 2 | Not mentioned | ❓ Unclear |
| Patience with developers | 1 | Fixing findings together | ✅ Shown |
| *Plus:* health data, Kubernetes | nice | Nothing | ❌ Missing |
| *Plus:* ISO 27001 | nice | "The certificate", type not named | ❓ Unclear |

By weight, about **59% of the core requirements** are covered, which makes this a **reasonable stretch**. That's my own rough measure, not an employer's score, and your answers could raise it.

## Questions
1. **CI:** Do Semgrep or a secret scanner run automatically in your pipeline? If so, did you set it up, what does it block, and across how many repositories?
2. **Developers:** How many are there at Marola? Have you ever discussed risks at design stage (even informally, on a whiteboard), or shown developers how to avoid a type of bug?
3. **Application security depth:** Roughly how much of your week goes on it? What have you found in code review or with Burp Suite, such as injection or broken access control? Have you used Python or AWS for any of it?
4. **Outside test and incidents:** Is the yearly test a penetration test? Do you scope it, pick the vendor or track findings until closed? Can you describe one incident: what happened, what you did and the result?
5. **Certificate:** Is it ISO 27001, and which parts did you do yourself?

Rough numbers help too, such as how many people moved to the single login, or how many questionnaires you handle a month. "About 10" is fine.

Before sending, read the PDF through and check you could talk for two minutes about each bullet. Don't claim threat modelling or Kubernetes unless you've done them.

# What the person answered

1. **CI:** Yes, the secret scanner runs on every pull request. It came after I found 412 secrets in the code and replaced them all, and 3 slipped through last year.

2. **Developers:** 80. I sit with teams at the start of a feature and we draw what could go wrong (14 features so far), and I wrote short lessons for the phishing tests, which took clicking from 31% to 6% in 18 months.

3. **Application security depth:** I don't know the weekly share. I do about 50 code reviews a year and use Burp to check fixes, but I'm not a penetration tester.

4. **Outside test and incidents:** We pay for one outside test a year and I fix the findings with the developers; serious ones went from 11 to 2 in two years. We've had 5 real incidents, the worst a stolen contractor account, closed in 2 hours.

5. **Certificate:** Yes, ISO 27001. The consultant led it; I collected evidence and wrote 6 of the policies.

Please finish the resume with that.
