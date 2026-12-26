# What it asked

**1. Files**

Your tailored resume is `tailored.pdf`, one A4 page, with its editable source in `tailored.html`. `resume.html` and `resume.pdf` are unchanged.

**2. What changed**

- **Headline:** now "Software Engineer · Python, FastAPI, PostgreSQL", because this is a backend role. Your job titles are unchanged.
- **Summary and first bullet:** they lead with the service you built and the move to Go, which answer "build APIs" and the Go nice-to-have.
- **Order:** Skills moved above Experience so Python, Docker and Kubernetes are seen early. Django is added to the list.
- **Bullets:** monitoring and A/B testing moved up, for reliability and product work. The Friday paper reading is gone.

**3. Lines to check**

| On the page | Your notes say | What to check |
|---|---|---|
| "model drift went unnoticed for a month" | "we had drift once and nobody noticed for a month" | It shows why you added monitoring, but it also reveals a team miss. If you'd rather not, I'll use "after a case of drift", as the summary does. |
| "went live in spring 2026" | "went live last spring" | Confirm the year. |

I checked the page against your notes and found nothing claimed beyond them.

**4. How well it fits**

**Worth applying, but the page doesn't yet show several things they ask for.** Your Python and FastAPI work is a good match. A reader may still see an ML engineer and wonder about your backend depth.

| They ask for | You show | Gap |
|---|---|---|
| Testing (required) | Nothing (A/B tests aren't software testing) | Big |
| SQL (required) | PostgreSQL, but SQL isn't named in your notes | Big on paper, probably easy to close |
| 4+ years of backend work | Django from 2019, then the ranking service within an ML role | Possible concern |
| On call one week in six | Nothing | Unknown |
| Reliability and privacy | Monitoring only; nothing on privacy | Partial |
| Docker and Kubernetes (required) | In the skills list only | Thin |
| Product and clinical staff | A/B tests with the product team | Partial (no clinical) |
| Health data (nice to have) | Nothing | Small |
| Go (nice to have) | Basic, used in the ranking service | Small |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **The ranking service:** how many requests does it handle, and how fast was the slow part before and after you moved it to Go? Roughly what share of your time at Pazarım goes on backend work like this?
2. **Testing and SQL:** what tests do you write for the service or wrote for the Django apps, and with what tool? Do you write SQL yourself, for example queries, schema changes or speeding up slow ones?
3. **Running it:** do you deploy the service with Docker and Kubernetes yourself? Are you on call, or have you fixed it when it broke?
4. **Privacy:** have you handled personal data, at Pazarım or for the municipalities? What did you do about access, masking or deletion?
5. **Anything else:** what have you set up, fixed or been asked to do that isn't here, including teaching someone or working with non-technical users at Kuzey?

**Before an interview:** be ready to explain why that part of the service was slow, why you chose Go, and what changed afterwards.

# What the person answered

1. It handles 900 requests a second at peak, and p99 went from 180 ms to 45 after I moved the slow part to Go. I don't know what share of my time to put on backend work.
2. The service has about 80% test coverage and I set up the CI. I designed the PostgreSQL schema for our experiment store, which has 200 million rows.
3. I'm on call one week in four. On deploying with Docker and Kubernetes myself, I can't say.
4. Yes, at Kuzey a building permits app for 3 cities held personal data. I prepared it for a KVKK privacy audit, and we passed.
5. I supervise one intern at a time (I'm on my third, and the second was hired). I also gave a talk on ranking at a Python conference 2024 to around 150 people.

Please finish the resume with that.
