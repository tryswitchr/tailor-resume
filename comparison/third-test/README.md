# The third test, so you can check it

Version 1.1.0 of our skill against version 1.0.2 and Reactive Resume's own skill, on 27 December 2026. Three new made-up people, two jobs each.

| | Ranked first | Average rank | Would call |
|---|---|---|---|
| tailor-resume 1.1.0 | 19 of 30 | 1.4 | 30 |
| reactive-resume (`38f48f0`) | 11 | 2.0 | 30 |
| tailor-resume 1.0.2 | 0 | 2.6 | 30 |

No line on any page was judged to clearly overstate. "Borderline" ones were 7 for 1.1.0 and 4 each for the others; all are in [stronger-lines.json](stronger-lines.json). The folders are the same as in [the second test](../second-test).

## What changed in 1.1.0, and why

After the second test we read why we had lost a job. The skill now asks how big the product is, uses the posting's word when what the person describes is that thing, gives the largest gap a question of its own, and never hides a question in a table.

Our first try at this, on three other people, ranked first in 16 of 30 readings but had one line that clearly overstated, against none for 1.0.2. We had said beforehand that this would rule it out, so we didn't release it. It also came last on one job, because questions in a table used up the person's five answers. This version fixes that.

## What to be careful about

- We made our skill, the people, the postings and the test. The people, recruiters and judge were all Claude models, and each tool ran once per job.
- The older version of our skill lost to Reactive Resume's here, although it won in the second test. Results move around with the people and the jobs.
- Reactive Resume's skill came first on two of the six jobs. On one, a payments role, the person had told our skill that about 80 crore rupees a year went through the system, and our page left it off.
- The recruiter would call every person, whichever tool made the page.
- We swapped the name of a real university for other words.
