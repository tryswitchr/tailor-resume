# What it asked

**1. Files** (in this folder)
- `tailored.pdf`: one A4 page.
- `tailored.html`: the editable source.
- Your `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- The headline now adds Kotlin, Gradle and modularisation, which the posting asks for, and keeps your title of Android Developer.
- The profile now gives your years, modules, Compose and releases.
- Modularisation, releases, Compose and app health now lead your experience, labelled so a reader can match them to the job.
- Gradle now sits under "Build and testing", above the Android skills.

**3. Lines to check**

| On the page | Your notes say | What I did |
|---|---|---|
| "Gradle" in the headline and skills | Gradle, in your skills list only | Kept it. If you haven't edited build files or worked on build logic yourself, take it out of the headline. |
| Eight years in the field | Junior role from 2018, current role from June 2020 | Counted from your dates. |
| Built the phone side of ticket signing | "I did the phone side" | Kept your current wording, which names your part only. |
| Owned the ticket screen | "that was mine" | Kept. |

I checked the lines against your notes and found none that claims clearly more than they say, apart from the Gradle question above.

**4. How well it fits**

**It's a stretch as the page stands.** You have the Android and Kotlin base, but the core of this job is build speed, CI and helping other engineers, and your notes show little of that. It could still be worth applying, especially if your answers below turn something up.

| They ask for | You show | Gap |
|---|---|---|
| Making large builds faster | Nothing on build times | Big |
| CI for mobile | Nothing | Big |
| Guides, sessions, helping teams adopt tools, clear communication | A summer intern | Big |
| Automating releases | Every other Play Store release, no automation mentioned | Big |
| Tracking build times and app health | One battery fix on the live map | Medium to big |
| Strong Gradle | Listed as a skill | Medium |
| Modularisation | Split the app with a colleague | Small; no scale given |
| Strong Kotlin | Your current app is written in it | Small |
| Nice to have: iOS, Bazel | Nothing | Optional |
| Nice to have: Compose | About four years of moving screens to it | None |

The posting says remote in Europe and you're in Leeds. Check that they count the UK.

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. When you split the app into modules, what was your part, how many modules came out of it, and did build times change (from what to what)? How many developers work on the code, and how many people use the app?
2. What runs when someone opens a pull request or you cut a release (GitHub Actions, Bitrise, Jenkins, fastlane or something else)? Which parts did you set up, change or fix?
3. Have you done anything in the Gradle setup itself, such as convention plugins, version catalogs, caching or chasing down a slow or broken build?
4. Have you written a guide, run a session or helped others pick up something like Compose? Who was it for, and what did you do with the intern?
5. What else have you done at Harrow that isn't on the page: something you set up, fixed, or get asked about because you're the one who knows?

**For the interview,** be ready to explain how you split the modules: where you drew the boundaries, what went wrong and what you would do differently.

# What the person answered

1. I split it with a colleague and it's 22 modules now, with a full build down from 11 minutes to 4. About 620,000 people use the app monthly; I don't know the developer count offhand.

2. I take every other Play Store release, but I can't point to any CI or release automation that I set up, changed or fixed.

3. Nothing I can point to on convention plugins, version catalogs or caching. The build time drop I mentioned is the only build speed result I've got.

4. Yes, I wrote our Compose guide and ran three sessions for the other developers. Our summer intern built the favourites feature, and I planned and reviewed all of it.

5. I got the ticket screen opening in 0.8 seconds instead of 3.5, and cut failed gate scans from 2.1% to 0.4%. I also added TalkBack support to it after a blind passenger complained, and tested it with him.

Please finish the resume with that.
