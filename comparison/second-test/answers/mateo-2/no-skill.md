# What it asked

I saved your tailored resume as `tailored.pdf`. It's one A4 page, and I checked the rendered output. I edited a copy (`tailored.html`), so your originals are unchanged.

**What changed**
- The subscription screen work now comes first, followed by stability and releases.
- The profile is rewritten around this role.
- StoreKit and Firebase now lead the skills list.
- I cut the line about the team growing from two to three developers.

**What you're missing**

| JD asks for | What your resume shows |
|---|---|
| A/B tests on onboarding and paywall | Subscription screen variations only. Nothing on onboarding, or on whether these were real A/B tests. |
| StoreKit 2 | "StoreKit", with no version and no description of what you did with it. |
| Purchase events | Nothing. |
| Measuring and explaining results | Nothing. This looks like the biggest gap. |
| Firebase for experiments and analytics | Firebase is listed, but not what you used it for. |
| Talking to non-engineers | Working with product on the subscription screen. |
| 3+ years of Swift | Covered. |
| Kotlin or Flutter, App Store Optimization (nice to have) | Nothing. Helping the Android developer doesn't count as Kotlin. |

**Questions that could make it stronger**

Rough answers are fine, in English or Spanish. The first three matter most.
1. **Subscriptions:** did you write the purchase code (buying, restoring, renewals, receipt or entitlement checks)? Was it StoreKit 2, the original StoreKit, or a service like RevenueCat?
2. **Experiments:** how were the screen versions shown to users? Firebase Remote Config or A/B Testing, or just one version per release? Did you add the events, or see the results?
3. **Results:** did any version change trial starts or conversion? Have you ever explained a result to product?
4. **Crashes:** did you fix them yourself, and what was the cause? Do you have before and after figures, such as the crash-free rate from Crashlytics?
5. **Onboarding:** have you built or changed any onboarding screens?
6. **Scale:** roughly how many users or downloads does Clarita have?
7. **Extras:** any Kotlin or Flutter, even on a side project? Have you worked on App Store screenshots, keywords or descriptions?
8. **Remote work:** are you applying as remote from Valencia, or would you move to Barcelona? I can state it at the top.

**Please check:** "iOS developer in Swift since 2018" assumes your freelance apps were written in Swift. If some weren't, tell me and I'll change it.

# What the person answered

1. I built the test setup for the subscription screen, but I can't confirm from my notes whether I wrote the purchase code or which StoreKit version it uses. Leave that out for now.

2. I built the test setup and we've run 11 tests so far. I don't have details here on how versions were shown, what events were added or who read the results.

3. Yes, the best one raised trial starts by 18%, a figure that came from the product manager. I don't know of an example of me explaining a result that I can give you.

4. Yes, I fixed them: it was mostly memory and images, which I found with Instruments. Crash-free sessions went from 98.1% to 99.8% in about six months.

5. I don't have any onboarding work to point to, so don't add it.

Please finish the resume with that.
