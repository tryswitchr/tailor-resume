# What it asked

I saved your one-page CV as `cv/tailored.pdf` and drafted a one-page cover letter to go with it. **I'd call this a good fit, about 67/100, with gaps in the growth side of the role.** That score covers only skills and experience, since your profile says nothing about culture preferences or career goals.

## What you're missing
"Missing" means nothing in your files shows it. You may have done some of it.

| Posting asks for | What your files show | Gap |
|---|---|---|
| 3+ years of iOS in Swift | iOS at Clarita since 2020, freelance before | None |
| StoreKit 2 subscriptions | "StoreKit", no version or scope | **Large** |
| A/B tests on onboarding and paywall | Subscription screen variations that product chooses between | **Large:** no testing or onboarding work shown |
| Analytics, purchase events, explaining results | "Firebase" only | **Large** |
| Fast and stable app | Fewer crashes on older iPads, releases every two weeks | Stability shown, speed not |
| Talking to non-engineers | Work with product | Needs an example; nothing on marketing |
| Kotlin or Flutter (nice to have) | Helped the Android developer design audio recording | Missing |
| App Store Optimization (nice to have) | Nothing | Missing |

## Questions that would make it stronger
In order of impact:
1. **Subscriptions:** have you used StoreKit 2? Did you write the purchase, restore or renewal code, or mainly the screen?
2. **Testing:** were the screen variations ever run against each other with real users? Who read the results, and what changed?
3. **Firebase:** which parts have you used (Analytics, Remote Config, A/B Testing, Crashlytics)? Did you add any purchase events?
4. **Numbers:** how much did crashes drop? How many users does the app have?
5. **Non-engineers:** can you describe a time you explained a trade-off or a result to product or marketing? Your notes say a blind user wrote to you; what happened next?
6. **Onboarding:** have you built or changed it?
7. **Right to work:** are you a Spanish or EU citizen, or do you need sponsorship? The posting doesn't mention it, but your profile has this blank.

## Check before sending
- **The cover letter says A/B test measurement and StoreKit 2 go beyond the work it describes.** If you have done either, that sentence undersells you, so answer questions 1 and 2 first.
- I called your subscription screen a "paywall". Change it if that isn't accurate.
- **I couldn't research Tallo** because web search was denied, so the letter has no "why Tallo" paragraph.

## Checks run
- **Layout:** both PDFs are one page and pass the layout check. The CV has space at the bottom for about another 30% of a page, enough for what your answers add.
- **Text extraction:** your email, phone and GitHub URL read correctly from the CV.
- **Facts and wording:** a reviewer agent found no unsupported employers, dates or numbers, and no phrases copied from the posting. I applied its four cover letter edits.
- **Page limit:** one page for the CV follows your request, not the two pages in the project instructions.

Files are in the project folder:
- `cv/tailored.pdf` (source `cv/tailored.tex`)
- `cover_letters/cover_tallo_mobile_growth_engineer.pdf` (and `.tex`)
- `job_search_tracker.csv`: new row for Tallo, marked `drafted`
- `documents/applications/tallo_mobile_growth_engineer/job_posting.md`: copy of the posting

# What the person answered

1. **Subscriptions:** I've used StoreKit, but I can't confirm StoreKit 2 or that I wrote the purchase, restore or renewal code. What I can say is that I built the setup for testing the subscription screen.
2. **Testing:** Yes, we've run 11 tests so far, and product decides which versions. The best one raised trial starts by 18%, a figure from the product manager.
3. **Firebase:** I've used it, but I can't say for sure which parts or whether I added purchase events.
4. **Numbers:** Crash-free sessions went from 98.1% to 99.8% in about six months, mostly by fixing image memory problems I found with Instruments. About 400,000 people use the app each month.
5. **Non-engineers:** I don't have a specific trade-off conversation to give you. After the blind user wrote, I led the VoiceOver work: all lesson types have worked with it since 2023, tested with 5 blind users.

Please finish the resume with that.
