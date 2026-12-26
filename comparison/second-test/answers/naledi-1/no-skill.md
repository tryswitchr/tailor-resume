# What it asked

I saved your tailored resume as `tailored.pdf`: one A4 page, with the editable source in `tailored.html`. Your original files are unchanged.

**What changed**
- The profile now leads with your five-plus years in parcel delivery, Kotlin and the shop-facing API.
- I merged the on-call and 2023 outage points into one reliability bullet.
- Kafka, Kubernetes and AWS now come first in their skills lines.

It's a light edit, and I added no facts that weren't in your resume or notes. Your answers below are what would make it noticeably stronger.

**What you're missing**

| The job asks for | What your resume shows |
|---|---|
| Mentoring | Nothing |
| Alerts and incident reviews | Only on-call and finding one outage's cause |
| API versioning | Nothing (you do show the API and docs) |
| Designing event-driven services | Kafka is there, but not what *you* designed or built |
| Kubernetes, AWS, PostgreSQL | Listed as skills, with no example of use |
| Design leadership (implied by "Senior") | The monolith split followed the architect's plan |
| Go (nice to have) | Nothing |
| Terraform (nice to have) | Basic only |

You do meet the 5+ years, and you have the logistics experience they list as nice to have. Johannesburg also fits their time zones.

**Questions, most useful first**
1. **Kafka:** what did you do in the move from the nightly file? Did you write producers or consumers, or handle retries, duplicates or ordering? How much faster do shops see updates now?
2. **Delivery times:** you said it's "better than it was". Better how: more accurate, faster, fewer complaints? A rough before and after is fine if you can defend it.
3. **2023 outage:** did you also fix it? Did you add alerts, or write or present an incident review?
4. **Mentoring:** have you onboarded anyone, paired with a junior or done regular code review?
5. **API:** how many shops use it? Have you changed it without breaking them, for example with versions or deprecation notices?
6. **Kubernetes, AWS, PostgreSQL:** what have you done yourself, such as deployments, scaling, schema changes or slow queries?
7. **Writing:** besides the API docs, have you written design proposals or runbooks?

Short, rough answers are enough, and "no" is useful too. I'll work what you have into the bullets and keep it to one page.

# What the person answered

1. **Kafka:** I built the consumers; the platform team runs Kafka itself. It's about 3 million parcel events a day, and tracking pages went from a day behind to under 10 seconds.

2. **Delivery times:** Deliveries within the promised window went from 71% to 88% over eight months. A data scientist made the model and I built the service around it.

3. **2023 outage:** Yes, I added pooling limits and an alert, and wrote the review. It hasn't happened again.

4. **Mentoring:** I mentor two graduates, and one was promoted this year.

5. **API:** 340 shops use it, about 2 million calls a day. I designed the versioning and rate limits.

Please finish the resume with that.
