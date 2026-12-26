# What it asked

I saved **`tailored.pdf`** (one page, checked visually). I edited a copy, `tailored.html`, and your original files are unchanged.

**What changed**
- The headline is now "Backend Engineer · Python". Your actual job titles are unchanged.
- The summary leads with the FastAPI service and your Django and PostgreSQL work.
- Skills moved above Experience, and the FastAPI service and monitoring bullets come first.
- I added SQL (based on your PostgreSQL work; remove it if that's wrong) and Django to Skills, and cut the Friday paper reading.

**What you're missing**

| JD asks for | Where you stand |
|---|---|
| **Testing** (required) | **Nothing in your resume or notes.** This is the biggest gap. |
| Docker, Kubernetes (required) | Listed as skills, but no bullet shows you using them. |
| 4+ years backend (required) | You have 2019 to now in software, but the recent title is ML, so a recruiter may not count all of it as backend. |
| Reliability, on call | Only the drift monitoring. |
| Privacy | Nothing. |
| Working with clinical staff | Product team only. |
| Health data (nice to have) | Nothing. |
| Go (nice to have) | Covered at a basic level. |

**Questions, most useful first.** Rough answers are fine.
1. **Testing:** what tests did you write for the ranking service or the Django apps? pytest, integration tests, load tests, CI?
2. **Ranking service:** how many requests does it handle, and how fast is it? What got better after the move to Go?
3. **Docker and Kubernetes:** did you deploy and run the service yourself, or did another team?
4. **Production:** are you on call, or have you fixed a live incident? What happened and what did you change?
5. **Privacy:** have you handled personal data, for example under KVKK or GDPR (access control, masking, deletion)?
6. **Kuzey:** did you build APIs or design database schemas there? How many municipalities or users did the apps serve?
7. **Results:** how much did purchases after search go up, and can you share the number?
8. **Health:** any health-related work, even a side project? Is there anything relevant on your GitHub?

I worked from the JD alone and didn't research Marlow Health. I also went straight to a draft instead of pausing for approval at each step, so tell me if you'd rather keep the old order or headline.

# What the person answered

1. About 80% test coverage on the ranking service, and I set up the CI.

2. It handles 900 requests a second at peak, and I designed it. Moving part of it to Go took p99 from 180 ms to 45 ms.

3. I list both as skills, but I can't confirm whether I deployed and ran the service myself or another team did.

4. I'm on call one week in four. We had drift that went unnoticed for a month, so I set up monitoring on 22 features that pages us, and it has caught 3 problems since, all fixed the same day.

5. Yes, at Kuzey the building permits app had personal data, and I prepared it for a KVKK privacy audit, which we passed.

Please finish the resume with that.
