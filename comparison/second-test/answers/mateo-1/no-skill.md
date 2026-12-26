# What it asked

I saved the tailored resume as `tailored.pdf`. It's one A4 page, and your original files are unchanged (the editable copy is `tailored.html`).

**What changed**
- The profile now leads with what Morrow asks for: SwiftUI in production, offline sync, older devices and VoiceOver.
- I moved accessibility and crash work up, and the subscription screen and team size down.
- I added VoiceOver to Skills.

I used only what's in your resume and notes, so the gain is modest until you answer the questions below.

**What you're missing**

| Morrow asks for | Where you stand |
|---|---|
| 5+ years iOS, SwiftUI in production | Met |
| Offline storage and sync | Met, but nothing shows that entered data is never lost |
| Stability and performance on older devices | Crashes are covered, with no figures; nothing on performance |
| Setting the accessibility standard | Thin: "mainly VoiceOver" |
| Good testing habits | Only "XCTest" in Skills |
| Automated releases | You do releases and list Fastlane, but nothing says they're automated |
| Code review, helping the team grow | Nothing |
| Fluent working English | You list B2, which some employers read as short of fluent |
| Plus: HealthKit, regulated software | Nothing |
| Plus: watchOS | You have it |

**Questions, most useful first**
1. **Accessibility:** what did the blind user write, and what did you change? Have you done Dynamic Type, contrast, larger touch targets or accessibility audits? Morrow's users make this your biggest opportunity.
2. **Sync:** what happens if the app is killed or loses signal mid-sync, or two devices conflict? What did you store it in (Core Data?)?
3. **Crashes:** do you have before and after numbers from Firebase or Xcode, such as crash-free sessions? What was the cause, and how did you fix it?
4. **Testing and releases:** what do you test with XCTest? What does Fastlane do, and is there CI?
5. **Team:** do you review the other developers' code? Did you onboard or mentor the ones who joined?
6. **Ownership:** which feature did you take from design to release? Offline lessons might be the one.
7. **English:** do you use it at work, for example in meetings, reviews or written specs?
8. **Health and regulation:** any HealthKit work, even a side project? Any work under strict privacy or audit requirements?
9. **Freelance:** did any of the app fixes involve crashes, performance or accessibility?

Rough answers are fine, and estimates too if you tell me they're estimates. I'll turn them into bullets and keep it to one page.

# What the person answered

1. **Accessibility:** I don't remember the exact wording to give you, but I led the VoiceOver work, and all lesson types have worked with it since 2023, tested with 5 blind users. I've got nothing to claim on Dynamic Type, contrast, touch targets or audits.

2. **Sync:** Conflicts are solved by last write per exercise, and I designed it with a backend developer. I can't say right now what happens if it's cut off mid-sync, or confirm what it's stored in.

3. **Crashes:** Crash-free sessions went from 98.1% to 99.8% in about six months. It was mostly memory from images; I found it with Instruments and fixed it.

4. **Testing and releases:** XCTest coverage is about 75% on the lesson engine and almost none on screens. Fastlane automates releases, which went from half a day to 20 minutes; I don't have anything to tell you about CI.

5. **Team:** I onboarded the third developer and I interview iOS candidates. I've got nothing to add on code review.

Please finish the resume with that.
