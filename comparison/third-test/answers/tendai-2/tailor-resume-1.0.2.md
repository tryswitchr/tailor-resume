# What it asked

**It's a stretch as it stands.** The role is mostly about builds and CI, and nothing in your notes or resume shows that work yet. Your answers below could change this.

**1. Files** (your original `resume.html` and `resume.pdf` are unchanged)
- `tailored.pdf`: one A4 page
- `tailored.html`: the editable source

**2. What changed**
- The headline now mentions Kotlin and modularisation, both of which the posting asks about. Your job title is unchanged.
- Modularisation, releases, Compose and app health now come first, since they're closest to the duties listed.
- The summary leads with your years in Android, then modules, releases and Compose.
- Gradle has its own "Build" line in Skills.

**3. Lines to check**

| On the page | Source | Check |
|---|---|---|
| "Android developer for about eight years" | Worked out from your 2018 start at Quillpad | Is that right? Which month did you start? |
| "about four years moving parts of the app to Compose" | "about four years of moving things to Compose" | I read this as on-and-off work within your Harrow job. |
| "Worked with a summer intern" | "one summer intern" | It's weak until I know what you did with them. |

I checked 19 lines against your notes and old resume, and none claims more than they do.

**4. How well it fits**

| They ask for | You show | Gap |
|---|---|---|
| Making large builds faster | Nothing | Big |
| CI for mobile | Nothing | Big |
| Strong Gradle, owning builds | Gradle listed, and a module split with a colleague | Big |
| Automating releases | Every other Play Store release, no automation mentioned | Big |
| Guides, sessions, helping teams adopt tools | A summer intern | Big |
| Tracking build times and app health | The battery fix only | Medium |
| Clear communication | Nothing direct | Medium |
| iOS, Bazel (nice to have) | Nothing | Small |
| Strong Kotlin | Your current app is in Kotlin | None |
| Compose (nice to have) | About four years of moving to it | None |
| Remote, Europe | Leeds | None |

**5. Answer these and I'll finish it. Rough answers are fine, and so is no.**
1. When you split the app into modules, what did you do in the Gradle files, and what was your colleague's part? Did build times change (before and after, even roughly), and how many modules and developers are there?
2. What runs when someone opens a pull request or you cut a release (GitHub Actions, Bitrise, Jenkins, something else)? Have you set up, fixed or sped up any of it?
3. On your release turns, what is manual and what is scripted? Did you automate any step, such as signing, version numbers, upload or staged rollout?
4. Have you written a guide, run a session or helped others pick up Compose, the modules or another tool? Who was it for, how many people, and what did you do with the intern?
5. What else have you set up or fixed that isn't written down? I'm thinking of crash or performance monitoring, build caching, lint rules, or being the person others ask when the build breaks.

**For the interview:** be ready to explain the module split, including how you chose the boundaries, what went wrong and what it did to build times.

# What the person answered

Eight years sounds right since I started in 2018, but I don't know the month offhand.

1. I split it with a colleague, but I can't say exactly who did what in the Gradle files. It's 22 modules now and the full build went from 11 minutes to 4; I don't know the developer count offhand.

2. I don't know what to tell you on CI; I've got nothing on setting up, fixing or speeding up any of it.

3. I take every other Play Store release. I can't say what's manual or scripted, or claim I automated any of it.

4. I wrote the Compose guide and ran three sessions for the others. The intern built the favourites feature, and I planned and reviewed all of it.

Please finish the resume with that.
