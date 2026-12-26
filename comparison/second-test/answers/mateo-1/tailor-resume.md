# What it asked

**1. Files**

`tailored.pdf` is one A4 page, and `tailored.html` beside it is the editable source. `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- The headline and summary now lead with SwiftUI, offline sync and accessibility, which the posting asks for.
- Bullets open with the posting's subjects (SwiftUI, offline, accessibility, older devices, releases), so each is easy to find.
- watchOS is now in Skills, since it's one of their pluses.
- I kept your title as iOS Developer. Nothing you've given me shows a senior title.

**3. Lines to check**

| On the page | You said | What I did |
|---|---|---|
| "used to crash a lot on old iPads and is much better now" | "much better now" | Your current resume says "Greatly reduced". I went back to your wording, which doesn't say who fixed it. |

I left off that the watch app is hardly used, and the blind user who wrote to you, because I don't know what they said. I checked the page against your notes and found no other line that says more than they do.

**4. How well it fits**

**Worth applying.** You meet the years and much of the product work, but the page shows little of the "senior" part.

| They ask for | You show | Gap |
|---|---|---|
| Review code, help the team grow | A team that grew from two to three | Big |
| Good testing habits | XCTest in Skills only | Big |
| Set the standard for accessibility | VoiceOver work | Medium |
| Stability and performance on older devices | Fewer crashes on old iPads; nothing on performance | Medium |
| Offline storage and sync | Lesson sync; Core Data in Skills | Small |
| Automated releases | Fortnightly releases; Fastlane in Skills | Small |
| Fluent working English | B2 | Small, but they may test it |
| HealthKit, regulated software (pluses) | Nothing | Optional |
| 5+ years of iOS, SwiftUI in production, watchOS | Over six years at Clarita, SwiftUI rewrite, watch app | None, if the new screens have shipped |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Crashes and sync:** what caused the old iPad crashes, what did *you* fix, and do you have a crash-free rate before and after? For the offline sync, what happens to someone's progress if the connection drops or two devices disagree, and roughly how many users rely on it?
2. **Testing and releases:** what do you test with XCTest, and what does Fastlane do automatically when you release? Does anything run on each pull request?
3. **Review and mentoring:** do you review the other developers' code? Did you help the third developer get started, or set any conventions the team follows?
4. **Accessibility:** what did the blind user write, and what did you change? Have you done Dynamic Type, contrast or larger touch targets, or got others to check for accessibility?
5. **SwiftUI and anything else:** are the rewritten screens live, and roughly how many are done? What else have you set up or fixed that people now come to you for?

**For the interview:** be ready to walk through your sync design, especially how it avoids losing what a user entered. The posting puts that in plain words, so expect them to dig into it.

# What the person answered

1. It was mostly memory, from images; I found it with Instruments and fixed it, and crash-free sessions went from 98.1% to 99.8% in about six months. For sync, the last write wins per exercise, and 35% of lessons are now done offline.

2. XCTest covers about 75% of the lesson engine, but the screens have almost none. Fastlane automates the releases, which went from half a day to 20 minutes.

3. I onboarded the third developer, and I interview iOS candidates. I can't tell you anything on code review or conventions.

4. I don't remember the wording well enough to quote it. I led the VoiceOver work: all lesson types have worked with it since 2023, tested with 5 blind users.

5. About 60% of screens are SwiftUI now. I also split the app into modules, which cut build time from 7 minutes to 4.

Please finish the resume with that.
