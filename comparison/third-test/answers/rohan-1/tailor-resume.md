# What it asked

**1. Files**
- [tailored.pdf](tailored.pdf) is one page, A4.
- [tailored.html](tailored.html) is its editable source.
- Your `resume.html` and `resume.pdf` are unchanged.

**2. What changed**
- The chatbot is now the first bullet and appears in the headline and summary, because the job asks for an LLM feature and retrieval-augmented generation.
- Your years at Anvaya are now stated (four and a half since July 2022), against their 2+.
- School principal demos moved up under "Customers", because the job involves explaining to customers what the product can and can't do.
- I added an AI skills line, and fixed the bullets and joined letters so hiring software can read them.

**3. Lines to check**

| On the page | You said | What I did |
|---|---|---|
| Retrieval-augmented generation | "answers from the school's own documents" | Used the job's term. If the chatbot doesn't search for relevant passages before answering, be ready to say so, or have me remove the term. |
| Chatbot for parents | No verb in your notes | Your current resume says "Built". I took the verb off until you confirm your part. |
| Moved some legacy jQuery screens | "moved some old screens" | Your current resume says "Several". Changed to "some". |

I checked the page against your notes. Apart from the RAG term, which is my reading of them, the lines match your notes or repeat details from your current resume.

**4. How well it fits**

**A stretch, but worth applying.** You meet the experience bar and have an LLM project, but the page shows nothing for two core requirements: evaluation and vector search. Being in Pune is fine, since they allow remote work in India.

| They ask for | You show | Gap |
|---|---|---|
| Evaluation, measuring and improving answer quality | Nothing | Big |
| Vector search | Nothing | Big |
| Retrieval over millions of documents | School documents, size not stated | Big |
| LLM feature in production | Parent chatbot, not stated as live | Unclear |
| PostgreSQL | Listed as a skill, no work shown | Some |
| Ship end to end in TypeScript or Python | Full-stack Node.js and React; TypeScript only in skills | Some |
| Plus: fine-tuning, LangChain, Kubernetes | Nothing (Docker only) | Optional |
| Explaining to customers | Principal demos | Small |
| 2+ years as a software engineer | Four and a half | None |

**5. Five questions**

Answer these and I'll finish it. Rough answers are fine, and so is no.

1. Is the parent chatbot live? How many schools and parents use it, roughly how many questions does it get, and which parts did you build yourself?
2. How does the chatbot find the right text to answer from? Did you use embeddings or a vector store (such as pgvector), and about how many documents does it cover?
3. How did you know its answers were right? Did you keep test questions, read chat logs or collect complaints, and what did you change as a result?
4. How long did report cards take on result day before and after your fix, for how many students, and what was the cause?
5. What else have you done at Anvaya that isn't in your notes: something you set up, fixed, ran or were asked to do because you're good at it? Include any TypeScript or PostgreSQL work.

**For the interview:** be ready to walk through the chatbot from a parent's question to the answer, including a time it got one wrong or how you'd catch that.

# What the person answered

1. Yes, it's live: 38 schools use it, about 6,000 questions a month, though I don't know the number of parents. I split the documents and built the meaning-based search that feeds the model, and a senior engineer checked the design.

2. It splits documents into parts, searches them by meaning with pgvector and gives the best ones to the model. I don't know offhand how many documents it covers.

3. I used 200 test questions, and right answers went from 64% to 87%. When it's unsure, about 1 in 8 times, it says "I don't know" and passes the question to the office.

4. For a school of 2,000 it took 50 minutes, now 3. It was fixed by processing in batches and cutting one query per student.

5. I built the part-payment and late-fee rules for fees, which handle around 80 crore rupees a year. I also put receipts in a queue after WhatsApp blocked us once, with 45,000 sent on the busiest day.

Please finish the resume with that.
