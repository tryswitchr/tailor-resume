# What it asked

**1. Files**

- `tailored.pdf` is one page, A4.
- `tailored.html` is the editable source.
- `resume.html` and `resume.pdf` are unchanged.

**2. What changed**

- The headline and profile now lead with code review, secrets and fixing test findings with developers, the closest matches to the job.
- The bullets are reordered and labelled so each duty is easy to find.
- The profile adds your years in security, AWS, Python and your languages.
- Semgrep is marked as static analysis. I didn't say you run it in CI, because your notes don't.

**3. Lines to check**

| On the page | Your notes say | What to check |
|---|---|---|
| Single login secured with security keys | "one login with keys" | Kept from your resume. Did you mean physical or passkey-style security keys? |
| Improved how staff handle suspicious links and messages | "people used to click on anything, better now" | What did you do to bring that about? If nothing specific, cut it. |
| Windows servers and backups across 40 branches | "Windows servers, backups, helped staff, 40 branches" | Did the servers and backups cover all 40? |

I checked the other lines against your notes and they don't claim more than you wrote.

**4. How well it fits**

**Worth applying, but a stretch on some duties as the page stands.** Location and years look fine, and being the first security person is a strong story. Threat modelling, training, CI scanning and OWASP aren't shown yet.

| They ask for | You show | Gap |
|---|---|---|
| Threat modelling | Nothing | Big |
| Developer training | Staff awareness only, method unstated | Big |
| OWASP Top 10 | Nothing | Big |
| Static analysis and secret scanning in CI | Semgrep listed, secrets cleaned up, no CI | Big unless you've done it |
| Own the penetration test programme | You fix findings from an annual external test | Medium |
| 3+ years in application security | Nearly five years in a broad security role that includes code review | Possible question |
| Respond to incidents | First call | Medium: no example |
| AWS and a scripting language | Listed in skills, no work shown | Medium |
| Plus: ISO 27001, health data, Kubernetes | An unnamed certification; nothing on the other two | Smaller |
| Remote from Portugal or Spain | Porto | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Secrets and scanning:** how does it "stay clean"? Is Semgrep or a secret scanner running in CI, who set it up, on how many repositories, and what has it caught?
2. **Developers:** how many are there? Have you shown or taught them anything, or talked through a design's risks before it was built, even informally? How often?
3. **Code review:** what do you look for, how many releases a year, and what's a real problem you caught (injection, broken access control, anything like that)?
4. **Outside test and incidents:** do you choose the tester, set the scope or track findings until they're closed? What's one odd event you handled, and what did you do?
5. **Certificate and cloud:** was it ISO 27001, and which parts were yours? What have you done in AWS or written in Python? Any health data or Kubernetes, or anything else you set up that isn't on the page?

To prepare for the interview, have one story ready about a developer who disagreed with a security fix, and how you got it resolved. The posting asks for patience with developers.

# What the person answered

1. Physical hardware keys, with Okta, for all 260 staff in 4 months.

2. I ran test phishing emails and wrote the short lessons. Clicking went from 31% to 6% in 18 months.

3. I don't know that they covered all 40, so don't claim that.

4. A scanner check runs on every pull request; I found 412 secrets and all were replaced, and 3 slipped through last year.

5. There are 80 developers. I sit with teams at the start of a feature and we draw what could go wrong, which we've done for 14 features.

Please finish the resume with that.
