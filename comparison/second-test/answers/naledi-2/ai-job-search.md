# What it asked

Your one-page CV is saved as `tailored.pdf`. It's a **moderate fit, 48/100**: you have the programming language and the years, but little on record for the core platform work.

## What you're missing

| Kestrel asks for | What's on record | Status |
|---|---|---|
| CI/CD | nothing | **Missing** (hard requirement) |
| Terraform in production | basic, copied from other teams | **Weak** (hard requirement) |
| Kubernetes, AWS | listed as skills, no work example | **Weak** |
| Developer workflows, all teams | Testcontainers, your team only | Partial |
| Observability, incident reviews | found the cause of the 2023 outage; on call | Partial, nothing on monitoring or reviews |
| Tools and guides for developers | documentation for the shop-facing API | Partial |
| Go, Java or Kotlin; 4+ years | Kotlin and Java, since February 2018 | **Met** |
| Payments, PCI DSS, Kafka operations (pluses) | Kafka use only | Missing |

The fit score covers technical skills and experience only, because nothing on file describes your working style or career goals.

## Questions that would make it stronger
The first three matter most, and the CV has room for the answers.

1. **CI:** which system does your team use? Have you changed a pipeline, cut build times or fixed flaky builds?
2. **Terraform and Kubernetes:** what have you changed in production yourself?
3. **The 2023 outage:** after finding the cause, did you fix it, add alerts, or write up or run the review?
4. **Testcontainers:** how much less flaky or faster were the tests, and did other teams adopt it?
5. **Tools:** have you written any script, template or guide that other developers use?
6. **Kafka:** have you handled topics, consumer lag or upgrades?
7. **Why platform work, and why Kestrel?** The letter doesn't say yet.

## Check before sending
- **Cape Town:** would you move, or travel for the hybrid days? My scoring rules treat relocation as a deal-breaker unless you say otherwise. The letter only says you'd like to discuss it.
- **Work authorization:** are you a South African citizen or permanent resident? If not, what permit do you hold? I drafted without knowing.
- **Go, payments, PCI DSS:** the letter says you haven't worked with them, because nothing on file shows you have. Correct me if that's wrong.
- **Kestrel itself:** web search was denied, so nothing about the company is verified beyond the posting.

## What I did
- **CV:** it leads with test reliability and the outage, and labels Terraform "basic". CI/CD is left out until you answer question 1.
- **Cover letter:** the `/apply` workflow also produces one. It states the Terraform, Go and payments gaps, but says nothing about CI/CD yet.
- **Wording:** a review pass flagged one phrase copied from the posting ("card payments for small shops"), which I removed from the letter.
- **Checks:** both PDFs compile to one page, pass the layout check and look clean. The CV's text and contact details extract correctly for applicant tracking systems.

| Checklist | Result |
|---|---|
| Facts and contact details match your files | Pass, apart from the Go and payments statement to confirm |
| Company claims independently verified | **Fail**, search was denied |
| Targeted to the role, gaps acknowledged | Partial: CI/CD not addressed |
| CV and letter consistent, spelling and LaTeX clean | Pass |
| Page length | Pass (CV one page as you asked, not the usual two) |

## Files
- `tailored.pdf`
- `cv/main_kestrel_pay_platform_engineer.tex`
- `cover_letters/cover_kestrel_pay_platform_engineer.tex` and `.pdf`
- `documents/applications/kestrel_pay_platform_engineer/job_posting.md` (copy of the posting)
- `job_search_tracker.csv` (new, with this application marked `drafted`)

# What the person answered

1. I don't know that I can point to any pipeline changes beyond the tests, and I haven't noted which CI system we use. Moving to Testcontainers took flaky builds from about 1 in 6 to 1 in 50, and the build is now 9 minutes, down from 25.
2. I've done some Terraform, copied from other teams. I don't have a specific production change in Terraform or Kubernetes to point to.
3. Yes, I added connection pooling limits and an alert, and wrote the review. It hasn't happened again.
4. Flaky builds went from about 1 in 6 to 1 in 50, and build time from 25 to 9 minutes. I don't know of other teams adopting it.
5. I wrote most of the docs for the shop-facing API. I can't point to a script or template other developers use.

Please finish the resume with that.
