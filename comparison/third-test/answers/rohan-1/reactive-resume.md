# What it asked

I saved a one-page tailored copy as `tailored.pdf`, with its source in `tailored.html`. Your original `resume.pdf` and `resume.html` are unchanged. I used the Standard depth; say "quick" or "deep" to change it.

| # | What Patram asks for | Weight (3 = central) | What you show now | Status |
|---|---|---|---|---|
| 1 | Bengaluru, or remote in India | Knockout | Pune | Met if remote is fine for you |
| 2 | 2+ years as a software engineer | 2 | 4+ years full-time | **Met** |
| 3 | LLM feature in production | 3 | Parent chatbot | **Not shown it's live** |
| 4 | Vector search | 3 | Nothing | **Missing or unstated** |
| 5 | Evaluation (measure and improve answer quality) | 3 | Nothing | **Missing or unstated** |
| 6 | Retrieval over millions of documents (from the duties) | 3 | "answers from the school's own documents" | **Retrieval method and scale not shown** |
| 7 | PostgreSQL | 2 | Skills list only | Weak: no bullet backs it |
| 8 | Ship end to end in TypeScript or Python (from the duties) | 2 | Full-stack Node.js; TypeScript in skills | Partly |
| 9 | Explain limits to customers (from the duties) | 1 | Demos to principals | Related |
| + | Fine-tuning, LangChain, Kubernetes | Plus | Nothing | Missing |

**Coverage:** about 37% of the weighted requirements (rows 2–9), with 0 of 3 extras. That's low, but rows 3–5 may just be things you haven't written down. Confirming all three would take it to about 84%.

**What changed**
- The chatbot is now in the headline and is your first bullet.
- The summary now leads with your years of experience and the chatbot.
- I merged the fee receipts into the full-stack bullet and moved the jQuery migration and hiring panel lower.
- TypeScript is listed first in your languages.
- I removed the Arduino college project.

I didn't write "RAG", "vector search" or "evaluation", because nothing you gave me shows them yet.

**Questions, most important first** (rough answers are fine):
1. **Is the chatbot live for real parents?** Roughly how many schools, parents or questions a week, and which parts did you build yourself?
2. **How does it find the answer in the documents?** For example, embeddings in pgvector or another vector store, OpenAI's file search, keyword search, or pasting whole documents into the prompt. About how many documents are there?
3. **How did you know its answers were right?** Did you keep test questions, read logs or act on complaints? What did you change as a result, and did you tell schools what it can't do?
4. **Report cards:** what was slow, what did you change, and how long did it take before and after?
5. **Where have you used TypeScript and PostgreSQL?** Also, have you touched fine-tuning, LangChain or Kubernetes at all?

If the chatbot has no test set yet, you could build one before applying: 30–50 real parent questions with expected answers, scored before and after one improvement. That would give you real evaluation experience to describe.

Before you send it, check that you could talk for two minutes about the chatbot and the report card fix.

# What the person answered

1. Yes, it's live: 38 schools, about 6,000 questions a month. I split documents into parts, search them with pgvector and give the best ones to the model, and a senior engineer checked the design.

2. Documents are split into parts, searched by meaning with pgvector, and the best ones go to the model. I don't know the document count offhand.

3. I have 200 test questions, and right answers went from 64% to 87%. When unsure, about 1 in 8 times, it says "I don't know" and passes to the office.

4. A school of 2,000 took 50 minutes and now takes 3. I used batches and cut one less query per student.

5. PostgreSQL has pgvector for the chatbot, but I don't have a specific TypeScript example to give you. No LangChain or Kubernetes, and I trained no models.

Please finish the resume with that.
