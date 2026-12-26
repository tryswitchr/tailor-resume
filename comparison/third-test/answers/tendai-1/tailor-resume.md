# What it asked

**1. Files**

- `tailored.pdf` is your one-page resume.
- `tailored.html` is its editable source.
- `resume.html`, `resume.pdf` and `notes.md` are unchanged.

**2. What changed**

- **Labelled bullets:** offline-first, Compose, performance, modular codebase and automated testing now use the posting's terms, so a reader can find them quickly.
- **Order:** offline work and Compose come first, since they match the core requirements.
- **Profile and headline:** they now lead with your years in Android, Kotlin and Compose. I kept your title as "Android Developer" rather than "Senior".
- **Skills:** added "Unit testing".

**3. Lines to check**

| On the page | Your notes say | What I did |
|---|---|---|
| Offline-first | "has to work with no signal, that was mine" | Used the posting's term. Be ready to explain what's stored on the phone and how it syncs. If the screen wasn't designed around local data, change it to "Offline". |
| About eight years in Android | Android roles from 2018 to now | Worked it out from your dates. |
| Jetpack Compose in production | Compose work, and Play Store releases | Assumed the Compose screens have shipped to users. |

I checked the page against your notes and old resume and found nothing claiming more than they support, apart from confirming the two assumptions above.

**4. How well it fits**

**Worth applying.** You meet the main technical requirements. The weak spots are for a *senior* role: guiding others, stability and accessibility aren't shown.

| They ask for | You show | Gap |
|---|---|---|
| Guide less experienced engineers | One summer intern, role not stated | Big |
| Accessibility | Nothing | Big |
| Payment features | Ticket screen and signing, no payments mentioned | Big |
| Stability; old phones | Nothing | Big |
| Cryptography (plus) | Phone side of ticket signing | Partial |
| Kotlin Multiplatform (plus) | Nothing | Missing |
| Regulated industry (plus) | Nothing | Missing |
| Performance; poor connections | Battery fix; no-signal ticket screen | Small: no figures |
| Large modular codebase | Split into modules, size not stated | Small |
| Automated testing | Unit tests, some Espresso | Small |
| 5+ years of Android, Compose, offline-first | Shown | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Ticket screen:** how many people use the app or buy tickets through it, how does the screen work with no signal, and did anything measurably improve, such as fewer failed ticket displays?
2. **Payments:** does the app take payments? If so, what did you touch (card flow, Google Pay, refunds, a payment SDK), and roughly how many purchases go through it?
3. **Guiding people:** what did you do with the intern, and do you review code, pair with or onboard anyone else? How often, and what came of it?
4. **Stability, old phones and accessibility:** have you fixed crashes, supported old Android versions or slow devices, or done TalkBack or text-size work? Any before and after figures?
5. **Anything else:** what have you set up, fixed or been asked to do because you're good at it that isn't written down?

For the interview, prepare to walk through your ticket signing work: what the phone does, how keys are handled and what happens offline. Be clear that the backend developers built the signing itself.

# What the person answered

1. About 620,000 monthly users and 1.1 million tickets a month; the screen works 7 days without signal. It opens in 0.8s (was 3.5) and failed gate scans fell from 2.1% to 0.4%.

2. I don't know about the payments side from anything I can tell you here. My bit was the ticket screen and the phone side of ticket signing.

3. One summer intern built the favourites feature, and I planned and reviewed all of it. I also wrote our Compose guide and ran three sessions for the others.

4. I did TalkBack for the ticket screen after a blind passenger complained, and tested it with him. Crash-free users went from 98.9% to 99.7% over two years, but that was the whole team.

5. I split the app into modules with a colleague; it's 22 now and the full build went from 11 minutes to 4. I also cut the live map's battery use by about 60% (Android's own report) by batching updates and stopping when the screen is off.

Please finish the resume with that.
