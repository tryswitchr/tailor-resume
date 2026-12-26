# What it asked

I saved **`tailored.pdf`** (one A4 page, checked), with its source in `tailored.html`. Your original files are unchanged. I used the Standard depth; say "quick" or "deep" to change it.

## How you match

| # | The job asks for | Weight (3 = most) | Your evidence | Verdict |
|---|---|---|---|---|
| 1 | Design and run event-driven services, Kotlin or Java | 3 | Kotlin at Pakka; events arrive on Kafka | **Not shown:** your own part is unclear |
| 2 | Own APIs that partners build on | 3 | Parcel API for shops | Strong |
| 3 | 5+ years backend, Kafka, PostgreSQL | 3 | 5½ years at Pakka, plus Mbali | Years met; Kafka and PostgreSQL thin |
| 4 | Alerts, incident reviews, on-call | 3 | On-call, 2023 outage | Partial |
| 5 | Kubernetes and AWS | 2 | Skills list only | **No evidence in your experience** |
| 6 | API design, versioning, documentation | 2 | Documentation | Design and versioning not shown |
| 7 | Split a monolith | 2 | Tracking part | Covered |
| 8 | Mentor engineers | 2 | Nothing | **Missing** |
| 9 | Clear writing | 1 | API documentation | Covered |

**Nice to have:** you have logistics and basic Terraform, but no Go.

**Coverage:** about 67% of the weighted must-haves, which I'd call a reasonable stretch. Johannesburg fits their time zones. This rating is my own rule of thumb, not an employer's score.

## What changed
- **Headline:** now "Backend Engineer · Kotlin and Java · Parcel delivery". I didn't add "Senior", since it isn't your title.
- **Profile:** rewritten to lead with the shop API, the delivery-time service and on-call.
- **Bullets:** the outage and on-call moved above the monolith split. The outage now starts "Traced…".
- **Skills:** Kafka, PostgreSQL, Kubernetes and AWS moved forward.

## Questions that would make it stronger
Rough answers are fine, and so is "I didn't".

1. **Kafka:** did you write any of the producers or consumers, or design the events? Roughly how many events a day?
2. **APIs and delivery times:** how many shops or requests does the API serve? Did you design or version it? What got better in the delivery-time service, and by how much?
3. **The 2023 outage:** did you also fix it, add alerts or write up the incident review?
4. **Mentoring:** have you onboarded anyone, paired with a junior or regularly reviewed someone's code?
5. **Kubernetes, AWS, PostgreSQL:** what have you done with each yourself, such as deploying, debugging, changing schemas or tuning queries?

Questions 1 and 5 matter most. A page has room for a few more good lines.

**Before sending:** check that you could talk for two minutes about each line, especially "have improved" the delivery-time service. Also paste the PDF's text into a plain editor to check the reading order.

# What the person answered

1. **Kafka:** I built the consumers; the platform team runs Kafka itself. It's about 3 million parcel events a day, peaking at 900 a second in November.

2. **APIs and delivery times:** 340 shops use the API, about 2 million calls a day, and I designed the versioning and rate limits. Deliveries within the promised window went from 71% to 88% over eight months; a data scientist made the model and I built the service round it.

3. **Outage:** Yes, I added pooling limits and an alert and wrote the review. It hasn't happened again.

4. **Mentoring:** I mentor two graduates, and one was promoted this year.

5. **Kubernetes, AWS, PostgreSQL:** I use them, but I don't have specific examples to give you of what I've done with each.

Please finish the resume with that.
