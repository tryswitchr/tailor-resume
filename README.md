# tailor-resume

An agent skill that tailors your resume to a job, keeps it to one page, and never says more than you did.

[![License: MIT](https://img.shields.io/badge/license-MIT-1b3fa0)](LICENSE)

![A resume page beside two corrections. The old resume said "Own backups of the main PostgreSQL database", the notes say "responsible for backups", so the new page says "Responsible for backups". The old resume said "saved an estimated ₹3 lakh a year", the notes say "maybe 3 lakh, that's a guess", so the figure is off until the person confirms it.](assets/lines-to-check.png)

<sub>Lines from a real run. The person is made up.</sub>

```bash
npx skills add aashish-g03/tailor-resume
```

Works with Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot and other agents that read `SKILL.md`. [Other ways to install](#install)

## Try it

Put your notes or your current resume in a folder, open your agent there, and say:

```text
Tailor my resume to this job and tell me what I'm missing: <paste the posting>
```

Starting from nothing? Write a page of plain notes about your work and ask for a resume from them.

## Why it exists

AI rarely invents a job. It upgrades a word. Your notes say "responsible for backups", the first draft says "own backups", and every later copy inherits it, because each session trusts the resume it was handed. You find out in the interview.

So this skill checks the whole finished page against your own words, including lines nobody touched that day, and shows you each one it changed.

## What you get

- **A one-page PDF and its editable source.** Your original stays as it was. The text and spacing are set to the largest size that fits.
- **Lines to check.** What the page says, what you said, and what it did about the difference.
- **A straight answer on fit.** Strong match, worth applying, or a stretch, and why.
- **Every gap with a question.** What the posting asks for, what you show, how big the gap is, and what to answer to close it.

| They ask for | You show | Gap | To close it |
|---|---|---|---|
| 5+ years in security | Just under 4 | Could rule you out | Was any of your university work security: hardening, patching, incidents? |
| AWS cloud security | Azure basics | Big | Any AWS at all, including labs or personal projects? |
| Threat modelling | Design review | Possibly just wording | Do your design reviews map threats? If so, I'll call it threat modelling. |

<sub>From a real run, shortened.</sub>

%%RESULTS%%

## How it works

1. **Gathers facts** from your notes, older resumes and what you say, and keeps what you confirm in `resume-facts.md` for next time.
2. **Reads the posting**, looking first for anything that would rule you out.
3. **Writes a copy**: chooses, orders and rewords. Skills you have under another name get the posting's word for them.
4. **Checks every line** against your words for involvement, size and certainty.
5. **Fits the page** and reads the text back from the PDF, as hiring software would.
6. **Reports** in four short parts.

Everything it does is in [SKILL.md](skills/tailor-resume/SKILL.md), which takes a few minutes to read.

## Install

**Claude Code**, as a plugin:

```bash
claude plugin marketplace add aashish-g03/tailor-resume
claude plugin install tailor-resume@tailor-resume
```

**Any agent, for every project:**

```bash
npx skills add aashish-g03/tailor-resume -g
```

**Claude on the web and desktop:** download this repository, zip the `skills/tailor-resume` folder, and upload it where you manage your skills in Claude's settings.

**By hand:** copy `skills/tailor-resume` into your agent's skills folder, such as `~/.claude/skills/`.

It needs Python 3 and Chrome, Chromium, Edge or Brave to make PDFs from the built-in template. If you keep your resume in Word or LaTeX, it edits a copy of that instead.

## Privacy and safety

- There is one script, [render.py](skills/tailor-resume/scripts/render.py). It uses only Python's standard library, and blocks network requests while it prints your resume.
- It writes the PDF you name and, when fitting, one setting in the HTML file. It reads nothing else.
- Your agent reads your resume to do the work, so its text goes to the company that runs your agent.
- It never applies to a job or sends anything for you.

## Questions

**Will it get me past the ATS?** It uses the posting's own words where they're true of you, and gives a single-column PDF whose text reads in the right order. Nobody can promise more than that.

**What if I ask it to exaggerate?** It tells you what would make the claim true and offers the strongest wording that already is. If you confirm something from your own knowledge, it uses it.

**Is it only for engineers?** It was made with software engineers in mind and tested on them, along with an analyst. Nothing in it is limited to them.

**Can it do cover letters?** No. It does one thing.

## Who makes it

[Aashish Gupta](https://www.aashishgupta.tech), who is building [Switchr](https://tryswitchr.com), a resume builder that AI agents can use. This skill is free, works without Switchr, and doesn't mention it while you work. Switchr's [ATS checker](https://tryswitchr.com/ats-checker) is also free, and shows what software reads from any resume PDF without uploading it.

Found a line it should have caught? [Open an issue](https://github.com/aashish-g03/tailor-resume/issues) with the notes and the line, using made-up details.

## License

MIT. The template uses [IBM Plex Sans](https://github.com/IBM/plex), under the [SIL Open Font License](skills/tailor-resume/assets/fonts/OFL.txt).
