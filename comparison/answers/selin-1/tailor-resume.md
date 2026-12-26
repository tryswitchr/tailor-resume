# What it asked

**1. Files**
`tailored.pdf` is one A4 page, with its editable source in `tailored.html`. `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- **Headline and summary:** they now lead with search ranking, Python, your nearly five years at Pazarım and model serving, which covers the core of the posting.
- **Bullets:** each Pazarım bullet now opens with a label such as "Model serving", "Experiments" or "Monitoring", so a reader can match it to the posting.
- **Skills:** search and MLOps come first, and I added Django from your Kuzey work.
- **Cut:** the Friday paper reading, which answers nothing they ask for. It isn't mentoring or giving talks.

**3. Lines to check**

| On the page | You said | What to check |
|---|---|---|
| New ranking model went live in spring 2026 | "last spring" | Confirm the year. |
| More people buy after searching | the same, with no figure | Know how this was measured and what your part in the model was. |
| Elasticsearch, listed with search skills | listed among your skills | Be ready to say where you used it. |

I checked the page against your notes and found nothing that claims more than they do.

**4. How well it fits**
**Worth applying, but a stretch for the Senior title as the page stands.** Your search ranking and serving work match well. What's missing is evidence of ownership, scale and speed.

| They ask for | You show | Gap |
|---|---|---|
| Remote, Europe | Istanbul | Could rule you out: check that they hire in Turkey |
| Own ranking | Work on ranking in a team of four | Big |
| Low latency serving | A ranking service, with a slow part moved to Go | Big: no latency or traffic figures |
| A compiled language | Go (basic) | Medium to big |
| Vector search (plus) | Title embeddings, with no vector search stated | Medium |
| Mentoring, talks (plus) | Nothing | Medium |
| Data quality | Nothing | Medium |
| Explaining results to the business | A/B tests with the product team | Medium |
| 12 million products | No catalogue size | Unknown |
| 4+ years of production ML, search, Python, MLOps | Nearly five years, ranking, Airflow, monitoring | None or small |

**5. Five questions**
Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Serving:** how many requests does the ranking service handle, and over how many products? What was the latency before and after the Go move, and did you write the Go part yourself?
2. **Your part in ranking:** what did you personally do on the new model (features, training, evaluation, rollout)? Do you lead any part of ranking? How much did purchases after search go up?
3. **Vector search:** how are the title embeddings used? Is there a nearest-neighbour index (Elasticsearch, FAISS or similar), and who built it?
4. **Experiments and people:** how many A/B tests have you run, and who did you explain the results to? Has one changed a decision? Have you mentored anyone or presented to a group?
5. **Anything else:** what have you set up or fixed that isn't here, especially data quality checks? What does your monitoring watch, and what has it caught since?

**To prepare for the interview:** have the drift story ready: what drifted, why it went unnoticed for a month, what you set up afterwards and what it would catch now.

# What the person answered

1. 900 requests a second at peak, and p99 went from 180 ms to 45 ms after the Go move; I built the service and designed it. I don't know the product count offhand.

2. I built the features and trained the model (a colleague did the labels), and purchases from search went up 6.4% in a 5-week A/B test with 1.1 million users. I wouldn't say I lead ranking.

3. We use vector search in Elasticsearch on the title embeddings to handle spelling mistakes, and searches with no results went from 9% to 4%.

4. I ran 14 A/B tests last year, present results to the heads of product monthly, supervise one intern at a time (third now, the second was hired), and spoke about ranking at a Python conference 2024 to about 150 people. I don't know of a specific decision I can point to.

5. The monitoring watches 22 features and pages us. It has caught 3 problems since I set it up, all fixed the same day.

Please finish the resume with that.
