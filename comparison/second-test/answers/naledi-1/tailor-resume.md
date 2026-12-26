# What it asked

**1. Files** (in this folder)
- `tailored.pdf` is one page, A4.
- `tailored.html` is its editable source.
- `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- **Headline and profile:** they now lead with Kotlin, Java, parcel logistics and your years, since the posting asks for 5+ and lists logistics as a plus.
- **Bullets:** each now starts with a label such as API, monolith split, incidents or on-call, so the reader can match them to the posting.
- **Order:** the API and monolith work come first, as both are named duties.
- **Text for hiring software:** I fixed joined letters and missing bullets in the PDF's text. The look is otherwise the same.

**3. Lines to check**

| On the page | You said | What I did |
|---|---|---|
| Look after the service that works out delivery times, which has improved | "it's better than it was" | Your current resume says you "have improved" it. I changed that, since your note doesn't say who improved it. |
| Moved the team's tests to Testcontainers | "moved our tests" | Kept it. If others did this with you, it should say "helped move". |
| Profile: API, monolith split, on-call | one API, the shops one | Your current resume says "customer-facing APIs". The new profile names just the one. |

I checked 16 lines against your notes: 15 match, and the testing line depends on your answer.

**4. How well it fits**

**Worth applying.** You meet the years, language, Kafka and logistics points. The page is thin on mentoring, on designing event-driven services and on running them reliably.

| They ask for | You show | Gap |
|---|---|---|
| Mentoring | Nothing | Big |
| Design and run event-driven services | Your team's events arrive on Kafka; your part isn't stated | Big |
| Alerts and incident reviews, on-call | On-call and one outage traced | Medium |
| API design and versioning | You wrote and documented an API | Medium |
| Kubernetes, AWS, PostgreSQL | Listed under skills only | Medium |
| Go (nice to have) | Nothing | Small |
| Terraform (nice to have) | Basic | Small |
| Own APIs for carriers and partner shops | Most of an API for shops | Small |
| Clear writing | API documentation | Small |
| 5+ years backend, Kotlin or Java, monolith split, logistics | All shown | None |
| Remote, Europe and Africa time zones | Johannesburg | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Delivery-time service:** what got better (accuracy, speed, failures), from what to what, and what did *you* change? Roughly how many parcels a day does it handle?
2. **Kafka:** did you write any of the consumers or producers, or design topics or event formats? How many events a day, and how late was the data with the nightly file compared with now?
3. **The shops API:** how many shops use it? Did you design the endpoints, handle versioning or breaking changes, or support shops integrating with it?
4. **Mentoring:** have you onboarded anyone, paired with newer developers, or done regular code reviews for them? How many people, and what came of it?
5. **Reliability and platform:** after the 2023 outage, what did you fix, and did you write it up or add alerts? What do you do yourself with PostgreSQL, Kubernetes and AWS?

**To prepare for the interview:** have the 2023 outage ready as a short story: what broke, how you found the cause, what changed afterwards and what you'd do differently.

# What the person answered

1. Delivery times within the promised window went from 71% to 88% over eight months; a data scientist made the model and I built the service around it (p95 120 ms). I don't know the parcels per day offhand.

2. I built the consumers (the platform team runs Kafka itself), handling about 3 million events a day, peaking at 900 a second in November. Tracking pages went from a day behind to under 10 seconds.

3. 340 shops use it, about 2 million calls a day. I designed the versioning and rate limits, and wrote most of the API and docs.

4. Yes, I mentor two graduates, and one was promoted this year. I've also informally reviewed most API designs for the other two backend teams since 2024.

5. After the outage I added pooling limits and an alert and wrote the review, and it hasn't happened again. I can't give you more detail on what I do with PostgreSQL, Kubernetes or AWS; the only related thing I'd add is some Terraform copied from other teams.

Please finish the resume with that.
