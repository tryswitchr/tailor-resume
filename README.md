# tailor-resume

An agent skill that tailors your resume to a job, asks for the things you forgot to mention, and checks every line against what you really did.

[![License: MIT](https://img.shields.io/badge/license-MIT-1b3fa0)](LICENSE)

![A sheet of resume paper on a navy desk, one line lit yellow under a magnifying glass, beside five blank cards. The words say: Tailored to the job. True to you.](assets/cover.png)

```bash
npx skills add aashish-g03/tailor-resume
```

Tested in Claude Code and Codex. Other agents that read `SKILL.md`, such as Gemini CLI, Cursor and GitHub Copilot, should work the same way. [Other ways to install](#install)

## Try it

Put your notes or your current resume in a folder, open your agent there, and say:

```text
Tailor my resume to this job and tell me what I'm missing: <paste the posting>
```

Starting from nothing? Write a page of plain notes about your work and ask for a resume from them.

## Why it works

**It asks for what you left out.** Most people leave out half of what they've done, because it feels ordinary to them. The skill writes the page first, then asks five questions, best first. They're about your work, not about keywords:

> "What did the cloud bill go from and to after you moved the jobs, and how much did traffic grow meanwhile?"
>
> "Who designed the test framework the three of you use, and how many teams depend on it?"

**It answers the posting, item by item.** Each thing the employer asks for that you truly have gets a visible place, in their words, with your number beside it.

**It checks every line against your own words.** AI rarely invents a job. It upgrades a word. Your notes say "responsible for backups", a draft says "own backups", and every later copy inherits it until an interviewer asks. This skill rechecks the whole page, including lines nobody touched that day, and shows you each one it changed.

![A resume page beside two corrections. The old resume said "Own backups of the main PostgreSQL database", the notes say "responsible for backups", so the new page says "Responsible for backups". The old resume said "saved an estimated ₹3 lakh a year", the notes say "maybe 3 lakh, that's a guess", so the figure is off until the person confirms it.](assets/lines-to-check.png)

<sub>Lines from a real run. The person is made up.</sub>

## What you get

- **A one-page PDF and its editable source.** Your original stays as it was. The text and spacing are set to the largest size that fits.
- **Lines to check.** What the page says, what you said, and what it did about the difference.
- **A straight answer on fit.** Strong match, worth applying, or a stretch, and why.
- **Every gap, sized.** What the posting asks for, what you show, and how big the gap is.
- **Five questions.** Answer them and it reworks the page.

| They ask for | You show | Gap |
|---|---|---|
| 5+ years in security | Just under 4 | Could rule you out |
| AWS cloud security | Azure basics | Big |
| Threat modelling | Design review | Possibly just wording |

<sub>From a real run, shortened.</sub>

## Does it help?

It was built through more than 1,700 Claude sessions: 480 that made resumes, and the rest answering its questions or judging the results blind. Versions that lost were changed or dropped.

For the last comparison, we tested it against Claude with no skill and against [tailored-resume](https://github.com/emrekgn/tailored-resume-skill), the closest skill we found and a good one. Two made-up people that no tool had seen applied for two jobs each. Every tool tailored the same resume, the person answered its first five questions, and the tool finished the page. Then a recruiter saw the posting and the unlabelled pages, in shuffled order, three times per job.

| | Ranked first | Would call | Lines that overstate |
|---|---|---|---|
| **tailor-resume** | **12 of 12** | **12 of 12** | **0** |
| No skill | 0 | 12 of 12 | 3 |
| tailored-resume | 0 | 9 of 12 | 0 |
| Before any questions were answered | 0 | 2 of 12 | |

A second model as the recruiter agreed, 8 of 8.

**Read this with care.** The recruiters, and the people answering, were Claude models, and four jobs is a small test. Earlier versions lost this same kind of test. After it, we made small changes to headlines, headings and private details, and checked those separately. The biggest gain came from answering the questions, whichever tool asked them, so if you take one thing from this page, answer them.

**Can software read it?** Four unrelated PDF readers each recovered the name, contact details, employers and dates from every page the skill made here.

## How it works

1. **Gathers facts** from your notes, older resumes and what you say, and keeps what you confirm in `resume-facts.md` for next time.
2. **Reads the posting**, looking first for anything that would rule you out.
3. **Writes a copy** that answers the posting. Skills you have under another name get the posting's word for them.
4. **Checks every line** against your words for involvement, size and certainty.
5. **Fits the page** and reads the text back from the PDF, as hiring software would.
6. **Reports and asks** five questions, then reworks the page with your answers.

All its instructions are in [SKILL.md](skills/tailor-resume/SKILL.md), about ten minutes to read.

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
- It writes the PDF you name and, when fitting, one setting in the HTML file, using a temporary copy that it deletes.
- Your agent reads your resume to do the work, so its text goes to the company that runs your agent.
- If you paste internal messages to explain your work, it's told to keep budgets, customer names, incidents and other private details off the page, and to tell you what it left out. Read the page yourself before you send it.
- It never applies to a job or sends anything for you.

## Questions

**Will it get me past the ATS?** It uses the posting's own words where they're true of you, and gives a single-column PDF whose text reads in the right order. Nobody can promise more than that.

**What if I ask it to exaggerate?** It tells you what would make the claim true and offers the strongest wording that already is. If you confirm something from your own knowledge, it uses it.

**Is it only for engineers?** It was made with software engineers in mind, and tried on analysts, managers and a product manager too. Nothing in it is limited to them.

**Can it do cover letters?** No. It does one thing.

## Who makes it

[Aashish Gupta](https://www.aashishgupta.tech), who is building [Switchr](https://tryswitchr.com), a resume builder that AI agents can use. This skill is free and works without Switchr. If your resume already lives there, it can edit it there. Switchr's [ATS checker](https://tryswitchr.com/ats-checker) is also free, and shows what software reads from any resume PDF without uploading it.

Found a line it should have caught? [Open an issue](https://github.com/aashish-g03/tailor-resume/issues) with the notes and the line, using made-up details.

## License

MIT. The template uses [IBM Plex Sans](https://github.com/IBM/plex), under the [SIL Open Font License](skills/tailor-resume/assets/fonts/OFL.txt).
