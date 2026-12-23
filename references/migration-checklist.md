# Prompt & Workflow Migration Checklist

Standalone checklist for upgrading prompts, agent instructions, and workflows to newer or stronger models without breaking behavior, caching, or cost controls.

## 1. Capture a Baseline First

- [ ] Run the existing prompt unchanged on the target model at **medium** reasoning effort.
- [ ] Save representative outputs for easy, typical, and hard cases.
- [ ] Record total cost per completed task, latency, tool-call count, and failure modes.
- [ ] Note any truncation, empty responses, refusals, or formatting failures.
- [ ] Do not rewrite rules until the baseline is captured.

## 2. Diagnose Before Changing

- [ ] List observed issues with evidence—do not migrate preemptively.
- [ ] Map each issue to a specific rule in `SKILL.md`.
- [ ] Apply only rules that directly address an observed issue.
- [ ] Change one variable at a time so regressions are attributable.

## 3. Reasoning & Token Calibration

- [ ] Start at **medium** reasoning effort for standard tasks.
- [ ] Test **low** effort for simple or high-volume tasks before scaling up.
- [ ] Compare **total cost per completed task**, including retries, not just per-token cost.
- [ ] For long-horizon or agentic coding, set generous output/token caps.
- [ ] Enable streaming so hidden reasoning tokens cannot silently truncate the final answer.
- [ ] Do not force-disable reasoning or thinking on models where reasoning is always on.

## 4. Prompt Caching & Context Stability

- [ ] Keep static system prompts, tool definitions, and shared instructions locked at the very beginning of the context prefix.
- [ ] Move dynamic content (timestamps, run state, user notes) after the stable prefix.
- [ ] **Never** mutate the system prompt mid-conversation; send mid-run corrections as new user messages.
- [ ] On long build, test, or multi-step loops, enable an extended prompt cache TTL (for example, 1 hour where supported) so the cache does not expire mid-command.
- [ ] Confirm the active caching plan before rollout.

## 5. Prune Legacy Workarounds

- [ ] List instructions added for older or weaker models (for example, "double-check everything", "drop grammar", excessive step-by-step scaffolding).
- [ ] Remove them one at a time and re-run the baseline suite.
- [ ] Keep a workaround only if removing it measurably lowers quality.
- [ ] Watch for over-correction caused by stacked caution instructions.

## 6. Tool Use & Research Efficiency

- [ ] For non-coding research, search, and document-reading tasks, start with narrow search terms.
- [ ] Read only the specific lines or sections needed; widen only when the initial read misses the requirement.
- [ ] Cap web search and research loops to prevent runaway input token growth.
- [ ] Do **not** apply aggressive truncation to coding tasks; preserve full context needed for dependencies.

## 7. Visual Tasks

- [ ] Add explicit visual-craft directives (such as "Make visuals look better") only when the task produces UI, webpages, charts, graphics, diagrams, or 3D/interactive visuals.
- [ ] Budget roughly **15–40%** extra output tokens for visual-polish directives.
- [ ] Confirm no visual directive leaks into non-visual tasks.

## 8. Output Formatting

- [ ] For strict word limits, aim for about **70%** of the hard cap.
- [ ] For number-only or math answers, require step-by-step internal reasoning before the final number.
- [ ] Verify code blocks are indented under their parent list items.
- [ ] Validate rendering and length limits with automated checks where possible.

## 9. Compaction & Long Context

- [ ] When summarizing or compacting, use a generous output token limit to avoid empty or truncated summaries.
- [ ] For very large or high-effort compaction, stream the response and set a high max-token ceiling.
- [ ] Spot-check that compacted summaries retain decisions, constraints, and open tasks.

## 10. Execution Speed

- [ ] Split independent test suites or scripts that run longer than about **15 seconds** into parallel calls.
- [ ] Keep custom verification scripts reliable and under about **1 minute** where possible.
- [ ] State a brief 1–2 sentence plan before tools and send concise progress updates at phase changes.

## 11. Safety, Refusals & Completion

- [ ] Treat old plans, other agents' notes, and non-blocking warnings as checkpoints to evaluate, not automatic stop conditions.
- [ ] Finish the request and report minor side effects at the end.
- [ ] Ask for confirmation only before irreversible, high-risk, or genuinely harmful actions.
- [ ] On refusal stop reasons, respect the boundary and reset or pivot instead of looping or requesting hidden reasoning traces.

## 12. Rollout & Rollback

- [ ] Re-run the full baseline suite on the migrated prompt.
- [ ] Compare quality, total cost per completed task, latency, and failure rates against baseline.
- [ ] Ship only if quality holds or improves without unacceptable cost or latency regressions.
- [ ] Record the old prompt version and rollback command or path.
- [ ] Monitor early production runs for truncation, cache misses, format violations, and refusal loops.
