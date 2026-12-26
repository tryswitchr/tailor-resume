# What it asked

I saved the tailored resume as `tailored.pdf`. It fits on one page, and I edited a copy (`tailored.html`), so your originals are unchanged.

**What changed**
- The headline is now "Backend Engineer · Python". Your actual job titles are unchanged.
- The summary and bullets lead with the FastAPI service, then monitoring.
- I dropped the Friday paper reading and moved machine learning to the bottom of the skills.
- I added SQL to the skills, based on your PostgreSQL work. Remove it if you're not comfortable being interviewed on it.
- The monitoring bullet now says drift "went unnoticed for a month". It shows why you built it, but change it if you'd rather not say that on paper.

**What you're missing**

| The job asks for | Where you stand |
|---|---|
| **Testing** (required) | Nothing in your resume or notes. This is the biggest gap. |
| Docker and Kubernetes (required) | Listed as skills, but no bullet shows you using them. |
| SQL (required) | PostgreSQL appears only as a tool at Kuzey, with no example of the work. |
| 4+ years of backend (required) | You've worked in software since 2019, but your current title says ML, so a screener may count only part of it. |
| Reliability, on call | Only the monitoring bullet. |
| Privacy | Nothing. |
| Working with clinical staff | You show product work only. |
| Health data (nice to have) | Nothing. |
| Go (nice to have) | Covered, at a basic level. |

**Questions, most useful first**
1. What tests do you write for the ranking service or did you write at Kuzey (pytest, integration, load), and do they run in CI?
2. Do you deploy and run the service yourself on Kubernetes? Have you been on call or handled an outage?
3. How much traffic does it handle, and how much faster did the Go rewrite make it? A rough figure like "p95 from X to Y ms" is enough.
4. How much did purchases after search go up, and can you share that number? What was your own part in the new model?
5. Does the service use PostgreSQL? Have you designed schemas or fixed slow queries, at either job?
6. Have you handled personal data, for example under KVKK or GDPR, including access controls, masking or deletion?
7. What does the monitoring check and alert on, and has it caught anything since?
8. At Kuzey, did you build APIs, and did you work directly with municipal staff? The second would help with the clinical-staff requirement.

Short, rough answers are fine, and "no" is useful too. I'll only add what you tell me is true.

If the application has a cover note, say why health work interests you and that you're fine with on call one week in six, if both are true.

# What the person answered

1. About 80% test coverage on the ranking service, and I set up the CI. I have nothing to add on tests at Kuzey.
2. I'm on call one week in four. On running the Kubernetes deployment myself or handling an outage, I don't have anything I can confirm right now.
3. It handles 900 requests a second at peak, and moving part of it to Go took p99 from 180 ms to 45 ms.
4. Purchases from search went up 6.4% in a 5-week A/B test with 1.1 million users. I built the features and trained the model, and a colleague did the labels; I don't know yet whether I can share the figure.
5. I designed the PostgreSQL schema for our experiment store, which has 200 million rows. I don't have an answer on whether the ranking service itself uses PostgreSQL, or on fixing slow queries.

Please finish the resume with that.
