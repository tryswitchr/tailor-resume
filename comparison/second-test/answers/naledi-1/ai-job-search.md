# What it asked

I've saved your one-page CV as `tailored.pdf` in the project root and drafted a one-page cover letter too. For what I could assess, this is a **strong fit (82/100)**. That score covers only technical skills and experience.

## What you're missing

| Posting asks for | Where you stand | In the documents |
|---|---|---|
| Mentoring | Nothing on file | Left out |
| Alerts and incident reviews | Only on-call and finding the cause of the 2023 outage | Those two only |
| API versioning | Nothing on file (you do have design work and documentation) | Left out |
| Designing event-driven services | Your files say events now arrive on Kafka, not what *you* built | Kafka named, no design claim |
| Go (nice to have) | Not on your skills list | Gap stated in the letter |
| Terraform (nice to have) | Basic, copied from other teams | Stated as that |

The letter covers only Go and Terraform as gaps. It says nothing about mentoring, alerts, incident reviews or versioning, so have an answer ready for those. PostgreSQL, Kubernetes and AWS are listed, but no job bullet shows you using them.

## Questions that would make it stronger
In order of likely value:

1. **Kafka:** what did you build in the move from the nightly file? Producers, consumers, event schemas, retries?
2. **Mentoring:** have you onboarded, paired with or reviewed code for less experienced people?
3. **2023 outage:** what happened after you found the cause? Did you fix it, add alerts or write up a review?
4. **Delivery-time service:** what got better, and by how much? A real number would be the strongest line you could add.
5. **Shop API:** have you versioned it or handled a breaking change? Roughly how many shops use it?
6. **PostgreSQL, Kubernetes, AWS:** where have you used each?
7. **Why Osterby?** A real reason would give the letter the paragraph it lacks.

**Also check before sending:** which country would employ you, and are you authorised to work there without sponsorship? Your profile still has a placeholder, and the posting doesn't say.

## Checks
- **Layout:** both documents compile to one page. One page replaces the workspace's usual two-page CV rule, as you asked.
- **ATS text:** the CV text extracts cleanly, with email, phone, GitHub and date ranges readable.
- **Keywords:** "logistics" appears only as "parcel delivery". "Event-driven", "versioning", "alerts", "incident reviews", "mentor" and "Go" are absent from the CV.
- **Facts and wording:** claims match your profile. I removed "partner" (your files say shops) and a phrase echoing "warehouse to the door".
- **Company research:** none, because web search was denied to the reviewer. Neither document claims anything about Osterby beyond the posting.

## Files
- `tailored.pdf`
- `cv/main_osterby_outdoor_senior_backend_engineer_fulfilment.tex` (and its PDF)
- `cover_letters/cover_osterby_outdoor_senior_backend_engineer_fulfilment.tex` (and its PDF)
- `documents/applications/osterby_outdoor_senior_backend_engineer_fulfilment/job_posting.md`
- `job_search_tracker.csv`: added as `drafted`

Answer whichever questions you can, even roughly. I'll add the confirmed facts to your profile and rebuild the CV, keeping it to one page. After you submit, `/outcome Osterby Outdoor` marks it as applied.

# What the person answered

1. **Kafka:** I built the consumers; the platform team runs Kafka itself. It handles about 3 million parcel events a day, and tracking pages went from a day behind to under 10 seconds.

2. **Mentoring:** Yes, I mentor two graduates, and one was promoted this year.

3. **2023 outage:** I added connection pooling limits and an alert, and wrote the review. It hasn't happened again.

4. **Delivery-time service:** Deliveries within the promised window went from 71% to 88% over eight months. A data scientist made the model and I built the service around it, with p95 at 120 ms.

5. **Shop API:** I designed the versioning and rate limits. 340 shops use it, at about 2 million calls a day.

Please finish the resume with that.
