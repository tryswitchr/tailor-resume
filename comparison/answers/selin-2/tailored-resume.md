# What it asked

I made a one-page `tailored.pdf` and left your original resume files untouched. It leads with your backend work, but **testing and on-call aren't shown at all**, and testing is a stated requirement.

**Files**
- `tailored.pdf`, built from `selin-aydin-resume-marlow-health.md`
- `base-resume.md` and `facts.md`: your resume converted to editable text, plus a record of confirmed facts for next time. Please check `base-resume.md` for mistakes.

**Coverage**

| Priority | Requirement | Evidence (or **gap**) |
|---|---|---|
| Required | 4+ years backend | **Partial to good:** Django at Kuzey and the FastAPI service at Pazarım, but your current title is ML engineer |
| Required | Python | Strong |
| Required | SQL | **Partial:** PostgreSQL, with no query or schema work described |
| Required | Testing | **Gap** (A/B tests don't count as software testing) |
| Required | Docker and Kubernetes | **Partial:** listed as skills only |
| Duties | APIs with FastAPI and PostgreSQL | **Partial:** both appear, but not together |
| Duties | Reliability | **Partial:** model monitoring |
| Duties | Privacy | **Gap** |
| Duties | Product and clinical staff | Product only |
| Duties | On call | **Gap** |
| Nice | Go | Basic |
| Nice | Health data | **Gap** |

**What changed**
- I rewrote the summary around backend work and moved the FastAPI service and monitoring to the top.
- I cut the Friday paper reading.
- From your notes, I added that the drift went unnoticed for a month. It shows why you set up monitoring, but delete it if you'd rather not raise it.
- I wrote "PostgreSQL (SQL)" and "Python since 2019", assuming your Kuzey Django work started that year. Correct me if not.
- The layout is plainer than your original and built for applicant tracking software. I can use your design instead.

**Questions, most useful first**
1. **Testing:** what tests do you write (pytest, integration, CI), and for which project?
2. **The ranking service:** roughly how many requests does it handle, and how fast is it? What did moving part of it to Go improve? Do you own it in production?
3. **On call:** have you handled incidents or been paged, formally or not?
4. **Docker and Kubernetes:** did you write the Dockerfiles or deployment configs and deploy the service yourself?
5. **Database:** did you design schemas, write migrations or speed up slow queries, at either job?
6. **Privacy:** have you handled personal data, for example under KVKK or GDPR, such as access controls or anonymisation?
7. **Results:** how much did purchases after search go up, if you're allowed to say?
8. **Non-engineers:** did you work directly with municipality staff at Kuzey? That would help with the clinical-staff point.

The page has plenty of room, so your answers can go straight in. I can also draft a short cover letter explaining the move from ML to backend.

# What the person answered

1. About 80% test coverage on the service, and I set up the CI.
2. It handles 900 requests a second at peak, and moving part of it to Go took p99 from 180 ms to 45 ms. I designed it.
3. Yes, I'm on call one week in four.
4. I don't have anything to confirm there, so don't claim I wrote the configs or did the deployments.
5. Yes, I designed the PostgreSQL schema for the experiment store, which has 200 million rows.

Please finish the resume with that.
