# What it asked

I saved your tailored resume as `tailored.pdf`, and it fits on one A4 page. I edited a copy, `tailored.html`; your `resume.html` and `resume.pdf` are unchanged.

**What changed**
- **Summary:** it now leads with production search ranking, A/B tests, monitoring and serving.
- **Experience:** I described the ranking service as "model serving", moved A/B tests and monitoring higher, and cut the Friday paper-reading bullet.
- **Skills:** search and ML now come first, and there's a "Serving and MLOps" line.

**What you're missing**

| The job asks for | Where you stand |
|---|---|
| Own ranking (Senior role) | The resume says you "work on" ranking in a team of four. This is probably the biggest gap unless you led part of it. |
| Low-latency serving | You show a Go speed-up but no latency or traffic figures. |
| 12 million products | No sense of the scale you work at. |
| A compiled language | Go is listed as "basic". |
| Explaining results to the business | A/B tests with the product team only partly show this. |
| Improving data quality | Nothing yet. Drift monitoring covers only the monitoring half. |
| Vector search, mentoring, talks (nice to have) | Nothing yet. Embeddings alone don't show vector search. |

You do meet the 4+ years of ML in production, search, Python and MLOps.

**Questions, most useful first**
1. Which parts of the ranking work did you decide or lead yourself, such as the new model, its features or the rollout?
2. How much did purchases after search go up in the A/B test? Is that figure OK to share?
3. How many products, searches or requests per second do you handle?
4. What was the latency before and after the Go change? Did you write that Go code yourself?
5. How are the title embeddings used? Do you search by nearest neighbour, for example with Elasticsearch vectors or FAISS?
6. Have you mentored or onboarded anyone, or given a talk, even an internal one?
7. Have you fixed bad or missing data in training or the product catalogue?
8. Have you presented test results that changed a business decision?

**Before you send it**
- **Location:** check that "remote, Europe" includes someone based in Istanbul. If you know it does, or you have EU work rights, say so on the resume.
- **Drift story:** I left out that it went unnoticed for a month. It's a good interview story about why you added monitoring.
- **Master's:** I left out the unfinished one, as your current resume does.

Short, rough answers are fine, and I'll turn them into bullets.

# What the person answered

1. I built the features and trained the new ranking model, and a colleague did the labels.
2. Purchases from search went up 6.4% in a 5-week A/B test with 1.1 million users. I don't know yet if that's OK to share.
3. It's 900 ranking requests a second at peak. I don't have a product count to give you.
4. p99 went from 180 ms to 45 ms after the Go change. I designed the service and moved that part to Go myself.
5. We use them for vector search in Elasticsearch to handle spelling mistakes. Searches with no results went from 9% to 4%.

Please finish the resume with that.
