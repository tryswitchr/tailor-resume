# What it asked

I saved the tailored resume as `tailored.pdf`. It's one A4 page, and I checked the rendered output. The editable copy is `tailored.html`, and your original files are unchanged.

**What changed**
- The headline now says "Search and Ranking", and the summary leads with your production ranking work.
- I reordered the bullets to follow the job's priorities: ranking, serving, experiments, then monitoring.
- I regrouped the skills to put search and MLOps up front.
- I cut the Friday paper reading, which doesn't show mentoring or speaking.

I only used what's in your resume and notes.

**What you're missing**

| Job asks for | Where you stand |
|---|---|
| 4+ years of ML in production | **Met**: about 4 years 10 months |
| Search or recommendations, Python | **Met** |
| A compiled language | **Weak**: Go is listed as basic |
| Low-latency serving | **Partial**: you built the service, but there are no latency or traffic figures |
| Owning ranking | **Not shown**: it reads as being one of a team of four |
| Experiments explained to the business | **Partial**: A/B tests are there, explaining results isn't |
| Monitoring and data quality | **Partial**: nothing on data quality |
| Vector search (plus) | **Not shown**: embeddings alone don't show it |
| Mentoring, talks (plus) | **Missing** |
| Scale (12 million products) | **Not shown**: no catalogue size for Pazarım |

**Questions, most useful first**
1. **Ranking model:** what did you personally do (features, training, evaluation, rollout)? What did it replace?
2. **Result:** how much did purchases after search go up, and was that measured in an A/B test? A rough figure is fine if you can defend it and are allowed to share it.
3. **Serving:** what are the requests per second and p95 latency, and how much did the move to Go improve it?
4. **Scale:** how many products and daily searches does Pazarım have?
5. **Embeddings:** did you train or build them? Are they used for nearest-neighbour retrieval, in Elasticsearch or something else?
6. **Monitoring and data:** what does your monitoring track, has it caught anything since, and do you run any data quality checks?
7. **Business:** has an experiment result of yours changed a product decision?
8. **Extras:** have you onboarded or mentored anyone, given any talk (internal counts), or got anything on GitHub worth pointing to?

Also check that Hollis Home can hire someone based in Istanbul. The ad says "remote, Europe", which some companies limit to particular countries.

Answer whichever you can, in rough notes, and I'll work them into the bullets and keep it to one page.

# What the person answered

1. I built the features and trained the model, and a colleague did the labels. I'd leave what it replaced out, as I don't have that detail here.
2. Purchases from search went up 6.4% in a 5-week A/B test with 1.1 million users.
3. Peak is 900 requests a second, and moving part of the service to Go took p99 from 180 ms to 45. I don't have a p95 figure.
4. I don't know the product count or daily searches offhand.
5. They're embeddings of product titles, used for vector search in Elasticsearch to help with spelling mistakes. I can't say from my notes whether I trained them myself.

Please finish the resume with that.
