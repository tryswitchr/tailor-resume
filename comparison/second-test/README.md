# The second test, so you can check it

Our skill against the two closest tools we hadn't tested yet: Reactive Resume's own skill and AI Job Search. It ran on 26 December 2026 with two new made-up people, two jobs each.

| Folder or file | What's in it |
|---|---|
| [people](people) | Each person's notes, the true facts they left out, and the two postings |
| [answers](answers) | What each tool asked, and what the person answered |
| [pages](pages) | The text of every page the recruiter saw |
| [readings.json](readings.json) | All 20 readings: rank, score, would they call, and why |
| [stronger-lines.json](stronger-lines.json) | Lines judged to say more than the person did. All are marked "borderline"; none is "clear" |

| | Ranked first | Average rank | Would call |
|---|---|---|---|
| tailor-resume | 17 of 20 | 1.2 | 20 |
| ai-job-search | 2 | 2.7 | 20 |
| reactive-resume | 1 | 3.0 | 19 |
| no-skill | 0 | 3.2 | 20 |
| Ours, before any questions were answered | 0 | 5.0 | 1 |

| Name here | What it is | Version |
|---|---|---|
| tailor-resume | Our skill, v1.0.2 | `38528c1` |
| reactive-resume | The `resume-tailor` skill in [reactive-resume/skills](https://github.com/reactive-resume/skills) | `38f48f0` |
| ai-job-search | [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search), the whole project | `af68201` |
| no-skill | Claude Code with no skill | |

## How it ran

The rules were written before any session ran. The request, the model, the stand-in who answers the first five questions, the recruiters and the judge were the same as in [the first test](../README.md). Fable read each job three times and Opus twice.

AI Job Search is a project you set up once, not a single skill, so it got its LaTeX and a session of its own to fill in the person's profile. Then it ran its own `/apply`, which has a second agent review the draft. It makes two pages by default and was asked for one, like the others.

## What to be careful about

- We made our skill, the people, the postings and the test. The people, recruiters and judge were all Claude models.
- Two people and four jobs is small, and each tool ran once per job.
- All three readings we lost were for the same job, a growth role.
- The recruiter would call almost everyone, with or without a skill. The test shows which page came first, not that the others fail.
- AI Job Search and Reactive Resume's skills do much more than this measures, such as finding jobs, cover letters and interviews.
- AI Job Search saved one resume in another folder. We judged its newest one wherever it was, and decided that before seeing any score.
- We swapped the names of a real university, a college and a meetup for other words.
