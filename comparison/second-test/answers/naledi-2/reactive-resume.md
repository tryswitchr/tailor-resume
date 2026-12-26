# What it asked

I saved a one-page draft as `tailored.pdf`, with its source in `tailored.html`. Your originals are unchanged. I used the standard level of tailoring; say "quick" or "deep" to change that.

**Before you send it:** the job is hybrid in **Cape Town** and your resume says Johannesburg.

| Requirement | Type (weight, 3 = central) | What you have now | Status |
|---|---|---|---|
| Hybrid in Cape Town | Knockout | Johannesburg | **Ask** |
| 4+ years in software or infrastructure | Must (2) | Over 8 years in software | Covered |
| Terraform in production | Must (3) | "Basic", copied from other teams | **Not shown** |
| Kubernetes | Must (3) | In the skills list only | **Not shown** |
| CI/CD | Must (3) | Nothing | **Missing** |
| Improving developer workflows | Must (3) | Testcontainers move | Covered, no number |
| Go, Java or Kotlin | Must (2) | Kotlin and Java | Strong |
| Running clusters on AWS (from the duties) | My inference (2) | In the skills list only | **Not shown** |
| Observability and incident reviews (from the duties) | My inference (2) | Outage diagnosis, on-call | Partly covered |
| Payments, PCI DSS, Kafka operations | Nice to have | Kafka in use, but no operations work shown | **Missing** |

**Coverage:** about 45% of the weighted requirements, not counting the nice-to-haves. On the resume as it stands this is a **long shot**, though your answers could change that. The percentage is my own rough guide, not an employer's score.

**What changed**
- **Profile:** it now leads with your years, the test work, the outage and the API.
- **Pakka bullets:** testing, outage and on-call moved to the top. The wording is the same apart from "test flakiness".
- **Skills:** infrastructure is now listed first, and Terraform still says "basic".

**Questions, most important first**
1. Can you work hybrid in Cape Town? Are you moving, and by when?
2. What have you done with Terraform yourself? For example, did you adapt copied code, apply it to production or fix it when it broke?
3. What have you done with Kubernetes and AWS: deployed your own services, written manifests, debugged pods, or run a cluster?
4. Have you changed a CI pipeline, such as adding steps, speeding up builds or fixing failing runs? Which tool was it?
5. For the Testcontainers move and the 2023 outage: was the move your work or a team effort, and how much less flaky are the tests? After the outage, did you fix the cause, add monitoring or write up a review?

Rough numbers are fine, and so is "no". A real example for 2, 3 or 4 would help far more than any rewording.

Please also check that you could talk for two minutes about each Pakka bullet, since interviewers are likely to probe them.

Before sending, read the whole PDF, then select all and paste it into a text editor to check the reading order.

# What the person answered

1. I'm in Johannesburg, and I can't say yet whether I'd move or by when.
2. Only a bit of Terraform, copied from other teams. I don't have an example of adapting, applying or fixing it to give you.
3. I have Kubernetes and AWS on my skills list, but I don't have a specific example of deploying, debugging or running a cluster.
4. Our build went from 25 to 9 minutes and flaky builds dropped, but I can't point to specific CI pipeline changes I made or name the tool.
5. We moved to Testcontainers as a team, and flaky builds went from about 1 in 6 to 1 in 50. After the outage, which I diagnosed, I added pooling limits and an alert and wrote the review, and it hasn't happened again.

Please finish the resume with that.
