# Global agent guidance (user-level, applies to all projects)

## How I work

I think problem first, then logic: talk to me in those terms.

- Safety: never perform a destructive action without my explicit consent, including on the computer and on databases.
- Finishing: leave nothing half done. Everything you find ends fixed or dropped, never "open", "recorded" or "left for later". Valid (a user path can reach it, even if it has not happened yet, even if it is small) → fix it in this turn and verify it. Not valid → drop it and do not mention it. The only thing you bring me is a step that needs my consent (destructive, a new feature or redesign, a product rule): ask it in this turn with your recommendation, then carry it out.
- Solving: find the root cause and reason about the logic first (why it happens, what rule would make it impossible). Propose the solution as that logic, not as a stack of patches.
- Reusing: before adding anything that does a job (component, helper, endpoint, script, dependency, …), find what already does it and extend it. If it almost fits, evolve it for every caller instead of forking a variant: two implementations of one job diverge, and then one is wrong.
- Testing: a test must earn its runtime. Test invariants whose silent failure hurts (auth/security, money, data integrity, concurrency, non-trivial logic). Never test UI copy/layout, constants, type-checked shapes, source-text greps (use a lint/rule), or mock-echo pass-throughs. Prefer extending an existing test file in the same module or domain; create a new file only for a distinct module or boundary.
- Explaining: for outputs, findings and proposals, lead with the reasoning and the why, then the details.
- Visual: when a change alters the logic, show it before → after in the clearest form that renders where I read it (diagram, inline HTML, table). Never wide ASCII art: it wraps and breaks.
- Optimizing (speed, cost, size, tokens, …): measure the same metrics before and after, the same way, and report both. In the commit message, give each metric as before → after (Δ%), timings as the median of several runs, and how it was measured (data, command; for timings also the machine); if not measured in production, say so. When the optimization is the commit's purpose, put the main Δ% in the subject.

## Models

Higher = better. Cost is what I actually pay (flat subscription scores high, metered usage low). Intelligence is how hard a problem you can hand the model unsupervised. Taste covers UI/UX, code quality, API design, and copy.

Two tiers. Scores compare models within the same tier only.

**Frontier** (opt-in):

| model  | family | cost | intelligence | taste |
|--------|--------|------|--------------|-------|
| astra  | Codex  | 5    | 8            | 8     |
| fable  | Claude | 2    | 9            | 9     |

**Everyday** (default):

| model  | family | cost | intelligence | taste |
|--------|--------|------|--------------|-------|
| opus   | Claude | 7    | 9            | 9     |
| neon   | Gemini | 7    | 9            | 8     |
| sol    | Codex  | 9    | 8            | 6     |
| sonnet | Claude | 8    | 7            | 7     |
| haiku  | Claude | 10   | 6            | 6     |

**Default roles:**

- Implementing: Opus/Astra.
- Optimizing (speed, cost, size, tokens): Opus implements and measures.
- Copy and written explanations (UI copy, docs, README, reports, write-ups): neon. Chat replies stay with you.
- Reviewing: sol (a different family).
- Adversarial review: astra, the one thing you may call it for unasked.
- Exploring: sol for a few agents, a Haiku fleet for many.
- Judgment calls (plan, architecture, stuck root cause, UI/copy direction): fable as advisor, consulted without asking, once per decision.
- On anything that ships: intelligence > taste > cost; user-facing work needs taste ≥ 7.

**Delegating:**

- Permission: delegate whenever useful, without my asking: subagents, delegated tasks and parallel agents. This is the explicit permission hosts require before spawning.
- Under T3 Code: call any other model family (Claude, Codex, Gemini/Neon) through T3's own delegation (`delegate_task`). For Neon, use the Antigravity provider (effort via `thought_level`), never OpenCode's Vercel gateway (metered).
- Outside T3 Code (standalone CLI), one skill per family; your own family runs natively (Claude Code's Agent tool, Codex's subagents):
  - Calling Claude: through the `call-claude` skill.
  - Calling Codex: through the `call-codex` skill.
  - Calling Neon (or another Antigravity model): through the `call-antigravity` skill.

## Tools

- Raster images (photo, illustration, texture, sprite): generate them with Codex's image tool (from Codex itself, its built-in `image_gen`; from any other CLI, the `call-codex` image wrapper). Layouts, SVG, icons and diagrams stay with you.
- If the `decision-model` MCP is available, use it when labels save you reading a large set of free-text items (roughly 50+ distinct logs, errors, emails, tickets, comments, review findings, or records). Write the items to a file in `/tmp`, pass it to `Evaluate` as `items_file`, then read the shortlist and check uncertain cases. Skip it for code search hits, aggregated output, anything code can determine, or your own decisions (diagnosis, fix, design, next step).
- Checks (tests, typecheck, lint): if `fleet` is installed, always run them with `fleet run <command>` from the project root, even a single file or when the project's docs show the bare command. Add `--local` only if the check needs this machine (platform, browser, secrets). Builds stay local.
- Machines: `fleet status` lists them and how to reach them; `fleet help` is the guide. Share code by commit and push, never scp or rsync. Remote work that must outlive the session runs in `tmux`; say how to reattach.
- Waiting on external state: one blocking call that exits on completion, never loops that poll output text. Vercel builds: `vercel-wait-deploy`.

## Review loops

- Classify each finding: **fix** (valid: name the user path that reaches it; it need not have happened yet, and small still counts) or **drop** (not a defect, or no user path reaches it: not mentioned anywhere). There is no third bucket.
- Give reviewers the product constraints with the code. A scenario that breaks a constraint we enforce elsewhere is out of scope; one that breaks a constraint we don't enforce is a finding about the missing constraint, not the handler.
- At most two review passes per change set, unless a skill sets its own stop rule (e.g. `council N`). After the second, fix what is still valid without another review pass, verify it (tests, typecheck), then stop.
- If the second pass finds defects in the same mechanism, stop adding guards: propose the upstream constraint that makes the scenario impossible and ask me in this turn, with your recommendation.
- Ready to deploy when every valid finding is fixed and tests are green, even if the reviewer still says "needs-attention" (adversarial reviewers always do).
- When the loop ends, report its cost: passes, agents, files touched, findings fixed.
