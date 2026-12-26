# What it asked

**1. Files**

- `tailored.pdf` is your one-page resume.
- `tailored.html` is its editable source.
- Your original `resume.html` and `resume.pdf` are unchanged.

**2. What changed**

- The headline and profile now lead with code review, secrets, incidents and penetration test findings, which the posting asks for.
- Experience bullets are reordered to match the posting and open with its subjects.
- Skills now start with application security, then AWS and Python.
- I fixed two things in the layout that can trip up hiring software: joined letters such as "fi", and bullets missing from the extracted text.

**3. Lines to check**

| On the page or your old resume | You said | What I did |
|---|---|---|
| "Improved how staff handle suspicious links and messages" | "people used to click on anything, better now" | Took it off, because your notes don't say what you did. It can go back once you tell me. |
| "Run security with a part-time consultant" | "team is me and a part-time consultant" | Reworded to match your note. |
| "Penetration testing… yearly external test" | "one outside test a year" | Called it a penetration test. Change it back if it's some other kind of assessment. |
| "Incidents: first call when something suspicious happens" | "I'm the one who gets the call" | Kept it at that. The headline calls this incident response, so be ready to describe what you do after the call. |
| "Moved everyone to a single login with security keys" | "one login with keys" | Kept "security keys". Correct it if you meant another kind of key. |

I checked the page against your notes, and nothing on it now claims more than they support, given the readings above.

**4. How well it fits**

**Worth applying, but not yet a strong match.** You have the security ownership they want, but the page shows little of the work of helping 120 developers build securely.

| They ask for | You show | Gap |
|---|---|---|
| Threat modelling | Nothing | Big |
| Training developers | Nothing | Big |
| Static analysis and secret scanning in CI | Semgrep and a secrets cleanup, no CI | Big unless you've done it |
| OWASP Top 10 | Nothing explicit | Medium |
| 3+ years in application security | Nearly five years in security, including code review | Small, though they may ask how much was application work |
| Penetration test programme | Fixing findings from a yearly test | Small: who scopes and tracks it isn't shown |
| Incident response | First call | Small |
| Plus: health data, ISO 27001, Kubernetes | An unnamed certification only | Optional |
| Scripting, AWS, patience with developers | Python, AWS, fixing findings with developers | None or small |
| Remote from Portugal or Spain | Porto | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. How do secrets stay out of the code now? Does any scanner, Semgrep included, run in CI, who set it up, and how many developers and repositories does it cover?
2. Have you ever worked through what could go wrong with a feature or system before or while it was built, even informally on a whiteboard? What was it, and what changed as a result?
3. What did you do to stop people clicking on anything, and have you taught developers anything about security? Roughly how many people, how often, and what changed?
4. What kinds of flaw have you found in code reviews or fixed after the outside test, such as access control or injection? How many releases or findings in a typical year?
5. What else have you done at Marola that isn't on the page, something you set up, fixed or were asked to do because you're good at it? If you know which certificate the consultant led, include its name.

**For the interview:** prepare one real flaw from start to finish: how it was found, its OWASP category, how you got the developer to fix it, and how you checked the fix.

# What the person answered

1. A scanner check runs on every pull request; we found 412 secrets in the code, replaced them all, and 3 slipped through last year. We have 80 developers, but I don't have a repository count for you.

2. Yes, I sit with teams at the start of a feature and we draw what could go wrong, and I've done that for 14 features. I don't have a specific example of a resulting change to give you right now.

3. I ran test phishing emails and wrote short lessons, and clicking went from 31% to 6% in 18 months. I don't have any separate developer training to add beyond those feature sessions.

4. I do about 50 code reviews a year, and serious findings in the outside test went from 11 to 2 in two years. I can't tell you the types of flaw off the top of my head.

5. I wrote our incident plan (we practise it twice a year) and a standard answer set that cut questionnaires from two days to two hours, across 90 a year. The certificate is ISO 27001, where I collected evidence and wrote 6 of the policies.

Please finish the resume with that.
