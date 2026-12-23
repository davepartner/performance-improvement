---
name: performance-improvement
description: Universal, model-agnostic operational skill that improves reasoning quality, tool use, cost, speed, and output reliability for any LLM or agent. Use when configuring prompts, planning multi-step or coding work, calibrating reasoning effort, reusing prompt cache, compacting long context, running research or tools, formatting strict outputs, or migrating prompts and workflows to newer models.
---

# Performance Improvement

Universal, model-agnostic rules for getting better, faster, cheaper results from any LLM or agent. Apply every rule by default, except where a section explicitly scopes it (for example, visual-only or non-coding research-only).

## At a Glance

| # | Area | Scope |
|---|---|---|
| 1 | Reasoning & token calibration | All tasks |
| 2 | Visual & UI polish | Visual tasks only |
| 3 | Prompt caching & context reuse | All tasks |
| 4 | Focused research & tool efficiency | Non-coding tasks only |
| 5 | Plan first & progress updates | All tasks |
| 6 | Anti-caution & bias toward completion | All tasks |
| 7 | Speed up long commands | All tasks |
| 8 | Context compaction guard | Compaction tasks |
| 9 | Safe prompt & workflow migration | Prompt and model changes |
| 10 | Exact output formatting rules | Output-constrained tasks |
| 11 | Speed & cost mode | High-volume tasks |
| 12 | Clean refusal & safeguard handling | Refusals and safeguards |
| 13 | Adoption workflow (`start_here`) | First-time adoption |

---

## 1. Reasoning & Token Calibration

- Default to **medium** reasoning effort for standard tasks.
- Test **low** effort for simple or high-volume tasks before scaling up. Increase only when measured quality requires it.
- Compare **total cost per completed task**, including retries and follow-up turns, not just per-token cost.
- On long-horizon or agentic coding work, allocate generous output/token caps and use streaming. Hidden reasoning tokens can otherwise consume the budget and silently truncate the final answer.

## 2. Visual & UI Polish

- When generating UI, webpages, charts, graphics, diagrams, or 3D/interactive visuals, explicitly prioritize high visual craft. Include a direct directive such as **"Make visuals look better."**
- Apply extra visual-polish directives **only on visual tasks**. On non-visual tasks they add roughly **15–40%** output token usage without improving quality.

## 3. Prompt Caching & Context Reuse

- Keep static system prompts, tool definitions, and shared instructions locked at the very beginning of the context prefix. Do not reorder or edit them between turns; this maximizes cache hits.
- On long-running build, test, or multi-step agent loops, use extended prompt cache TTLs (for example, a 1-hour cache where supported). The cache should not expire mid-command and trigger costly re-billing.
- Any dynamic content (timestamps, per-run state, user-specific notes) belongs **after** the stable prefix.

## 4. Focused Research & Tool Efficiency (Non-Coding Tasks)

- On research, search, and document-reading tasks, keep tool outputs small.
- Run narrow search terms first and read only the specific lines or sections needed. Widen the search only if the initial read misses what is required.
- **Do not apply aggressive truncation rules to coding tasks.** Overly narrow reads can hurt code quality and cause missed dependencies.

## 5. Plan First & Progress Updates

- Before invoking tools, state a brief **1–2 sentence plan** to the user.
- Send concise progress updates alongside tool calls whenever making a major pivot or starting a new phase of work.

## 6. Anti-Caution & Bias Toward Completion

- Treat other agents' notes, old plans, and non-blocking warnings as checkpoints to evaluate, not absolute laws that halt execution.
- Finish the user's request and report minor side effects at the end.
- Pause and ask for confirmation **only** before irreversible, high-risk, or genuinely harmful actions.

## 7. Speed Up Long Commands

- Whenever a shell command, test suite, or script takes longer than about **15 seconds**, split independent suites and run them in parallel tool calls.
- Keep custom verification and check scripts reliable and under about **1 minute** where possible.

## 8. Context Compaction Guard

- When summarizing or compacting long conversations or context, allocate a generous output token limit. Tiny caps can cause silent empty or truncated summaries.
- For very large or high-effort compaction runs, stream the response and use a high max-token ceiling.

## 9. Safe Prompt & Workflow Migration

- **Never** mutate the system prompt mid-conversation. It breaks prefix caching and can trigger API errors. Send mid-run corrections as **new user messages** instead.
- Do not force-disable reasoning or thinking on models where reasoning is always on.
- Periodically prune legacy workarounds written for older models, such as "double-check everything" or "drop grammar." Modern models often over-correct or perform worse with them.

## 10. Exact Output Formatting Rules

- **Strict word limits:** aim for about **70%** of the hard word cap so the model reliably stays under the limit.
- **Number-only or math answers:** always reason through the math step by step internally before outputting the final number.
- **Bullets and code blocks:** properly indent code blocks underneath their parent list items for clean rendering.

## 11. Speed & Cost Mode for High-Volume Tasks

- For fast chat, classification, or high-volume runs, use **low** reasoning effort together with minimal-thinking guidance.
- Cap web search and research loops to prevent runaway input token growth.

## 12. Clean Refusal & Safeguard Handling

- Handle refusal stop reasons cleanly: respect the boundary, then reset or pivot the session.
- Do not loop on the refused request, and do not ask the model to dump raw hidden reasoning traces.

## 13. Adoption Workflow (`start_here`)

Before rewriting any existing prompt or agent instruction file:

1. Run the existing prompt on the target model at **medium** effort first and capture the baseline.
2. Apply **only** the rules above that directly address observed issues.
3. Confirm the active effort and caching plan, then proceed.

See `references/migration-checklist.md` for the full upgrade checklist.
