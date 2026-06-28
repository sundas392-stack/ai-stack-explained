# The AI Stack, Explained

*Six concepts that come up in nearly every conversation about modern AI — broken down plainly, in the order you'd actually need them.*

🟣 6 topics · 🔵 ~9 min read · 🩷 Updated June 2026

---

## Table of Contents
1. [What is Generative AI?](#1-what-is-generative-ai)
2. [ChatGPT vs Gemini](#2-chatgpt-vs-gemini)
3. [Prompt Engineering](#3-prompt-engineering)
4. [AI Agents](#4-ai-agents)
5. [RAG (Retrieval-Augmented Generation)](#5-rag-retrieval-augmented-generation)
6. [Machine Learning](#6-machine-learning)

---

## 1. What is Generative AI?

Generative AI is AI that **creates new things** — instead of just sorting or analyzing things that already exist.

Old-school AI could look at a photo and tell you "that's a cat." Generative AI can look at the word *"cat"* and draw you a brand-new photo of one that's never existed before. That's the whole shift in one sentence.

**What it can create:**
> ✍️ Text · 🖼️ Images · 🎵 Audio · 🎬 Video · 💻 Code

It learns by reading or viewing millions of examples — books, articles, photos — and picking up the patterns: grammar, style, how a sentence usually ends, what a face usually looks like. Then, when you ask it something, it builds a new answer piece by piece based on those patterns.

> 💡 Think of it less as "the machine is thinking" and more as "the machine has seen enough examples to make a really good guess."

This is the umbrella everything else in this post lives under. ChatGPT, Gemini, Midjourney, and your coding assistant are all generative AI — just trained for different jobs.

---

## 2. ChatGPT vs Gemini

Both are excellent general-purpose AI assistants in 2026. They're just good at different things — so the "winner" depends on what you actually need it for, not on who's smarter.

| Category | Stronger model |
|---|---|
| Writing & reasoning | **ChatGPT** |
| Coding & autonomous tasks | **ChatGPT** |
| Photos, video & audio understanding | **Gemini** |
| Handling huge documents at once | **Gemini** |
| Google Workspace integration | **Gemini** |

**Pick ChatGPT if...** you write a lot, code a lot, or want an assistant that can take over your desktop and run tasks on its own.

**Pick Gemini if...** you live in Gmail/Docs/Drive, need to feed it huge files at once, or want it to "watch" a video and explain it.

Plenty of people just use both, switching depending on the task instead of picking one for life.

---

## 3. Prompt Engineering

Prompt engineering just means: writing your request to an AI in a way that gets you a better answer. It's less "coding" and more "explaining clearly" — the same skill as giving good instructions to a new employee.

A few tricks that consistently work better:

- **Be specific** — Vague asks get vague answers. State the format, length, and audience you want.
- **Show examples** — One or two examples of the output you want often beat a paragraph of instructions.
- **Ask for steps** — Inviting the model to reason step-by-step improves accuracy on harder problems.
- **Iterate** — Treat the first response as a draft. Refine the prompt instead of accepting a weak answer.

As AI gets better at guessing what you mean, prompting is less about "tricking" it and more about communicating clearly — which, conveniently, is a skill that helps everywhere else too.

---

## 4. AI Agents

A regular chatbot gives you *advice*. An AI agent actually *does the thing*.

Ask a chatbot to book a flight, and it'll tell you how. Ask an agent, and it can open a browser, search for flights, fill in the form, and finish the booking — checking its own work as it goes.

**How an agent works, step by step:**

```
Look → Plan → Act → Check → Repeat
```

> 💡 An agent is a model with hands — and increasingly, the sense to stop and ask before using them.

This is the big direction AI is heading in right now: not just smarter answers, but AI that can reliably finish multi-step jobs on its own.

---

## 5. RAG (Retrieval-Augmented Generation)

An AI model only knows what it was trained on — and that knowledge gets old fast. RAG is the fix: instead of relying only on memory, the AI is allowed to **look something up** before it answers you.

**What happens when you ask a question:**

```
You ask: "What's our refund policy?"
        ↓
Retrieve: searches your docs
        ↓
Generate: writes the answer
```

That's the whole idea in two steps: **find** the relevant info, then **write** the answer using it. The AI isn't guessing from memory anymore — it's reading the real source first.

This is why a chatbot trained on your company's internal docs can answer questions about your exact policies, and why "chat with your PDF" tools work the way they do.

---

## 6. Machine Learning

Machine learning (ML) is the field that generative AI grew out of. The basic idea: instead of a human writing rules for every situation, the software **learns the rules itself** by looking at lots of examples.

| Traditional software | Machine learning |
|---|---|
| A human writes exact rules: "if X happens, do Y." | The program studies thousands of examples and figures out the pattern itself. |
| The program only does what it's explicitly told. | It applies the learned pattern to new, unseen cases. |

Example: instead of writing rules for what makes an email "spam," you show the model 50,000 labeled emails. It learns the pattern on its own — and gets better the more examples it sees.

Generative AI is one branch of this same tree. It takes those same pattern-learning ideas and scales them up massively, specifically to create new content instead of just recognizing it. Every concept in this post — agents, RAG, prompting — is built on this same foundation.

---

### 👋 Stay in touch

Six concepts, one stack. If you're building with AI, designing around it, or just trying to keep up — this is the vocabulary that gets you in the room.

**[Connect with me on LinkedIn →](https://www.linkedin.com/in/sundas-fatima-89b0a2415)**
