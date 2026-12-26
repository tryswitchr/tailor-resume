# What it asked

I've built and checked the one-page `tailored.pdf`; now I'm writing up the gaps and questions.

**`tailored.pdf` is ready and fits on one page.** I worked on a copy, `tailored.html`, so your original resume files are unchanged.

**What changed**
- **Headline:** now "Android Developer · Kotlin, Jetpack Compose, offline ticketing".
- **Profile:** rewritten around offline working, Compose in production, the battery fix and modules.
- **Bullets:** the ones that matter most for this job now come first, and the battery and testing lines are reworded.
- **Skills:** "Testing and build" is now "Automated testing and build". No skills added.

**How you match**

| Job asks for | Your evidence | Status |
|---|---|---|
| 5+ years of Android | Since 2018 | Covered |
| Compose in production | Harrow app | Covered |
| Offline-first design | Ticket screen works with no signal | Covered, though I haven't claimed you designed it "offline-first" |
| Automated testing | Unit tests, a little Espresso | Covered, light on UI testing |
| Large modular codebases | Split the app into modules | Covered, but no sense of size |
| Performance | Battery fix | Covered |
| Payment features | Nothing explicit | **Missing** |
| Old phones, stability, accessibility | Nothing | **Missing** |
| Guiding less experienced engineers | "Worked with a summer intern" | **Weak** |
| Plus: cryptography | Phone side of ticket signing | Related, not claimed as cryptography |
| Plus: Kotlin Multiplatform, regulated industries | Nothing | **Missing** |

You meet the five "You have" requirements on paper. The gaps are mostly in what the job involves day to day, so I'd call it a **reasonable stretch** that your answers could make strong. The title is Senior and yours isn't, so examples of ownership and guiding others matter.

**Questions** (rough numbers are fine, and "no" is a useful answer)
1. **Payments:** can people buy tickets in the app? If so, what did you build (checkout, a payment provider, refunds, failed or repeated payments)?
2. **Guiding others:** what did you do with the intern? Do you review colleagues' code, pair with them or help new starters?
3. **Old phones, stability, accessibility:** have you fixed crashes, supported old Android versions or low-end phones, or worked on TalkBack or text scaling?
4. **Scale and offline:** roughly how many users and modules? How does a ticket stay available and valid without signal, and what did you decide yourself?
5. **Signing:** what did your phone side do (verifying signatures, Android Keystore, rotating codes)? And have you tried Kotlin Multiplatform at all?

The application form may also ask about your right to work in the UK.

Before you send it, check you could talk for two minutes about the battery fix: what was wrong and what you changed. It's likely to come up.

# What the person answered

1. Yes, there's a ticket screen in the app and I did the phone side of ticket signing, but I don't have anything on payments to add, so don't claim any.

2. I planned and reviewed all of the intern's work on the favourites feature, and I wrote our Compose guide and ran three sessions for the others. I've never led a team.

3. I did TalkBack for the ticket screen after a complaint from a blind passenger, and tested it with him; crash-free users went from 98.9% to 99.7% over two years, though that was the whole team.

4. About 620,000 monthly users and 22 modules. The ticket screen works for 7 days without signal, but I don't know enough from my notes to say which decisions were mine alone.

5. Backend built the signing and I did the phone side; I read their code but wrote none of it. No Kotlin Multiplatform.

Please finish the resume with that.
