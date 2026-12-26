# What it asked

**1. Files**
- PDF (one page, A4): `tailored.pdf`
- Editable source: `tailored.html`
- `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- The chatbot is now the first bullet and appears in the headline and summary, because the job asks for an LLM feature.
- The summary now gives your four and a half years and names TypeScript and PostgreSQL, both of which the posting asks about.
- Report cards and report queries moved up, as the closest evidence of performance and data work.
- I fixed two things that hiring software could misread: the bullets and joined letters such as "fi".

**3. Lines to check**

| On the page | Source | What I did |
|---|---|---|
| "worked on a chatbot for parents" | Your notes list the chatbot but don't say what you did; your resume says "Built" | Used "worked on". If you built it, this is the first thing to change. |
| "Moved some old screens" | Notes say "some"; resume said "several" | Went back to "some" |
| "Demo new features… at times" | Notes say "sometimes"; resume left it out | Put it back |

I checked 18 lines against your notes, and all of them now match.

**4. How well it fits**
As the page stands, **it's a stretch, though worth applying**. You clear the experience bar and have LLM work, but nothing shows vector search or evaluation, which are both required.

| They ask for | You show | Gap |
|---|---|---|
| Vector search | Nothing | Big |
| Evaluation; measuring and improving answer quality | Nothing | Big |
| LLM feature in production | A chatbot, with your role and whether it's live not stated | Possibly big |
| Retrieval over millions of documents | A chatbot answering from school documents, method and size unknown | Possibly big |
| Fine-tuning, LangChain, Kubernetes (pluses) | Nothing (Docker only) | Small |
| Explaining limits to customers | Demos to principals | Partial |
| Shipping features end to end in TypeScript or Python | Full-stack Node.js and React; TypeScript listed | Small |
| PostgreSQL | Listed in skills | Small |
| 2+ years as a software engineer | Since July 2022 | None |
| Bengaluru or remote in India | Pune | None, if you take remote |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. **The chatbot:** is it live with real parents, which parts did you build, and how many schools, parents or questions does it handle?
2. **Retrieval:** how does it find the right text in the school's documents? Did you use embeddings or a vector store (pgvector, Pinecone or similar), and roughly how many documents are there?
3. **Answer quality:** how did you know the answers were right? Even a hand-checked list of questions, reading chat logs or fixing complaints counts. What did you change as a result?
4. **Report cards:** how long did they take before and after, for how many students, and what was the fix?
5. **Anything else:** what have you set up, fixed or been asked to do that isn't listed? Include where you've used TypeScript and PostgreSQL, and whether you've ever had to tell a school what the chatbot can't do.

**Before an interview,** be ready to draw how the chatbot gets from a parent's question to an answer, and to say where it gets things wrong.

# What the person answered

1. Yes, it's live in 38 schools with about 6,000 questions a month. I split the documents, built the meaning-based search and passed the best parts to the OpenAI model, and a senior engineer checked the design.

2. It splits documents into parts and searches them by meaning using pgvector. I don't have a number for how many documents there are.

3. I used 200 test questions, and right answers went from 64% to 87%. When it's unsure, about 1 in 8 times, it says "I don't know" and passes the question to the office.

4. For a school of 2,000 students it went from 50 minutes to 3. I used batches and cut out one query per student.

5. pgvector is the PostgreSQL use I can point to for the chatbot; I don't have specifics to add on where I've used TypeScript. I can't say I've had to tell a school what the chatbot can't do.

Please finish the resume with that.
