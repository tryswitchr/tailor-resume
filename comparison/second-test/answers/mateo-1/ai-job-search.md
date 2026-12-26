# What it asked

Your one-page CV is saved as **`tailored.pdf`**, and I drafted a one-page cover letter too. I'd call this a **good fit, 72/100**, and worth applying to. That score covers only skills and experience, because your profile doesn't say what you want from a job or how you like to work.

## What matches
- **Offline sync:** you built it for offline lessons.
- **Older devices:** you greatly reduced crashes on older iPads.
- **Releases:** you run them every two weeks.
- **iOS experience:** you've been building iOS apps since 2018, past the 5 years they ask for.
- **watchOS (a plus):** you worked on the Watch app.

## What you're missing
"Not shown" means your profile doesn't say, not that you haven't done it.

| They ask for | Where you stand |
|---|---|
| HealthKit (plus) | Not shown |
| Regulated software (plus) | Not shown |
| Code review and helping the team grow | Not shown, and the CV doesn't claim it |
| Setting the accessibility standard | You do VoiceOver work; leading it isn't shown |
| SwiftUI in production | Only an ongoing rewrite; nothing says those screens have shipped |
| Good testing habits | XCTest is listed, with no example |
| Never losing what users enter | Nothing on how your sync protects data |
| Fluent English | You're at B2, so expect them to test it |

## Questions that would make it stronger
Start with the first four:
1. **Accessibility:** your notes say a blind user wrote to you. What did they say, and did you change anything? Have you also done Dynamic Type or contrast work, which matters for users who can't see well?
2. **SwiftUI:** have the rewritten lesson screens reached users, and since when?
3. **Offline sync:** what happens to someone's input if the connection drops or two edits conflict?
4. **Team:** do you review code, or did you help the third developer get started?
5. **Testing and releases:** what do your XCTest tests cover, and what does Fastlane automate?
6. **Crashes:** what caused them, and do you have before and after numbers?
7. **HealthKit and regulated software:** any experience at all? The letter says both "would be areas for me to learn", so correct that if it's wrong.
8. **Work authorization:** are you an EU citizen or otherwise allowed to work from Spain? The posting doesn't state a requirement, and your profile leaves this blank.

## Checks
- **Layout:** both PDFs are one page, and the CV's text extracts cleanly with your contact details readable. I kept one page instead of the workspace's usual two, as you asked.
- **Facts:** dates, titles and contact details match your profile. I left out the two extra remarks in your notes (the blind user, and the Watch app being little used).
- **Company research:** none. Web search was refused, so the letter relies only on the posting. Check their website before sending.

**Wording changed to avoid echoing the posting:**

| Draft | Now |
|---|---|
| "Design to release" | "SwiftUI and releases" |
| "People managing a long-term condition need an app that works…" | "For an app that older and partially sighted people rely on…" |
| "much of my work matches what you describe…" | removed |

I kept "older devices" as ordinary wording; tell me if you'd rather change it.

## Files
- `tailored.pdf`
- `cv/main_morrow_health_senior_ios_engineer.tex`
- `cover_letters/cover_morrow_health_senior_ios_engineer.tex` and `.pdf`
- `job_search_tracker.csv`: new file, with this application marked `drafted`
- `documents/applications/morrow_health_senior_ios_engineer/job_posting.md`: a copy of the posting

# What the person answered

1. **Accessibility:** I don't have the details of what the blind user wrote, but I led the VoiceOver work: all lesson types have worked with it since 2023, tested with 5 blind users. I can't claim any Dynamic Type or contrast work.

2. **SwiftUI:** About 60% of screens are SwiftUI now, and I release every two weeks. I don't know the date the first rewritten lesson screens reached users.

3. **Offline sync:** Conflicts are resolved by last write wins per exercise, which I designed with a backend developer. I don't have anything to add on dropped connections.

4. **Team:** I onboarded the third developer and I interview iOS candidates. I can't speak to code review.

5. **Testing and releases:** Coverage is about 75% on the lesson engine and almost none on screens. Fastlane automates releases, which took them from half a day to 20 minutes.

Please finish the resume with that.
