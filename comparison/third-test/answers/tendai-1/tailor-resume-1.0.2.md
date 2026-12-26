# What it asked

**1. Files**
- `tailored.pdf` is your one-page resume.
- `tailored.html` is the copy to edit.
- `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- **Headline:** it now names Kotlin, Compose and offline ticketing, which speak to the posting's main asks. I kept your title as Android Developer rather than Senior.
- **Profile:** it opens with eight years in Android, against their 5+.
- **Bullets:** offline work and Compose come first, and several open with the posting's words (performance, modular codebase, automated testing).
- **Skills:** added "Unit testing".

**3. Lines to check**

| On the page | What you gave me | What to check |
|---|---|---|
| Eight years in Android | Junior from 2018, no month | Worked out from your dates. |
| Moved parts of the app to Compose | "moving things to Compose" | Are those screens in the released app? The posting asks for Compose in production. |
| Worked with a summer intern | "one summer intern" | I didn't say you mentored them. |

I checked 22 lines against your notes and old resume, and found none that claims more than they support.

**4. How well it fits**

**Worth applying.** You meet the years and the Android basics, and Leeds is fine. The weak spots are payments, accessibility and evidence of senior-level guidance.

| They ask for | You show | Gap |
|---|---|---|
| Payment features | Ticket screen and signing, no payments mentioned | Big |
| Accessibility | Nothing | Big |
| Guiding less experienced engineers | One summer intern | Big |
| Stability and old phones | Nothing | Big |
| Cryptography (plus) | Phone side of ticket signing | Partial |
| Kotlin Multiplatform, regulated industry (plus) | Nothing | Missing |
| Offline-first design | Ticket screen works with no signal | Small, if you designed it that way |
| Performance | Battery complaints stopped | Small, no figure |
| Large modular codebase | Split with a colleague | Small, no size given |
| Automated testing | Unit tests, some Espresso | Small |
| 5+ years, Compose, Kotlin | Shown | None, subject to the Compose check above |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **Ticket screen:** how does it work with no signal (what's stored, how it syncs, how tickets are checked), and roughly how many people use the app?
2. **Payments:** can people buy tickets in the app? If so, did you touch any of that, such as checkout, a payment SDK, refunds or failed payments on bad connections?
3. **Guiding others:** what did the intern build and how did you help? Do you also review code, pair with anyone or help new starters?
4. **Old phones, crashes and accessibility:** have you fixed anything for TalkBack, text size, contrast, slow or old devices, or crash rates? Any before and after figures?
5. **Signing and modules:** what did your code do on the phone (verify signatures, store keys, use Android Keystore)? How many modules did you end up with, and what got better, such as build time?

**For the interview:** be ready to draw how a ticket gets to the phone, is stored and is checked with no signal, and to say which parts were yours and which were the backend team's.

# What the person answered

1. **Ticket screen:** It works for 7 days without signal, and about 620,000 people use the app monthly. I'd have to check the details of what's stored and how it syncs before giving you those.

2. **Payments:** People get tickets through the app (1.1 million a month), but I don't know enough from what I've got here to claim any checkout or payment work, so leave payments out.

3. **Guiding others:** The intern built the favourites feature, and I planned and reviewed all of it. I also wrote our Compose guide and ran three sessions for the others.

4. **Old phones, crashes and accessibility:** I did TalkBack on the ticket screen after a complaint from a blind passenger, and tested it with him. Crash-free users went from 98.9% to 99.7% over two years, but that was the whole team.

5. **Signing and modules:** I did the phone side of ticket signing and read the backend code but wrote none of it. We're at 22 modules now, and the full build went from 11 minutes to 4.

Please finish the resume with that.
