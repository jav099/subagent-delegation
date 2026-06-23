# Subagent delegation presentation
## Background and motivation
- Context windows, show graph of performance as context window fills up.
    - Benchmark results show accuracy dropping as input length grows, and the pattern holds across every major model family:
        - ![Gemini 2.5 Pro / 2.5 Flash / 2.0 Flash: score vs input length](study-results-1.png)
        - ![GPT-4.1 / 4.1 mini / 4.1 nano / 4 turbo / 4o: score vs input length](study-results-2.png)
        - ![Claude Opus 4 / Sonnet 4 / 3.7 / 3.5 / Haiku 3.5: score vs input length](study-results-3.png)
    - Same shape everywhere: more tokens in, lower scores out. This is the empirical basis for context rot.
- Show a diagram of what a no-delegation session with an agent looks like (system prompts, custom-instructions, file reads, greps, test output, conversation). First the agent must do certain tasks to understand the task, the codebase etc. All this information fills up the context window.
- Towards the later part of the conversation, the performance degrades. Parts of your system prompts and instructions start to be "forgotten" or "ignored" by the agent. The agent is not able to keep track of all the information it needs to perform well. This is commonly known as **context pollution** or **context rot**.
- this shows up as:
    - Forgotten instructions: conventions set early (style rules, "always do X") silently stop being followed.
    - Lost-in-the-middle: facts in the middle of a long context get far less attention than what's at the very start or very end
    - Stale or hallucinated file state: the agent "remembers" a file it read 40 messages ago, but the file has since changed, or it invents contents that were never there.
    - Goal drift: it loses the thread of the original objective and optimizes for the most recent message instead.
- Two options, you can either /compact or start a new session.
    - /compact is a way to summarize the conversation and reduce the context window size, but it may lose some information. This can be done manually, and it is also done automatically by Copilot, Claude etc.
    - Start a new session, but this means you lose all the context and have to start over. This is not ideal for long-running tasks or complex workflows.
- Third option, use subagents.
## Subagents
### What is a subagent?
- We usually refer to a subagent as a separate agent that is created by the main agent to handle a specific task or part of the workflow. The main agent can delegate tasks to the subagent, and the subagent can have its own context and specialized instructions. For example, a specialized reviewer agent, a specialized architect agent etc. We can use the "main" agent to delegate to subagents.
- Mental model: the main agent is a **manager/coordinator**, subagents are **workers/specialists**.
### How delegation actually works
- The mechanics:
    1. The main agent spawns a subagent with a focused prompt (as well as the specialized instructions for that agent if its a custom agent)
    2. The subagent runs in its own fresh context window. It does NOT inherit the main conversation, so the main agent must pass the context it needs (objective, relevant files, constraints).
    3. The subagent does the noisy heavy lifting in its own window: reads files, greps, runs tests, explores dead ends.
    4. The subagent returns one compact result, a summary, an answer, a diff, and then disappears.
- All the intermediate file reads, grep output, and false starts stay in the subagent's window and never touch the main one.
- Diagram callout: main agent timeline as a clean line; a subagent branches off, balloons with file reads / greps / test output, then collapses back to a single summary node on the main line.
- The main window stays small not because less work happened, but because the work happened somewhere else.
### Benefits of subagents
- Managing context window, show these side by side:
    - Show a diagram of what a no-delegation session with an agent looks like (system prompts, custom-instructions, file reads, greps, test output, conversation). 
    - Show a diagram of what a delegation session with an agent looks like (system prompts, main agent, subagent, subagent) Point is that we abstract away all the file reads, greps, output etc and so the main window is much cleaner, more focused and as a result can run for much longer.
- Specialization: Subagents can be designed to specialize in specific tasks or domains, allowing them to perform better than a generalist main agent. For example, a subagent that is specialized in code review can provide more detailed and accurate feedback than a generalist agent that is trying to do everything.
- Parallelism: independent subagents run concurrently, so three reviews (or three repro attempts) finish in roughly the wall-clock time of one. 
- Budgeting:
    - You can make specialized subagents use different models.
        - Match the model to the task: noisy, low-stakes work runs on cheap models; high-stakes reasoning runs on frontier models. A typical pipeline: Explore (cheap: haiku/sonnet) → Plan (frontier: opus) → Implement (mid: sonnet) → Review (frontier: opus).
    - In a non-unlimited-token world, this nets real benefits as far as cost.
- This way, we keep the main agent focused on requirements, decisions, and final outputs.
#### Example prompts of what this could look like:
```
Review this branch with parallel subagents. Spawn one subagent for security risks, one for test gaps, and one for maintainability. Wait for all three, then summarize the findings by category with file references.
```
### When not to use subagents
- Delegation is not free.
- The drawbacks:
    - Context-passing burden: subagents start blank, so you re-describe the objective, files, and constraints every time. For small tasks, writing the prompt costs more than the task.
    - Lossy hand-off (telephone game): you only get the subagent's summary. Nuance it saw but didn't report is gone.
    - Latency: spawning and waiting adds time; chaining agents serially stacks it up.
    - Cost can go UP: for trivial work, prompt overhead plus re-exploring from scratch burns more tokens than an inline answer.
    - Coordination complexity: you and the main agent have to synthesize results, resolve disagreements, and handle agents that fail or misunderstand.
    - Reduced visibility: you can't watch the work, so course-correcting mid-flight is harder.
- So skip delegation when:
    - The task is small or the files are already in context. Just do it.
    - The work is tightly iterative, where each step depends on the last and on the live conversation.
    - You need full fidelity, not a summary.
    - The task is the final decision itself (requirements, tradeoffs, user-facing answer).
- TLDR: delegate work that is self-contained and noisy. Keep work that is small, interactive, or central to the main thread.
### Real Chromium development example
- Bug investigation example:
    - I had a bug that I couldn't reproduce consistently, so I wanted to find a minimized consistent repro.
    - I had the main agent spawn 3 different subagents that each tried to reproduce the bug independently.
        - Each subagent did a lot of operations, reads, writes, using playwright and taking screenshots.
    - Once one of the subagents was able to find a minimized repro, it returned a summary of the steps and the repro case.
    - Then I had the main agent spawn an architect subagent to make a plan on how to fix it.
    - I looked briefly at the plan to make sure it mostly made sense.
    - Then spawned an engineer agent to implement the plan and run the tests.
    - Then spawned separate reviewer agents to review in parallel.

## Takeaways
- The main agent is a coordinator, not a worker. Protect its context window.
- Delegate work that is self-contained and noisy (exploration, repros, reviews, large refactors, implementation of accepted plans).
- Keep work that is small, tightly interactive, or central to the final decision inline.
- Fan out for speed; keep hand-offs structured to limit information loss.
- Inspired by the agents provided by `mai-agents` (engineer, architect, pm, researcher) i added the same agents but slightly modified to the `edge-developer-core` skill that we all have access to and is automatically enabled with `cr-copilot` and `edge-copilot`.
- As agent harnesses get better, some of these concerns will probably be abstracted away from us, but I am not sure if they will be able to go away entirely.
## References:
- https://www.trychroma.com/research/context-rot
- https://vercel.com/academy/build-ai-agent-harness/why-delegate
- https://vercel.com/academy/build-ai-agent-harness/explorer-subagent
- https://medium.com/@sathishkraju/claude-code-subagents-the-complete-guide-to-ai-agent-delegation-d0a9aba419d0
- https://openrouter.ai/blog/announcements/subagent-server-tool/
