# What it asked

I saved your tailored resume as `tailored.pdf`. It's one A4 page, and I checked the rendered layout. I edited a copy of the source, `tailored.html`, so your originals are unchanged.

**What changed**
- The profile and experience bullets now lead with test reliability, the outage and on-call, which are closest to this platform role.
- Infrastructure is now the first skills line.
- The profile says "over eight years in software", counted from February 2018.

I added no new claims, and Terraform still says "basic".

**What you're missing**

| The job asks for | Where you stand |
|---|---|
| Terraform in production | **The biggest gap.** Your notes say "some, copied from other teams". |
| CI/CD and faster builds | **Nothing in your notes or resume.** This is a requirement. |
| Running Kubernetes clusters | Listed as a skill, with no example of using it. |
| Observability | Nothing. |
| Leading incident reviews | You found an outage's cause, but nothing says you led or wrote a review. |
| Developer tools and guides | Partly covered by Testcontainers. Your API docs were for shops, which is related but not the same. |
| Go, Java or Kotlin | Met. |
| Payments, PCI DSS (pluses) | Nothing. |
| Kafka operations (plus) | You use Kafka, but nothing shows you operating it. |

The role is also **hybrid in Cape Town** and your resume says Johannesburg. Would you move? If so, I'd add "relocating to Cape Town", because a recruiter may otherwise screen you out.

**Questions that would make it stronger**

Rough answers are fine, and "no" is useful too. The first three matter most.

1. **CI/CD:** Have you changed a pipeline, sped up a build or fixed a release step? What was it, and how long did it take before and after?
2. **Terraform:** Did what you copied and adapted run in production? What did it create, and did you apply or maintain it?
3. **Kubernetes:** Do you deploy your own services, edit manifests or Helm charts, or debug pods?
4. **Testcontainers:** How often did tests fail before and after? Was it your idea, and did other teams adopt it?
5. **2023 outage:** How did you find the cause, what was fixed afterwards, and did you write the review?
6. **Monitoring:** Have you added metrics, dashboards or alerts, for example while on call?
7. **Delivery-time service:** What does "better than it was" mean? Faster, more accurate, fewer failures?
8. **Helping other developers:** Have you written a script, template or guide that teammates use?
9. **Scale:** Roughly how many shops use the API, or how many parcel events arrive a day?

# What the person answered

1. **CI/CD:** Our build went from 25 minutes to 9. I don't have details of any pipeline or release step changes to give you.

2. **Terraform:** I have a bit, copied from other teams. I can't say more than that about what ran in production or what I maintained.

3. **Kubernetes:** I have it as a skill, but I don't have a specific example to give you.

4. **Testcontainers:** We moved our tests to it, and flaky builds went from about 1 in 6 to 1 in 50. I can't say whose idea it was or whether other teams adopted it.

5. **2023 outage:** The database ran out of connections and I found it, though I don't have the details of how. I added pooling limits and an alert, wrote the review, and it hasn't happened again.

Please finish the resume with that.
