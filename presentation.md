# Subagent Delegation — slide text

> 1:1 text content of `presentation.html`. This file holds **only the titles and text** of each
> slide (no diagram markup). Edit wording here, then ask Copilot to update `presentation.html` to
> match. The two files must always stay in sync.

---

## Slide 1 — Title

- Title: **Subagent Delegation**
- Presenter: Javier Contreras

---

## Slide 3 — Context rot (the evidence)

- Title: As context grows, performance drops
- Images: GPT-4.1 / 4.1 mini / 4.1 nano / 4 turbo / 4o · Claude Opus 4 / Sonnet 4 / 3.7 / 3.5 / Haiku 3.5

---

## Slide 4 — What fills the window

- Title: One agent, one ever-growing context
- Body: Before it does any real work, the agent must understand the task and the codebase. All of that loads into a single context window.
- Diagram labels: System prompt · Custom instructions · You: build feature · File reads · Greps · You: tweak it · Test output · Conversation · … (grows every turn)

---

## Slide 5 — Context pollution / rot

- Title: Context pollution / context rot
- Body: Late in a long conversation, performance degrades. It surfaces in four ways:
    - Forgotten instructions — conventions set early (style rules, "always do X") silently stop being followed.
    - Lost-in-the-middle — facts in the middle of a long context get far less attention than the start or the end.
    - Stale or hallucinated state — it "remembers" a file it read 40 messages ago that has since changed, or invents contents that were never there.
    - Goal drift — it loses focus on the original objective.
- Tips:
    - /context See this session's context usage.
    - /compact Compact the session's context window.

---

## Slide 6 — Two usual fixes

- Title: Two usual fixes, neither optimal
- Option A — /compact: Summarize the conversation to shrink the context. Manual, and also automatic in Copilot, Claude, etc. But it can drop information.
- Option B — New session: A clean window, but you lose all context and start over. Bad for long-running or complex work.
- Punchline: Third option → use subagents.

---

## Slide 8 — What is a subagent?

- Title: What is a subagent?
- Body: A separate agent the main agent creates to handle a specific task. It runs **isolated** with its own context and can carry specialized instructions, for example a specialized reviewer or architect.
- Anatomy: The main agent (coordinator) **spawns** a subagent that runs isolated with its own context window, specialized instructions, and one focused task, then returns **one result**. Specialty examples: reviewer, architect, explorer.

---

## Slide 9 — How delegation actually works

- Title: How delegation actually works
- Steps:

The main agent spawns a subagent with a focused prompt. It runs in a fresh context window that doesn't inherit the main conversation, so the main agent hands it the objective, files, and constraints. It does the noisy heavy lifting: reads, greps, tests, dead ends. It returns one compact result (a summary, answer, or diff), then disappears.

---

## Slide 10 — The work happens somewhere else

- Title: The work happens somewhere else
- Diagram: The main agent is a clean timeline. A subagent branches off, balloons with file reads / greps / test output, then collapses back to a single summary node on the main line.

---

## Slide 11 — Benefit: context management

- Kicker: Benefit · 01
- Title: A cleaner, longer-lived main window
- Left — No delegation: one tall window where the agent runs the whole workflow; user messages, file reads, greps, file writes, edits, and test output all pile into the same window until it nears the limit.
- Right — With delegation: a small main window (system, custom instructions, the user messages, and returned summaries) sits next to three subagent windows (planner, builder, reviewer) that absorb the heavy reads, writes, and test output, so the main window stays small.

---

## Slide 12 — Benefit: specialization

- Kicker: Benefit · 02
- Title: Specialization
- Body: Subagents can be designed to specialize in a task or domain, so they can outperform and can give different perspectives than a generalist main agent.

---

## Slide 13 — Benefit: parallelism

- Kicker: Benefit · 03
- Title: Parallelism
- Body: Independent subagents run concurrently. Three reviews (or three repro attempts) finish in roughly the time of one.

---

## Slide 14 — Benefit: budgeting

- Kicker: Benefit · 04
- Title: Budgeting: match the model to the task
- Body: Specialized subagents can use different models. "Easier" work runs on cheap models; "harder" work runs on frontier models. In a non-unlimited-token world, this nets real cost benefits.
- Pipeline: Explore (cheap: haiku/sonnet) → Plan (frontier: opus) → Implement (mid: sonnet) → Review (frontier: opus)

---

## Slide 15 — Example prompt

- Title: What this looks like as a prompt
- Code (parallel review): Review this branch with parallel subagents. Spawn one subagent for security risks, one for test gaps, and one for maintainability. Wait for all three, then summarize the findings by category with file references.
- Code (build, then review): Spawn an engineer to implement the plan. Then spawn an engineer, an architect, and a blink expert to review the implementation.
- Tip: Make this a skill.

---

## Slide 15b — Custom agents

- Title: Or define your own custom agents
- Body: One step past a skill: a custom agent is a reusable specialist with its own instructions, tools, and model. The main agent hands it the matching work.
- Example agent: blink-layout-expert (reviewer) · model: opus (frontier) · knows: LayoutNG, fragmentation, flex & grid internals · reviews: layout CLs for correctness, invalidation, and performance regressions

---

## Slide 16 — When not to: drawbacks

- Kicker: Tradeoffs
- Title: Delegation is not free
- Drawbacks:
    - Context-passing burden — subagents start blank; you re-supply the objective, files, and constraints each time.
    - Lossy hand-off — you get only the summary. Nuance it saw but didn't report is gone.
    - Latency — spawning and waiting adds time; serial chains stack it up.
    - Cost can go UP — for trivial work, prompt overhead plus re-exploring burns more tokens than answering inline.
    - Coordination complexity — you synthesize results, resolve disagreements, and handle agents that fail.
    - Reduced visibility — you can't watch the work, so course-correcting mid-flight is harder.

---

## Slide 17 — When to skip it

- Title: When to skip it
- Skip delegation when:
    - The task is small or the files are already in context. Just do it.
    - The work is tightly iterative, where each step depends on the last and on the live conversation.
    - You need full fidelity, not a summary.
    - The task is the final decision itself (requirements, tradeoffs, user-facing answer).
- TLDR: Delegate work that is self-contained and noisy. Keep work that is small, interactive, or central to the main thread.

---

## Slide 18 — Real Chromium example

- Title: A real Chromium bug investigation
- Steps:
    - A bug I couldn't reproduce consistently. I wanted a minimized, consistent repro.
    - The main agent spawned 3 subagents that each tried to reproduce the bug independently. Each one did lots of reads, writes, Playwright interactions, and screenshots.
    - One subagent found a minimized repro and returned a summary of the steps and the repro case.
    - The main agent spawned an architect subagent to plan the fix. I skimmed the plan to make sure it mostly made sense.
    - Then an engineer agent implemented the plan and ran the tests.
    - Then separate reviewer agents reviewed in parallel.

---

## Slide 19 — Takeaways

- Title: Takeaways
- Points:
    - The main agent is a coordinator, not a worker. Protect its context window.
    - Delegate work that is self-contained and noisy (exploration, repros, reviews, large refactors, implementing accepted plans).
    - Keep work that is small, tightly interactive, or central to the final decision inline.
    - Fan out for speed; keep hand-offs structured to limit information loss.
- Footnote: Inspired by the agents in `mai-agents` (engineer, architect, pm, researcher). I added similar agents, slightly modified, to the `edge-developer-core` skill, auto-enabled with `cr-copilot` and `edge-copilot`.
As agent harnesses improve, some of these concerns get abstracted away, but probably not entirely.

---

## Slide 20 — References

- Title: References
- Links:
    - Chroma Research — Context Rot: How Increasing Input Tokens Impacts LLM Performance — https://www.trychroma.com/research/context-rot
    - Vercel Academy — Build an AI Agent Harness: Why Delegate — https://vercel.com/academy/build-ai-agent-harness/why-delegate
    - Vercel Academy — Build an AI Agent Harness: The Explorer Subagent — https://vercel.com/academy/build-ai-agent-harness/explorer-subagent
    - Sathish K. Raju — Claude Code Subagents: The Complete Guide to AI Agent Delegation — https://medium.com/@sathishkraju/claude-code-subagents-the-complete-guide-to-ai-agent-delegation-d0a9aba419d0
    - OpenRouter — Subagent Server Tool — https://openrouter.ai/blog/announcements/subagent-server-tool/