# Performance Improvement

A model-agnostic, universal AI agent skill that improves **reasoning quality, tool use, cost, speed, and output reliability** for any LLM or agent—hosted or local.

Drop it into an agent's skills directory or paste it into a system prompt. It encodes provider-neutral operating rules, not model-specific settings.

## Problems It Solves

- **Wasted reasoning tokens:** default-to-medium calibration, with low effort tested first for simple and high-volume work.
- **Misleading cost comparisons:** optimize total cost per completed task, not per-token price.
- **Truncated long-running answers:** generous output caps plus streaming for agentic coding and compaction.
- **Flat visual output:** explicit visual-craft directives on visual tasks only, avoiding 15–40% token overhead elsewhere.
- **Cache misses:** stable, locked context prefixes and extended cache TTLs for long build/test loops.
- **Bloated research context:** narrow, line-targeted reads for non-coding research without harming coding quality.
- **Stalled agents:** short plans before tools, concise progress updates, and a bias toward completion.
- **Slow verification:** parallel splits for commands over ~15 seconds and fast check scripts.
- **Broken upgrades:** safe prompt migration guidance and legacy-workaround pruning when moving to newer models.
- **Formatting failures:** word-cap buffers, internal math reasoning, and correctly indented code blocks.
- **Unclean refusals:** respect the boundary, reset or pivot, never loop.

## Repository Structure

```text
performance-improvement/
├── README.md
├── SKILL.md
├── LICENSE
└── references/
    └── migration-checklist.md
```

- **`SKILL.md`** — the core skill file with YAML frontmatter and 13 sets of operational rules.
- **`references/migration-checklist.md`** — standalone checklist for upgrading prompts and workflows to newer or stronger models.
- **`LICENSE`** — MIT License.

## Installation

### Option 1: Install as an agent skill

Clone the repository, then copy it into your agent's skills directory.

```bash
git clone https://github.com/davepartner/performance-improvement.git
cp -R performance-improvement "$AGENT_SKILLS_DIR/performance-improvement"
```

`$AGENT_SKILLS_DIR` is whatever directory your agent scans for skills—for example a project-level skills folder or a global user-level skills folder. Keep `SKILL.md` at the root of the copied folder so the agent can discover it. The `references/` folder travels with it.

If your agent supports skill discovery by folder name, the skill is named `performance-improvement`.

### Option 2: Use as a system prompt

Paste the body of `SKILL.md` (everything after the YAML frontmatter) into your agent's system prompt or instruction file. If the agent supports file references, point it at `SKILL.md` and keep the stable rules at the start of the context prefix.

For the shortest setup, paste this directive:

```text
Follow the performance-improvement skill in SKILL.md for all tasks.
Start with the Adoption Workflow (section 13) before changing existing prompts.
```

### Verify Installation

Ask the agent to do a small task and confirm it:

1. States a 1–2 sentence plan before using tools.
2. Sends a concise progress update at phase changes.
3. Applies visual-polish directives only to visual work.
4. Uses narrow reads for research and full-context reads for coding.
5. Completes the request and reports side effects at the end.

## Usage Examples

- **Agentic coding:** generous output cap, streaming enabled, stable cache prefix, independent test suites run in parallel.
- **Research:** narrow search terms first, read only needed sections, cap search loops.
- **UI generation:** add "Make visuals look better" only to visual tasks.
- **High-volume classification:** low reasoning effort with minimal-thinking guidance.
- **Model upgrade:** run the baseline at medium effort, then prune legacy workarounds using the migration checklist.

## Migrating Existing Prompts

Read `references/migration-checklist.md` before rewriting an existing prompt or instruction file. It covers baseline capture, effort and caching validation, workaround pruning, formatting checks, and rollback criteria.

## License

MIT. See [LICENSE](LICENSE).
