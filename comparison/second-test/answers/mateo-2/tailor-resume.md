# What it asked

**1. Files** (in this folder)
- `tailored.pdf`: one A4 page.
- `tailored.html`: the editable source.
- `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- The subscription screen work now leads the profile and experience, since the job is mostly paywall work.
- Bullets mostly open with a topic word (Releases, Stability, Accessibility), so a reader can find things quickly.
- The headline adds Swift and SwiftUI, and Firebase now comes first on its skills line.

**3. Lines to check**

| On the page | You said | What I did |
|---|---|---|
| The app used to crash a lot on older iPads and is now much better | "much better now" | Your current resume says "Greatly reduced", but your notes don't say who fixed it. Changed it; question 3 can restore your credit. |
| Try different versions on the iOS team; product decides | "we try different versions of it" | Your current resume says "Build variations", which reads as yours alone. I didn't call it A/B testing either. |
| Freelance iOS Developer | "apps for a gym chain and a wine shop" | Kept the title. Confirm those were iOS apps. |

Checked 21 lines against your notes: 20 match, and the freelance title needs your confirmation.

**4. How well it fits**

Worth applying: your iOS experience is well over the bar and remote in Spain covers Valencia. The growth side is the weak part, and it's the core of this job.

| They ask for | You show | Gap |
|---|---|---|
| Experiments and analytics; measure and explain results | Trying screen versions; Firebase listed with no use described | Big |
| StoreKit 2 subscriptions and purchase events | StoreKit and a subscription screen; no version or events | Big |
| Kotlin or Flutter (nice to have) | Helped design an Android feature; neither language | Missing |
| App Store Optimization (nice to have) | Nothing | Missing |
| Talking to non-engineers | Product decides on screen versions | Thinly shown |
| Keep the app fast and stable | Crashes much better, releases | No figure, and your part in the fix is unclear |
| 3+ years of Swift | Over six years at Clarita | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Paywall tests:** how do you run the different versions (Firebase A/B Testing, Remote Config, something else)? What did you build, roughly how many versions have you shipped, and did any change conversion?
2. **StoreKit:** is it StoreKit 2? Did you write the purchase, restore or renewal code, or the purchase events? Where do those events go?
3. **Crashes:** what did you personally fix, and do you have a before and after, such as the crash-free rate in Crashlytics or Xcode?
4. **Results and people:** do you look at experiment numbers and explain them to product or marketing? How often, and has anything been decided from what you showed?
5. **Anything left out:** have you touched the App Store listing (screenshots, keywords), onboarding, Flutter or Kotlin? Is there anything else you set up or get asked to do?

For the interview, prepare to walk through one subscription screen experiment from start to finish: what varied, what was measured, who decided and what your part was.

# What the person answered

1. I built the test setup and we've run 11 tests so far; the best one raised trial starts by 18%, according to our product manager. Which tool it runs on isn't something I can tell you from what I've got here.

2. I've used StoreKit, but I don't know about StoreKit 2 specifically, or enough to claim the purchase, restore, renewal or event code.

3. It was mostly memory and images; I found it with Instruments and fixed it. Crash-free sessions went from 98.1% to 99.8% in about six months.

4. Product decides which version we go with. I don't know of an example where I presented results and something was decided from them.

5. No Flutter, App Store listing or onboarding work that I can point to, and no Kotlin beyond reading it. I did automate releases with Fastlane (half a day down to 20 minutes), and I interview iOS candidates.

Please finish the resume with that.
