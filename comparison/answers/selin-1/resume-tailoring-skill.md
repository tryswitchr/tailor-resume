# What it asked

I saved your tailored resume as `tailored.pdf`. It's one A4 page, and I edited a copy (`tailored.html`), so your originals are untouched.

**What changed:** the headline and summary now lead with search ranking and your four-plus years of ML work. I moved A/B testing and monitoring higher, dropped the Friday paper reading and regrouped the skills around the job ad. I added no new achievements or numbers.

**What you're missing**

| Job ad asks for | Where you stand |
|---|---|
| Own ranking (senior role) | **Weak.** "Work on search ranking in a team of four" doesn't show what you decided or led. |
| 12 million products, low latency | **Not shown.** There's no catalogue size, traffic or response time. |
| Explain results to the business | **Weak.** A/B tests with the product team are there, but no result or decision. |
| Data quality | **Missing.** Monitoring is covered, data checks aren't. |
| A compiled language | **Weak.** Go is listed as basic. |
| Recommendations | Missing, but the ad says "search or recommendations", so search covers it. |
| Vector search (plus) | **Not shown.** I didn't count your title embeddings as vector search. |
| Mentoring, talks (plus) | Nothing documented. |

4+ years with ML in production, search, Python and MLOps are covered.

**Questions, most useful first.** Rough answers are fine, but only give numbers you could defend in an interview.

1. **Ranking model:** which parts did *you* do (features, training, evaluation, rollout)? Did you lead any of it?
2. **Its effect:** how much did purchases after search go up in the A/B test?
3. **Scale and speed:** how many products and requests per second? What was the response time before and after the Go rewrite?
4. **Go:** how much have you written, and do you still maintain that part?
5. **Monitoring and data:** what does it check, and has it caught anything since? Have you fixed bad input data or added checks?
6. **Embeddings:** did you train them? Are they used for nearest-neighbour retrieval, in Elasticsearch or elsewhere?
7. **Business:** has a test result you explained changed a decision, such as not shipping something?
8. **Mentoring and talks:** have you onboarded anyone, reviewed a junior's work or presented anywhere, including inside the company?
9. **GitHub:** is there anything there worth pointing to?

**Before you apply:** the job is "remote, Europe" and you're in Istanbul, so check that they hire from Turkey.

I worked only from the job ad and your files and didn't research Hollis Home. Once you answer, I'll rewrite the weak bullets; questions 1–3 will likely make the biggest difference.

# What the person answered

1. I built the features and trained it, and a colleague did the labels.

2. Purchases from search went up 6.4% in the A/B test, which ran for 5 weeks with 1.1 million users.

3. It handles 900 requests a second at peak, and p99 went from 180 ms to 45 ms after the Go move. I don't have a product count for you.

4. Only a bit of Go: I moved one slow part of the service to it. I can't say more than that on how much I've written or maintain.

5. It watches 22 features and pages us. It's caught 3 problems since I set it up, all fixed the same day.

Please finish the resume with that.
