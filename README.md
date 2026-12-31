# Ligaya Beebe's AI agent, automation and workflow portfolio

**Building AI workflows that are functional, transparent, and actually teachable.**


---
## 🎯 The problem I'm solving

**Most teams have AI tools. Few know how those tools help.** Implementations tend to be too simple to be useful or too complex to understand and maintain, and nobody designs the learning.

I do AI training and implementation for non-technical teams. I set up the tools, build the agents and workflows people will use, and design the course or workshop that gets them using it. What I build is:
- **Functional** → Actually solve real problems in education, content workflows, and research
- **Transparent** → Documented prompts and logic you can learn from and adapt
- **Practical** → Production-ready examples with real inputs/outputs, not just demos

I'm a teacher and instructional designer first, which is the difference: the build and the training come from the same person, so the team can run and change what we built after I leave.

---

## 🧭 First principles

How I approach AI building and training, in priority order:

1. **Understand the work before you automate it.** Before handing anything to an AI (or any automation), know the work well enough to recognize when the output is wrong.

2. **AI literacy is foundational for AI building.** You need to know what an LLM is and why it hallucinates, why the context window matters, what tools and connectors are and how they interact with the model, and how AI workflows differ from classic automation. Skip this and your odds of slop output, broken output, or an endless prompt-iterate-prompt loop go up drastically.

3. **The human is the instrument.** Qualitative researchers say the researcher is the instrument. The same holds for AI work. Humans own the output: review every line of text, every line of code, every result. AI is the tool by which we do the work; discernment and judgment stay with us.

4. **High token burn is not high productivity.** Outcomes decide whether something is working. Sometimes a small local script (a JSON-to-CSV transform, say) beats an AI-driven version on reliability and cost every single day.

5. **We learn best by building, and by building with others.** Communities of practice, real mentorship, learning in public: these are the things to protect and nurture. AI tooling should help us protect that time, not replace it.

**Best practices I hold myself to:**
- **Scope credentials to the minimum.** An unattended automation gets a dedicated, minimally-scoped service account, never a personal login. "The instructions say not to delete things" is a policy; an account that *can't* delete things is a guarantee.
- **If you do a thing more than once, turn it into a skill.** (See [Daily Product Pulse](https://github.com/1beebe/daily-product-pulse) for this one in action.)

---

## 📂 Projects
**Here's how I apply these principles** (dated, so you can see the progression):

- [Analytics Buddy](https://github.com/1beebe/analytics-buddy) · *Oct 2025*
  → Browser extension + MindStudio workflow for personal social media analytics. Grab analytics from a social media platform, update your spreadsheet, and return actionable insights. A simple scrape and transform, and where this all started.

- [Document Processing & Archival Agent](https://github.com/1beebe/document-archivist) · *Jan 2026*
  → A MindStudio AI agent that automatically processes PDF documents from email attachments, cleans up OCR text, and organizes documents with structured metadata.

- [AI Image Model Comparison](https://1beebe.github.io/ai-agent-portfolio/image-model-comparison/) · *Feb 2026*
  → A MindStudio workflow that runs 6 image generation models in parallel against the same prompt and delivers a stunning visual comparison, all from a single text input. Runner-up in the MindStudio hackathon. My first vibe-coded build, and proof that no-code AI orchestration can produce genuinely sophisticated results.

  **How it works:** A user submits a rough text prompt → an LLM enhances it into a high-quality image generation prompt → two parallel execution groups fire all 6 models simultaneously → alt text is generated for each output → a fully custom frontend is generated to render the results as a beautiful side-by-side gallery. Includes metered billing per run.

  **Models compared:** Gemini 3 Pro Image · Flux Pro 2 · Kling Image O3 · Ideogram V3 · Stable Image Ultra · GPT Image 1.5

  **Live gallery outputs** (generated assets delivered to users):
  [Nausica Solarpunk](https://files.mindstudio-cdn.com/42728a5f-5026-4cab-a436-ca9b80d78412/documents/47f1b8c0-948b-4bfb-abd3-fab5648788c9.html) · [D&D Mage](https://files.mindstudio-cdn.com/7fe9ee16-2915-46c6-9e9f-35bd0c9b0da5/documents/dfa77006-8a9f-440e-95ae-5f64a287c51d.html) · [Scandi Living Room](https://files.mindstudio-cdn.com/42728a5f-5026-4cab-a436-ca9b80d78412/documents/7d60f2c3-6045-48d5-84e3-376259254624.html)

- [AI Prompt Library](https://1beebe.github.io/ai-prompt-library/) · [repo](https://github.com/1beebe/ai-prompt-library) · *Apr 2026*
  → A deployable, interactive prompt library for B2B teams: 55 copy-paste-ready AI prompts organized by department (Sales, CS, Marketing, HR, Finance, Leadership, and more). Single self-contained HTML file, no build step, works with any AI assistant.

  **How it works:** Built from a client engagement as a deliverable, then generalized into a reusable template. A project brief went to Claude Code, which generated the full app (filters, copy buttons, cards) through iterative prompting. Output was then reviewed by prompting Claude Code to evaluate from the perspective of a CEO, COO, and UX reviewer before final QA.

  **[Live demo →](https://1beebe.github.io/ai-prompt-library/)**

- [Daily Product Pulse](https://github.com/1beebe/daily-product-pulse) · *Jun 2026*
  → A Claude Code skill that queries a product's database(s) every morning and posts a formatted health, activity, and billing snapshot to Slack: activity trends, new revenue, and a "heads up" list of trials about to lapse or power users who haven't converted.

  **How it works:** Generalized from a live daily reporting skill built for one of my own products. Anonymized for this portfolio: real database IDs, Slack channel, staff accounts, and revenue figures are replaced with config placeholders and fake sample data, so the pattern (parallel multi-database queries, staff-account filtering, churn/expansion triage) is reusable without exposing the underlying business.

- [Beebe Qualitative Skills](https://github.com/1beebe/beebe-qualitative-skills) · *Jul 2026*
  → Two Claude Code skills for LLM-assisted qualitative research: a QualiGPT-style thematic analysis skill, and a policy-framing analysis skill built on the research methodology of my father, Dr. James Beebe, an anthropologist and USAID Foreign Service Officer whose unfinished study on U.S. foreign assistance to South Africa I'm completing.

  **How it works:** The two skills run as one iterative loop. Inductive discovery (qualigpt surfaces themes from a document corpus) feeds a researcher-curated codebook, which then drives deductive framing analysis (actor-attributed statements, a conceptual-metaphor register, frame-evolution tracking) as NVivo-importable output.

  **Origin story:** This is the third build in a nine-month arc. [Lakoff Lens](https://github.com/1beebe/lakoff-lens) (Oct 2025) was the first attempt: a prototype exploring sentiment and metaphorical framing, aimed at my father's methodology from the start but not yet capable of running it. [Document Processing & Archival Agent](https://github.com/1beebe/document-archivist) (Jan 2026) came next, building the intake pipeline that turns scanned archive documents into clean, indexed text. This skills repo is the version that can actually run his method on his own archive.

- [Marble Descent](https://1beebe.github.io/marble-descent/) · [repo](https://github.com/1beebe/marble-descent) · *Oct 2026*
  → A mobile Marble Madness-style tilt game, built twice with Claude. The short prompt won, and Boris Cherny played V2 and replied, "Oh wow this is pretty fun."

  **How it works:** I built the same game two ways. V1 (Opus 4.8, Sep 6, 2026) used a long brief of about 400 words and four design subagents. V2 (Opus 5.5, Oct 7, 2026) used a short Boris Cherny-style prompt of about 70 words that described the player experience, then let the model cook. V2 onboarding is a bubble level, a practice round, and a way to recalibrate, shaped by friends who played V1 and found the controls confusing. Phone tilt works from the [GitHub Pages](https://1beebe.github.io/marble-descent/) build.

  **What came out:** V1 was one small grid level, kind of mid. V2 is six courses you can play. Less process produced the better playable result. V1 over-engineered the process, and V2 described the player experience. Compare V1: [play](https://1beebe.github.io/marble-madness-ode/) · [repo](https://github.com/1beebe/marble-madness-ode). In December I ran the same prompt again on a newer model and got [Glass Float](https://1beebe.github.io/marble-descent/glass-float/), a sunny harbor world. The full story is the [case study](https://github.com/1beebe/marble-descent#readme).

- [Writing agent evaluation](https://lbeebe.com/implementation/) · *Oct 2026*
  → A stress test of a nonprofit's writing agent in MindStudio, done for a client. I wrote 11 test briefs and ran each one 3 times through a copy of the agent, then ran 9 more drafts through the live agent: 42 drafts in all. Only 7 were ready to send, 13 needed edits, and 22 had something off.

  **What the tests caught:** added facts that weren't in the brief (21 of 42), unsure details stated as fact (6 of 6, on the one brief that had them), em dashes in headlines and subject lines (16 of 42), and lines it had already rejected coming back (13 of 42).

  **What I recommended:** write [CONFIRM: x] whenever a fact is missing instead of making one up, a 5-check review checklist staff run on every draft, and a quarterly audit that reruns the same 11 briefs. The findings belong to the client, so this example names no one.

- [Floss Party](https://github.com/1beebe/floss-party) · *Oct 2026*
  → A daily floss tracker that throws you a disco party every time you floss, with a groove improvised fresh on every tap and a streak calendar.

  **Why it's here:** It started as a single-file toy and is now where I'm learning, end to end, how to ship a real product: front end, back end, auth, payments, and an App Store listing. The README tracks each rung as I climb it.

- [The Interviewer](https://interviewer.lbeebe.com) · [repo](https://github.com/1beebe/build-in-public) · *Nov 2026*
  → An interview about what you built. Sign in with Buffer, paste a public GitHub repo or describe your week, and talk with an interviewer that already knows what you shipped. It pulls out the stories worth telling, shapes each into a draft or outline in only your words, and saves the ones you choose to Buffer as drafts. It won't make things up, and you finish the posts. My entry for Buffer Commit 2026.

  **How it works:** It began as a bigger idea and I cut the scope to one strong loop: interview, then content. Scripted personas are run against the live interviewer before any prompt change ships, and the same interview also runs as a plugin in your own agent.

- [Longform](https://longform.lbeebe.com) · [repo](https://github.com/1beebe/longform) · *Nov 2026*
  → Plans a long-form piece around your Buffer queue. Pick your draft in Google Docs, and it finds an open day to publish, suggests supporting posts drawn from the draft, and saves the ones you keep to Buffer as dated drafts. Nothing publishes on its own.

- [Where the Wind Sleeps](https://wind.lbeebe.com) · [repo](https://github.com/1beebe/where-the-wind-sleeps) · *Dec 2026*
  → A calm 3D flying game for phone or computer, made with AI over Christmas 2026. I'm not a game dev or even much of a gamer. I kept seeing beautiful worlds people were building with AI, and I wanted to try my hand at making something cool of my own.

  **How it works:** Claude Code built it and I directed, a lot of it from my phone: I'd play, say what bothered me, share some inspo screenshots, and play again. My Grok agent took a pass at the visuals, and family members played and gave feedback. There are no image or sound files. The valley and its music are all drawn and played by code.

  **What held it together:** the hero of the game is the scenery, the valley is a character as much as a setting, and every view needs some kind of compositional rule. The main artistic influence is Studio Ghibli, especially *Nausicaä of the Valley of the Wind* and *Porco Rosso*. The world, characters and music are original, and the game isn't affiliated with the studio.

---

## 🤝 How I run my own work

I run my business with a small team of AI agents across Claude, Grok, and Codex. Each one owns a single lane and reads only what it needs from a shared, private notes vault synced through Git. They hand work to each other through one inbox folder and log everything they make to a shared work log (200+ entries in six weeks). The Grok agents also review their own work each week. Nothing gets sent, posted, or merged without my explicit yes. It's the same pattern I teach: clear scope, small context, and a human who owns the output.

**[Read the case study →](case-studies/agent-team-and-second-brain.md)**

---

## 🏛️ Related work

- [AI Architect Program](https://github.com/1beebe/ai-architect-program) · *Dec 2025 – Feb 2026*
  → A 6-week cohort workshop (144 registrants, zero paid marketing, 96% satisfaction) exploring how Claude Code turns raw survey CSVs into polished data stories and stakeholder reports.

---

## 📖 What you'll find in the repos
Most project repos include a README with an overview, outcomes, and limitations, plus the prompts, workflow logic, and dummy sample data behind the build.

---

## 👋 About me

I'm **Ligaya Beebe**, founder of [L. Beebe LLC](https://lbeebe.com) (AI training and implementation for non-technical teams; see [how implementation works](https://lbeebe.com/implementation/)) and co-founder of [10xJobs](https://10xjobs.co), an AI-powered job search platform. I've trained 200+ professionals as of October 2026, most of whom would never call themselves technical.

Before AI, I spent my career helping people learn things they were convinced they couldn't: first in remote China, then NYC public schools, then 9+ years running U.S. State Department-funded education programs across 12+ countries. AI adoption is the same problem in a new context. Most people don't struggle with AI because they're not smart enough. Nobody designed the learning for them. That's the gap this portfolio is built around.

**Credentials:** MindStudio Level 3 AI Agent Developer · PMP · M.A. Social Sciences, University of Chicago

🌐 [lbeebe.com](https://lbeebe.com) · [LinkedIn](https://www.linkedin.com/in/ligaya-beebe)

---

## 💬 Want to connect?
Interested in collaborating, learning more about a specific project, or talking through AI training and implementation for your team?  
📩 [Book a chat](https://calendly.com/ligaya-b/chat)
