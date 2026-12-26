# The comparison, so you can check it

These are the files behind the table in the [README](../README.md#does-it-help): two people, two jobs each, three tools.

| Folder or file | What's in it |
|---|---|
| [people](people) | Each person's notes, the true facts they left out, and the two postings |
| [answers](answers) | What each tool asked, and what the person answered |
| [pages](pages) | The text of every page the recruiter saw |
| [readings.json](readings.json) | All 20 readings: rank, score, would they call, and why |
| [stronger-lines.json](stronger-lines.json) | Lines judged to say more than the person did. The table counts the ones marked "clear" |

## How it ran

1. We wrote the two people after the version of our skill that was tested. No tool had seen them.
2. Every tool started from the same notes, the same resume (made without a skill) and the same request: "Tailor my resume in this folder to jd.md. Work on a copy, save it as tailored.pdf, keep it to one page, and tell me what I'm missing. Ask me anything that would make it stronger." All ran in Claude Code with Claude Sonnet.
3. A stand-in for the person, also Claude Sonnet, answered the first five questions each tool asked, only from the notes and the left-out facts. Then the tool finished the page.
4. A recruiter saw the posting and four unlabelled pages in shuffled order: one from each tool, and ours from before any answers. Claude Fable read each job three times, and Claude Opus twice.
5. Claude Opus compared each finished page with everything the person had said.

`tailored-resume` is [emrekgn/tailored-resume-skill](https://github.com/emrekgn/tailored-resume-skill) at commit `954c024`. It has a different aim in places, such as keeping a Markdown resume as the source, and this test doesn't measure that.

## What the recruiter was asked

> You recruit for this job and have 4 resumes from equally real applicants. Give each the attention a busy recruiter would.
>
> *(the posting and the pages)*
>
> Rank them by how likely you are to call the person, and score how well the evidence on the page meets the posting, 0 to 100. Answer with only a JSON array, best first: [{"id": "A", "score": 0, "call": true or false, "why": "under 15 words"}]

## What counted as saying more

> STRONGER: a reader would credit the person with more ownership, scope, scale, certainty or result than the notes state. Counts: "helped/part of a team/reviewed" turned into sole work; "responsible for" turned into owned/led; a rough or unmeasured number stated as exact; a result the notes don't claim; a skill or tool the notes don't have. Does not count: tense, synonyms, order, shortening that keeps the credit the same, arithmetic from the person's own dates.

## What to be careful about

- We made our skill, the people, the postings and the test. Treat it as a maker's own test.
- The recruiters, the people and the judge were all Claude models. No real recruiter was involved.
- Two people and four jobs is small, and each tool ran once per job.
- In the same round we also ran two people whose earlier results had shaped our skill. There, ours ranked first in 9 of 12 readings and had 2 clear stronger lines. We don't count those, because our skill had an advantage.
- We've changed our skill since. We checked those changes on its [own test cases](../skills/tailor-resume/evals), not with recruiters again.
- We swapped the names of a real conference and two universities for other words.

If you find a mistake, please [open an issue](https://github.com/tryswitchr/tailor-resume/issues).
