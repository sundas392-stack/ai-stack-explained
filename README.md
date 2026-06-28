<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The AI Stack, Explained — A Field Guide</title>
<style>
  :root{
    --bg: #0a0a12;
    --bg-soft: #11111c;
    --purple: #8b5cf6;
    --pink: #ec4899;
    --cyan: #22d3ee;
    --text: #e8e6f0;
    --text-dim: #9b97ad;
    --line: rgba(255,255,255,0.08);
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    line-height:1.7;
    overflow-x:hidden;
  }
  .glow-field{
    position:fixed; inset:0; z-index:0; pointer-events:none;
    background:
      radial-gradient(circle at 15% 10%, rgba(139,92,246,0.18), transparent 40%),
      radial-gradient(circle at 85% 25%, rgba(236,72,153,0.14), transparent 45%),
      radial-gradient(circle at 50% 90%, rgba(34,211,238,0.12), transparent 40%);
  }
  .wrap{position:relative; z-index:1; max-width:760px; margin:0 auto; padding:0 24px;}

  header.hero{
    padding:100px 24px 70px;
    text-align:left;
    max-width:760px;
    margin:0 auto;
    position:relative; z-index:1;
  }
  .kicker{
    font-family: 'Courier New', monospace;
    font-size:13px;
    letter-spacing:0.15em;
    text-transform:uppercase;
    color:var(--cyan);
    display:inline-block;
    margin-bottom:18px;
    border:1px solid rgba(34,211,238,0.3);
    padding:5px 12px;
    border-radius:100px;
  }
  h1.title{
    font-size:clamp(2.2rem, 6vw, 3.6rem);
    font-weight:800;
    letter-spacing:-0.02em;
    line-height:1.08;
    background: linear-gradient(115deg, #fff 10%, var(--purple) 45%, var(--pink) 65%, var(--cyan) 95%);
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
    margin-bottom:22px;
  }
  .dek{
    font-size:1.15rem;
    color:var(--text-dim);
    max-width:560px;
  }
  .meta-row{
    display:flex; gap:18px; margin-top:34px; flex-wrap:wrap;
    font-size:13px; color:var(--text-dim); font-family:'Courier New',monospace;
  }
  .meta-row span{display:flex; align-items:center; gap:6px;}
  .dot{width:6px;height:6px;border-radius:50%; background:var(--pink); display:inline-block;}

  nav.toc{
    max-width:760px; margin:0 auto 60px; padding:0 24px;
    position:relative; z-index:1;
  }
  .toc-inner{
    border:1px solid var(--line);
    background:rgba(255,255,255,0.02);
    border-radius:14px;
    padding:22px 24px;
  }
  .toc-label{font-size:12px; text-transform:uppercase; letter-spacing:0.12em; color:var(--text-dim); margin-bottom:14px;}
  .toc-inner ol{list-style:none; counter-reset: toc;}
  .toc-inner li{counter-increment: toc; margin-bottom:10px; font-size:0.95rem;}
  .toc-inner li:last-child{margin-bottom:0;}
  .toc-inner li::before{
    content: counter(toc, decimal-leading-zero);
    color:var(--purple); font-family:'Courier New',monospace; margin-right:12px; font-size:0.85em;
  }
  .toc-inner a{color:var(--text-dim); text-decoration:none; transition:color .2s;}
  .toc-inner a:hover{color:var(--cyan);}

  main{position:relative; z-index:1;}
  section.topic{
    max-width:760px; margin:0 auto; padding:50px 24px;
    border-top:1px solid var(--line);
  }
  section.topic:first-of-type{border-top:none;}

  .topic-label{
    font-family:'Courier New', monospace;
    font-size:12px; letter-spacing:0.12em; text-transform:uppercase;
    margin-bottom:14px;
  }
  .topic-label.purple{color:var(--purple);}
  .topic-label.pink{color:var(--pink);}
  .topic-label.cyan{color:var(--cyan);}

  h2{
    font-size:clamp(1.5rem, 4vw, 2rem);
    font-weight:700;
    margin-bottom:18px;
    letter-spacing:-0.01em;
  }
  section.topic p{
    color: #cfccdb;
    margin-bottom:16px;
    font-size:1.02rem;
  }
  section.topic p:last-child{margin-bottom:0;}
  strong{color:#fff; font-weight:600;}

  .pull{
    border-left:2px solid var(--pink);
    padding-left:18px;
    margin:24px 0;
    font-size:1.05rem;
    color:#f1eef7;
    font-style:italic;
  }

  .grid-2{
    display:grid; grid-template-columns:1fr 1fr; gap:16px; margin:20px 0;
  }
  @media (max-width:600px){.grid-2{grid-template-columns:1fr;}}
  .card{
    border:1px solid var(--line);
    border-radius:12px;
    padding:18px 20px;
    background:rgba(255,255,255,0.02);
  }
  .card h4{font-size:0.95rem; margin-bottom:8px; color:#fff;}
  .card p{font-size:0.9rem; color:var(--text-dim); margin:0;}

  footer{
    max-width:760px; margin:0 auto; padding:60px 24px 100px;
    position:relative; z-index:1;
    border-top:1px solid var(--line);
    text-align:center;
  }
  footer p{color:var(--text-dim); font-size:0.95rem; margin-bottom:18px;}
  .cta{
    display:inline-block;
    padding:13px 28px;
    border-radius:100px;
    background:linear-gradient(115deg, var(--purple), var(--pink));
    color:#fff;
    text-decoration:none;
    font-weight:600;
    font-size:0.95rem;
    transition:transform .2s, box-shadow .2s;
  }
  .cta:hover{transform:translateY(-2px); box-shadow:0 10px 30px rgba(236,72,153,0.35);}

  ::selection{background:var(--purple); color:#fff;}

  /* ---- visual components ---- */
  .panel{
    border:1px solid var(--line);
    background:rgba(255,255,255,0.02);
    border-radius:14px;
    padding:24px 26px;
    margin:22px 0;
  }
  .panel-title{
    font-size:12px; text-transform:uppercase; letter-spacing:0.1em;
    color:var(--text-dim); margin-bottom:18px;
  }

  /* bar comparison */
  .bar-row{margin-bottom:16px;}
  .bar-row:last-child{margin-bottom:0;}
  .bar-label{
    display:flex; justify-content:space-between; font-size:0.88rem;
    color:#cfccdb; margin-bottom:6px;
  }
  .bar-label b{color:#fff;}
  .bar-track{height:8px; border-radius:6px; background:rgba(255,255,255,0.06); overflow:hidden;}
  .bar-fill{height:100%; border-radius:6px;}
  .bar-fill.gpt{background:linear-gradient(90deg, var(--cyan), #5ad1f0);}
  .bar-fill.gem{background:linear-gradient(90deg, var(--pink), var(--purple));}

  /* flow diagram */
  .flow{
    display:flex; align-items:center; gap:8px; flex-wrap:wrap;
    margin:22px 0;
  }
  .flow-step{
    flex:1 1 130px;
    border:1px solid var(--line);
    border-radius:12px;
    padding:16px 14px;
    text-align:center;
    background:rgba(255,255,255,0.02);
  }
  .flow-step .n{
    font-family:'Courier New',monospace; font-size:11px; color:var(--cyan);
    display:block; margin-bottom:6px;
  }
  .flow-step .l{font-size:0.88rem; font-weight:600; color:#fff;}
  .flow-arrow{color:var(--text-dim); font-size:1.2rem; flex:0 0 auto;}
  @media (max-width:600px){
    .flow{flex-direction:column;}
    .flow-arrow{transform:rotate(90deg);}
  }

  /* before/after split */
  .split{
    display:grid; grid-template-columns:1fr auto 1fr; gap:14px; align-items:center;
    margin:22px 0;
  }
  @media (max-width:600px){.split{grid-template-columns:1fr;}}
  .split-side{
    border:1px solid var(--line); border-radius:12px; padding:18px 18px;
    background:rgba(255,255,255,0.02);
  }
  .split-side h5{font-size:0.85rem; text-transform:uppercase; letter-spacing:0.06em; margin-bottom:10px;}
  .split-side.old h5{color:var(--text-dim);}
  .split-side.new h5{color:var(--cyan);}
  .split-side p{font-size:0.9rem; color:var(--text-dim); margin:0;}
  .split-vs{
    font-family:'Courier New',monospace; color:var(--pink); font-size:0.8rem;
    text-align:center;
  }

  .chip-row{display:flex; gap:10px; flex-wrap:wrap; margin:18px 0;}
  .chip{
    border:1px solid rgba(139,92,246,0.35);
    background:rgba(139,92,246,0.08);
    color:#d8c9ff;
    font-size:0.82rem;
    padding:7px 14px;
    border-radius:100px;
    font-family:'Courier New',monospace;
  }

  figcaption{
    font-size:0.8rem; color:var(--text-dim); text-align:center; margin-top:10px;
  }
</style>
</head>
<body>

<div class="glow-field"></div>

<header class="hero">
  <span class="kicker">Field Notes / AI Literacy</span>
  <h1 class="title">The AI Stack,<br>Explained</h1>
  <p class="dek">Six concepts that come up in nearly every conversation about modern AI — broken down plainly, in the order you'd actually need them.</p>
  <div class="meta-row">
    <span><span class="dot"></span> 6 topics</span>
    <span><span class="dot" style="background:var(--cyan)"></span> ~9 min read</span>
    <span><span class="dot" style="background:var(--purple)"></span> Updated June 2026</span>
  </div>
</header>

<nav class="toc">
  <div class="toc-inner">
    <div class="toc-label">In this piece</div>
    <ol>
      <li><a href="#genai">What is Generative AI?</a></li>
      <li><a href="#chatgpt-gemini">ChatGPT vs Gemini</a></li>
      <li><a href="#prompt-engineering">Prompt Engineering</a></li>
      <li><a href="#ai-agents">AI Agents</a></li>
      <li><a href="#rag">RAG</a></li>
      <li><a href="#ml">Machine Learning</a></li>
    </ol>
  </div>
</nav>

<main>

  <section class="topic" id="genai">
    <div class="topic-label purple">01 — Foundations</div>
    <h2>What is Generative AI?</h2>
    <p>Generative AI is AI that <strong>creates new things</strong> — instead of just sorting or analyzing things that already exist.</p>
    <p>Old-school AI could look at a photo and tell you "that's a cat." Generative AI can look at the word "cat" and draw you a brand-new photo of one that's never existed before. That's the whole shift in one sentence.</p>
    <div class="chip-row">
      <span class="chip">✍️ Text</span>
      <span class="chip">🖼️ Images</span>
      <span class="chip">🎵 Audio</span>
      <span class="chip">🎬 Video</span>
      <span class="chip">💻 Code</span>
    </div>
    <p>It learns by reading or viewing millions of examples — books, articles, photos — and picking up the patterns: grammar, style, how a sentence usually ends, what a face usually looks like. Then, when you ask it something, it builds a new answer piece by piece based on those patterns.</p>
    <div class="pull">Think of it less as "the machine is thinking" and more as "the machine has seen enough examples to make a really good guess."</div>
    <p>This is the umbrella everything else in this post lives under. ChatGPT, Gemini, Midjourney, and your coding assistant are all generative AI — just trained for different jobs.</p>
  </section>

  <section class="topic" id="chatgpt-gemini">
    <div class="topic-label pink">02 — Comparison</div>
    <h2>ChatGPT vs Gemini</h2>
    <p>Both are excellent general-purpose AI assistants in 2026. They're just good at different things — so the "winner" depends on what you actually need it for, not on who's smarter.</p>

    <div class="panel">
      <div class="panel-title">Strength by category (relative, not absolute)</div>
      <div class="bar-row">
        <div class="bar-label"><span>Writing &amp; reasoning</span><b>ChatGPT</b></div>
        <div class="bar-track"><div class="bar-fill gpt" style="width:88%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-label"><span>Coding &amp; autonomous tasks</span><b>ChatGPT</b></div>
        <div class="bar-track"><div class="bar-fill gpt" style="width:82%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-label"><span>Photos, video &amp; audio understanding</span><b>Gemini</b></div>
        <div class="bar-track"><div class="bar-fill gem" style="width:90%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-label"><span>Handling huge documents at once</span><b>Gemini</b></div>
        <div class="bar-track"><div class="bar-fill gem" style="width:95%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-label"><span>Google Workspace integration</span><b>Gemini</b></div>
        <div class="bar-track"><div class="bar-fill gem" style="width:98%"></div></div>
      </div>
    </div>

    <p>In plain words:</p>
    <div class="grid-2">
      <div class="card">
        <h4>Pick ChatGPT if...</h4>
        <p>You write a lot, code a lot, or want an assistant that can take over your desktop and run tasks on its own.</p>
      </div>
      <div class="card">
        <h4>Pick Gemini if...</h4>
        <p>You live in Gmail/Docs/Drive, need to feed it huge files at once, or want it to "watch" a video and explain it.</p>
      </div>
    </div>
    <p>Plenty of people just use both, switching depending on the task instead of picking one for life.</p>
  </section>

  <section class="topic" id="prompt-engineering">
    <div class="topic-label cyan">03 — Skill</div>
    <h2>Prompt Engineering</h2>
    <p>Prompt engineering just means: writing your request to an AI in a way that gets you a better answer. It's less "coding" and more "explaining clearly" — the same skill as giving good instructions to a new employee.</p>
    <p>A few tricks that consistently work better:</p>
    <div class="grid-2">
      <div class="card">
        <h4>Be specific</h4>
        <p>Vague asks get vague answers. State the format, length, and audience you want.</p>
      </div>
      <div class="card">
        <h4>Show examples</h4>
        <p>One or two examples of the output you want often beat a paragraph of instructions.</p>
      </div>
      <div class="card">
        <h4>Ask for steps</h4>
        <p>Inviting the model to reason step-by-step improves accuracy on harder problems.</p>
      </div>
      <div class="card">
        <h4>Iterate</h4>
        <p>Treat the first response as a draft. Refine the prompt instead of accepting a weak answer.</p>
      </div>
    </div>
    <p>As AI gets better at guessing what you mean, prompting is less about "tricking" it and more about communicating clearly — which, conveniently, is a skill that helps everywhere else too.</p>
  </section>

  <section class="topic" id="ai-agents">
    <div class="topic-label purple">04 — Systems</div>
    <h2>AI Agents</h2>
    <p>A regular chatbot gives you <em>advice</em>. An AI agent actually <em>does the thing</em>.</p>
    <p>Ask a chatbot to book a flight, and it'll tell you how. Ask an agent, and it can open a browser, search for flights, fill in the form, and finish the booking — checking its own work as it goes.</p>

    <div class="panel">
      <div class="panel-title">How an agent works, step by step</div>
      <div class="flow">
        <div class="flow-step"><span class="n">01</span><span class="l">Look</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">02</span><span class="l">Plan</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">03</span><span class="l">Act</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">04</span><span class="l">Check</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">05</span><span class="l">Repeat</span></div>
      </div>
    </div>

    <div class="pull">An agent is a model with hands — and increasingly, the sense to stop and ask before using them.</div>
    <p>This is the big direction AI is heading in right now: not just smarter answers, but AI that can reliably finish multi-step jobs on its own.</p>
  </section>

  <section class="topic" id="rag">
    <div class="topic-label pink">05 — Architecture</div>
    <h2>RAG (Retrieval-Augmented Generation)</h2>
    <p>An AI model only knows what it was trained on — and that knowledge gets old fast. RAG is the fix: instead of relying only on memory, the AI is allowed to <strong>look something up</strong> before it answers you.</p>

    <div class="panel">
      <div class="panel-title">What happens when you ask a question</div>
      <div class="flow">
        <div class="flow-step"><span class="n">YOU ASK</span><span class="l">"What's our refund policy?"</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">RETRIEVE</span><span class="l">Searches your docs</span></div>
        <div class="flow-arrow">→</div>
        <div class="flow-step"><span class="n">GENERATE</span><span class="l">Writes the answer</span></div>
      </div>
    </div>

    <p>That's the whole idea in two steps: <strong>find</strong> the relevant info, then <strong>write</strong> the answer using it. The AI isn't guessing from memory anymore — it's reading the real source first.</p>
    <p>This is why a chatbot trained on your company's internal docs can answer questions about your exact policies, and why "chat with your PDF" tools work the way they do.</p>
  </section>

  <section class="topic" id="ml">
    <div class="topic-label cyan">06 — Origin</div>
    <h2>Machine Learning</h2>
    <p>Machine learning (ML) is the field that generative AI grew out of. The basic idea: instead of a human writing rules for every situation, the software <strong>learns the rules itself</strong> by looking at lots of examples.</p>

    <div class="split">
      <div class="split-side old">
        <h5>Traditional software</h5>
        <p>A human writes exact rules: "if X happens, do Y." The program only does what it's explicitly told.</p>
      </div>
      <div class="split-vs">VS</div>
      <div class="split-side new">
        <h5>Machine learning</h5>
        <p>The program studies thousands of examples and figures out the pattern itself, then applies it to new cases.</p>
      </div>
    </div>

    <p>Example: instead of writing rules for what makes an email "spam," you show the model 50,000 labeled emails. It learns the pattern on its own — and gets better the more examples it sees.</p>
    <p>Generative AI is one branch of this same tree. It takes those same pattern-learning ideas and scales them up massively, specifically to create new content instead of just recognizing it. Every concept in this post — agents, RAG, prompting — is built on this same foundation.</p>
  </section>

</main>

<footer>
  <p>Six concepts, one stack. If you're building with AI, design around it, or just trying to keep up — this is the vocabulary that gets you in the room.</p>
  <a class="cta" href="https://www.linkedin.com/in/sundas-fatima-89b0a2415" target="_blank" rel="noopener">Connect on LinkedIn →</a>
</footer>

</body>
</html># ai-stack-explained