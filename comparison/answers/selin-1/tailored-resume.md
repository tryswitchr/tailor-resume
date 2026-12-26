# What it asked

I've built `tailored.pdf` and checked that it's one page; here are the results.

**Files** (your `resume.html` and `resume.pdf` are unchanged)
- `tailored.pdf` and its editable source, `tailored.md`
- `base-resume.md`, your current resume converted to Markdown (please check it), and `facts.md`, where I'll record what you confirm

The layout is simpler than your original, so that application-screening software reads it cleanly.

**Coverage**

| Priority | They ask for | What your resume shows |
|---|---|---|
| Must | 4+ years ML in production | Covered: ML engineer since Feb 2022 |
| Must | Search or recommendations | Strong: search ranking |
| Must | Python | Strong |
| Must | A compiled language | **Weak:** Go, basic |
| Must | MLOps | Good: weekly retraining, monitoring, Docker, Kubernetes |
| Duty | Own ranking, 12M products | **Partial:** no ownership or catalogue size shown |
| Duty | Low-latency serving | **Partial:** you built the service, but there are no latency figures |
| Duty | Experiments, explaining results | Partial: A/B tests, but nothing on presenting results |
| Duty | Monitoring and data quality | Monitoring covered; **data quality missing** |
| Plus | Vector search | **Not shown:** embeddings and Elasticsearch are listed, vector search isn't |
| Plus | Mentoring, talks | **Missing** |

I moved skills above experience, put search ranking and serving first, and left out nothing from your experience.

**Questions, most useful first.** The page is less than two thirds full, so there's room for your answers.
1. **Ranking model:** what did you personally do (features, training, rollout), and did you lead any of it? How much did purchases after search go up?
2. **Scale and speed:** how many products and searches does Pazarım handle? What was latency before and after the move to Go?
3. **Go:** how much have you written, and is it running in production now? Any other compiled language?
4. **Embeddings:** did you train or build them, and are they used for nearest-neighbour (vector) search?
5. **Monitoring:** what does it track, and has it caught anything since? Have you done any data-quality checks? Your notes say the drift went unnoticed for a month. I left that off the resume, but it would make a good interview story.
6. **Experiments:** roughly how many A/B tests, and have you presented a result that changed a business decision?
7. **Mentoring and talks:** have you onboarded anyone, reviewed a junior's work, or presented at a meetup or internally?
8. **Work eligibility:** the role is remote in Europe. Do you know whether they hire from Turkey? It's worth checking before you apply.

I can also draft a short cover note or prepare interview talking points.

# What the person answered

1. I built the features and trained it, and a colleague did the labels. Purchases from search went up 6.4% in a 5-week A/B test with 1.1 million users.

2. Peak is 900 requests a second, and p99 went from 180 ms to 45 ms after the move to Go. I don't have a figure for the number of products.

3. I only know Go a bit, but the part of the ranking service we moved to it is what brought latency down. I have no other compiled language to add.

4. They're embeddings for product titles, used with vector search in Elasticsearch. Searches with no results went from 9% to 4%.

5. It watches 22 features and pages us, and has caught 3 problems since, all fixed the same day. I don't have any separate data-quality checks to add.

Please finish the resume with that.
