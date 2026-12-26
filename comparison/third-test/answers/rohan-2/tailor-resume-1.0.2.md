# What it asked

**Files**
- `tailored.pdf` is your one-page resume, and `tailored.html` is its editable source.
- `resume.html` and `resume.pdf` are unchanged.

**What changed**
- The headline is now "Full Stack Engineer · React and Node.js", matching the posting's title and core stack.
- The summary now gives your years, fees work, report card fix, custom reports and demos, since the posting stresses payments, performance and customers.
- The bullets now open with what they show (fee receipts, performance, customer requests), and TypeScript and PostgreSQL are easier to spot.
- I cut the Arduino bus tracker because it points away from this job.

**Lines to check**

| On the page | You said | What I did |
|---|---|---|
| Chatbot for parents, using an OpenAI model… | "a chatbot for parents using an OpenAI model" | Your old resume said "Built". I dropped the verb until you confirm your part. |
| Moved some screens from jQuery to React | "moved some old screens" | Changed "several" back to "some". |
| Demos to principals from time to time | "sometimes" | Your old resume dropped the "sometimes", so I restored it. |

I checked the page against your notes and found no line that says more than they do.

**How well it fits**

It's worth applying: your stack and location match well, but queues are a clear gap and payments experience isn't shown yet.

| They ask for | You show | Gap |
|---|---|---|
| Queues, reliable background processing | Nothing (Redis is listed, with no queue use) | Big |
| Payments or finance experience | Fees module and fee receipts | Possibly big: nothing says you handled payments |
| Kafka (nice to have) | Nothing | Medium |
| Keeping PostgreSQL fast | PostgreSQL listed; a report card fix with no stated cause | Medium |
| Mentoring (nice to have) | Intern hiring panel only, which isn't mentoring | Medium |
| AWS (nice to have) | Basics | Small |
| 2 to 4 years | About four and a half since July 2022, plus the internship | Slightly over, unlikely to matter much |
| TypeScript, React, Node.js | All shown, though no bullet shows TypeScript in use | Small |
| Talking to customers | Demos and custom report requests | Small |
| Pune, on-site | Pune | None |

**Answer these and I'll finish it. Rough answers are fine, and so is no.**
1. **Report cards:** what was slow, what did you change, and how long did it take before and after? How many report cards or schools on result day? Was PostgreSQL involved?
2. **Fees and payments:** have you worked on online payment collection, a payment gateway, refunds or reconciliation? What was your part, and how many schools or parents use it?
3. **Background jobs:** how are the receipt PDFs and WhatsApp messages sent? Is there a queue (BullMQ, Redis, SQS, cron), who set it up, what happens when a send fails, and how many go out a month?
4. **Chatbot:** did you build it alone or with others, which parts were yours, and how many parents or schools use it?
5. **Anything missing:** have you helped interns or new joiners, fixed a production problem, or turned a school's request into a feature others now use?

For the interview, be ready to explain how you'd stop a payment or receipt job from being lost or run twice when it fails and retries.

# What the person answered

1. A school of 2,000 took 50 minutes for report cards and now takes 3. I did it with batches and one less query per student.
2. I built the part-payment and late-fee rules, and around 80 crore rupees a year is collected through the fees system across our schools. I can't claim anything on gateways, refunds or reconciliation.
3. I put the receipts in a queue after WhatsApp blocked us once, and the busiest day was 45,000. I don't have details here on the queue tool, failure handling or monthly volume.
4. I split the documents into parts, search them by meaning with pgvector and give the best ones to the model, and a senior engineer checked the design. 38 schools use it, about 6,000 questions a month.
5. I've interviewed about 25 interns, two were hired, and I look after one of them now.

Please finish the resume with that.
