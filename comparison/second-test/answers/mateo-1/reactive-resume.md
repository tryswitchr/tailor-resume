# What it asked

I saved the tailored copy as `tailored.pdf`. It's one A4 page, its source is `tailored.html`, and your originals are unchanged. I used the standard depth; say "quick" or "deep" to change it.

| Requirement | Weight | Where you stand |
|---|---|---|
| Remote in Europe; 5+ years of iOS | Knockout | Met (Valencia; iOS since 2018) |
| Fluent working English | Knockout | **Unclear**: your resume says B2 |
| SwiftUI in production | 3 | Covered, assuming the rewritten screens have shipped |
| Offline storage and sync | 3 | Covered |
| Stability and performance on older devices | 3 | Covered for crashes; nothing on performance, no numbers |
| Set the standard for accessibility | 3 | Partial: you do VoiceOver work, but nothing shows you set a standard |
| Features from design to release | 2 | Partial: releases are clear, design isn't |
| Good testing habits | 2 | **Not shown**: XCTest is only in your skills list |
| Automated releases | 2 | **Not shown**: Fastlane is listed, but not what it automates |
| Review code, help the team grow | 2 | **Not shown** |
| Plus: watchOS / HealthKit / regulated software | 1 each | watchOS yes; the other two no |

About 70% of the weighted must-haves are covered, so this is a **reasonable stretch** (my own rough scale, not an employer's score). The answers below could move it a lot.

**What changed**
- **Headline:** now "iOS Developer · SwiftUI, offline sync and accessibility". I didn't add "Senior", since that isn't your title.
- **Profile:** rewritten to lead with offline sync, stability, releases and accessibility.
- **Bullets:** reordered to match the posting. The crash bullet now mentions stability on older devices.
- **Subscription screen bullet:** removed from this copy as the least relevant.
- **Skills:** added watchOS, offline sync and VoiceOver, all backed by your experience.

**Questions, most important first**
1. **English:** do you use it at work, for example in meetings, code review or written specs? Is B2 still accurate?
2. **Testing and releases:** what do you test with XCTest? What does Fastlane do automatically, and what's still manual?
3. **Team:** do you review pull requests? Did you help the third developer get started, or introduce any practice the team kept?
4. **Accessibility:** what have you done beyond VoiceOver labels, such as Dynamic Type, contrast or a checklist others follow? What did the blind user write, and what happened next?
5. **Offline sync and crashes:** how do you make sure nothing a user entered gets lost (local storage, retries, conflicts)? Do you have crash rates from before and after, even roughly?

Rough answers are fine. If you've also used HealthKit or worked on regulated software, even in a side or freelance project, tell me.

**Before sending:** check that you could talk for two minutes about each bullet, especially the crash fix and the sync.

# What the person answered

1. B2 is still accurate. I wouldn't claim more than that.
2. XCTest covers the lesson engine, about 75%, with almost nothing on screens. Fastlane automates the releases, which took them from half a day to 20 minutes.
3. I onboarded the third developer and I interview iOS candidates.
4. I led the work that made all lesson types work with VoiceOver since 2023, tested with 5 blind users. A blind user did write to us.
5. I designed the sync with a backend developer, and conflicts are resolved by last write per exercise. Crash-free sessions went from 98.1% to 99.8% in about six months, mostly by fixing image memory problems I found with Instruments.

Please finish the resume with that.
