# What it asked

I saved a one-page **`tailored.pdf`** (editable source: `tailored.html`); your original resume files are unchanged. This is a first pass at standard depth (say "quick" or "deep" to change that), and your answers below can make it much stronger.

## What you're missing

| Requirement | Weight (3 = most) | What you have now | Status |
|---|---|---|---|
| React | 3 | Full-stack work, jQuery to React migration | Covered |
| Node.js | 3 | Full-stack work | Covered |
| PostgreSQL, keeping it fast | 3 | Only in your skills list | **Not shown** |
| Queues, reliable background processing | 3 | Nothing explicit | **Not shown** |
| Payments or finance | 3 | "Fees module" | Related, but doesn't yet show you handled money |
| TypeScript | 2 | Only in your skills list | **Not shown** |
| Talking to customers, turning problems into features | 2 | Principal demos, custom report requests | Partly covered |
| Nice to have: AWS | 1 | "Basics" | Covered at basic level |
| Nice to have: Kafka, mentoring | 1 | Nothing (a hiring panel isn't mentoring) | Missing |

By weight, you show about 58% of the core requirements: a **reasonable stretch**, and your answers could raise it.

**Experience range:** they ask for 2 to 4 years, and you have about 4½ full-time (5 with the internship). That could count against you at a strict screen. I left your dates as they are.

I've also assumed you can work on-site in Pune.

## What changed
- **Top of page:** the headline now names the main stack, and the summary leads with fees, the report card fix and school-facing work.
- **Order:** custom reports and demos moved up; the jQuery migration and chatbot moved down. The hiring panel is now its own line.
- **Skills:** reordered to match the posting.
- **Removed from this copy:** the Arduino college project.

## Questions, most useful first
1. **Payments:** do parents pay fees through your product? If so, what did *you* build (payment gateway, webhooks, refunds, reconciliation), and roughly how much money or how many transactions go through it?
2. **Background jobs:** how are the receipts generated and sent? Is there a queue (for example on Redis)? Did you handle retries, failures or duplicate sends, and at what volume?
3. **Report cards:** what was slow, what did you change, and how long did it take before and after? Rough figures are fine.
4. **PostgreSQL and TypeScript:** where have you used each? Have you fixed slow queries or worked with large tables? Both are in your headline, so be ready to discuss them.
5. **Customers and scale:** has a school's problem become a feature you built? How many schools or parents use it? Have you mentored any interns or junior engineers?

Short, rough answers are fine, and "no" is useful too. Before sending, read through the PDF and check that you could talk about each line for a couple of minutes.

# What the person answered

1. Yes, around 80 crore rupees a year in fees is collected through it. I built the part-payment and late-fee rules.

2. Receipts go out as PDFs on WhatsApp, up to 45,000 on the busiest day. I put them in a queue after WhatsApp blocked us once.

3. A school of 2,000 took 50 minutes for report cards and now takes 3. I used batches and cut it to one less query per student.

4. I write the PostgreSQL queries for the custom reports schools ask for, and I split and search chatbot documents with pgvector. For TypeScript, I don't have a specific example beyond it being on my skills list.

5. The product is at 420 schools with about 300,000 students. I look after one intern now, one of two hired from the roughly 25 I interviewed.

Please finish the resume with that.
