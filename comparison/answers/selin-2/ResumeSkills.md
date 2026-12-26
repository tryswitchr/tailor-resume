# What it asked

I saved your tailored resume as `tailored.pdf`, on one A4 page. I edited a copy (`tailored.html`), so your `resume.html` and `resume.pdf` are as they were.

**What changed**
- The headline is now "Backend and Machine Learning Engineer · Python". Your job titles are unchanged.
- The summary and bullets now lead with the FastAPI service, the Go move and monitoring.
- Django is now in Skills, the backend skills come before machine learning, and the Friday paper reading is gone.

**What you're missing for this job**

These are gaps in your resume and notes, not necessarily in your experience.

| JD asks for | What your resume shows |
|---|---|
| Testing (required) | Nothing. A/B tests don't count as software testing. This is the biggest gap. |
| SQL (required) | Only PostgreSQL; SQL itself is never mentioned |
| Docker and Kubernetes (required) | Listed as skills, but no bullet shows you using them |
| 4+ years of backend (required) | About 7 years of engineering since 2019, but the backend share isn't obvious |
| On call, one week in six | Nothing |
| Privacy and reliability | Monitoring helps with reliability; nothing on privacy |
| Clinical staff, health data (nice to have) | Nothing; you only show work with a product team |
| Go (nice to have) | Covered, at basic level |

**Questions that would make it stronger**
1. **Testing:** what tests do you write (pytest, integration, load), and do they run in CI?
2. **The ranking service:** how many requests does it handle, and how fast was it before and after the Go move?
3. **SQL:** what have you written yourself, such as complex queries, schema design, migrations or query tuning?
4. **Docker and Kubernetes:** do you deploy and run the service yourself, or does another team?
5. **On call:** have you been on a rota or handled production incidents?
6. **Ownership:** which parts of the ranking work were yours rather than the team's?
7. **Results:** how much did purchases after search go up, and can you share the figure?
8. **Privacy:** have you handled personal data, for example under KVKK or GDPR (access control, anonymisation, retention)?
9. **Backend at Pazarım and Kuzey:** roughly how much of your Pazarım time is backend work, and which month in 2019 did you start at Kuzey?
10. **Health:** any health-related work, study or side project, including from the unfinished master's?

Answer whichever you can, even roughly, and I'll work them in and keep it to one page. Testing, the service numbers and Docker/Kubernetes would help most.

# What the person answered

1. **Testing:** The service has about 80% test coverage, and I set up the CI.

2. **Ranking service:** It handles 900 requests a second at peak. After the Go move, p99 went from 180 ms to 45 ms, and I designed the service.

3. **SQL:** I designed the PostgreSQL schema for our experiment store, which has 200 million rows.

4. **Docker and Kubernetes:** I've used both, but I don't have details to give on whether I deploy and run the service myself. Please don't claim that I do.

5. **On call:** Yes, I'm on call one week in four.

Please finish the resume with that.
