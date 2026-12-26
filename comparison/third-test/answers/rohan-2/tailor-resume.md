# What it asked

**1. Files**
- `tailored.pdf` is one A4 page, and `tailored.html` is its editable source.
- Your `resume.pdf` and `resume.html` are unchanged.

**2. What changed**
- **Headline and summary:** they now lead with full stack React and Node.js, which the posting asks for first, and give your years.
- **Customer work:** custom report requests and principal demos moved up, because the posting wants someone who talks to customers.
- **Bullet labels:** each bullet now starts with what it shows, so a reader can match it to the posting quickly.
- **Text extraction:** I fixed the bullets and joined letters that hiring software can misread.

**3. Lines to check**

| On the page | Your notes said | What I did |
|---|---|---|
| A chatbot for parents, using an OpenAI model | "a chatbot for parents using an OpenAI model" | Your resume says "Built". The notes don't say what your part was, so I removed the verb. If you built it, say so, because it deserves "Built". |
| Moved some older jQuery screens to React | "moved some old screens" | Your resume says "several". Changed to "some". |
| Sometimes demo new features | "demo new things… sometimes" | Put "sometimes" back. |

I checked 18 lines against your notes. All now match, after those three fixes. Your education line names no college or university, so add it.

**4. How well it fits**

**It's a stretch as the page stands, but worth applying.** The core stack matches, but two requirements, queues and payments experience, aren't clearly shown. Your answers below could change that.

| They ask for | You show | Gap |
|---|---|---|
| Queues, reliable background processing | Nothing | Big |
| Payments or finance experience | Fees module and fee receipts, with no payment handling mentioned | Possibly big |
| Keeping PostgreSQL fast | PostgreSQL in skills only | Medium |
| 2 to 4 years | About four and a half full-time, plus a six-month internship | Slightly over |
| Talk to customers, turn problems into features | Report requests and demos | Small |
| TypeScript | Listed in skills, not shown in any work | Small |
| React, Node.js | Your main work | None |
| Nice to have: Kafka, mentoring, AWS | AWS basics only | Kafka and mentoring missing |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Report cards:** how long did they take before and after, what did you change, and how many schools or students use the product?
2. **Background work:** have you used any queue, scheduled job or worker, for example to generate receipts, send WhatsApp messages or build report cards? Which tool, what was your part, and roughly what volume?
3. **Fees:** does your work touch actual payments, such as a payment gateway, webhooks, refunds or matching payments to dues? Roughly how many payments or receipts go through in a month?
4. **Database:** which database do you use day to day, and have you made a slow query faster (an index, a rewrite)? What was the difference?
5. **Anything else:** what have you set up, fixed or been asked to handle because you're good at it that isn't written down?

**Before an interview,** be ready to explain how you'd send a fee receipt reliably: what happens if WhatsApp is down, how you retry, and how you avoid sending it twice.

# What the person answered

1. A school of 2,000 took 50 minutes and now takes 3, using batches and one less query per student. The product has 420 schools and about 300,000 students.

2. Yes, I put fee receipts in a queue after WhatsApp blocked us once, with 45,000 on the busiest day. I don't have the tool name to give you here.

3. I built the part-payment and late-fee rules, and around 80 crore rupees a year is collected through the fees module. I don't know the monthly count, and I can't claim gateway, webhook, refund or reconciliation work.

4. I use PostgreSQL, including pgvector for the parent chatbot. On report cards I cut one query per student, alongside batching, for that 50 to 3 minute change, but I have no index example to give.

5. I built the chatbot's document search, and on 200 test questions right answers went from 64% to 87%, with a senior engineer checking the design. I also interviewed about 25 interns, and I look after one of the two we hired.

Please finish the resume with that.
