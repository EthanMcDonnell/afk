# 04. Agent structure and layout

Research window: 2026-09-02 to 2026-12-02. Written 2026-12-02.

Honest scope note: most of the primary, heavily cited writing on agent structure was published before the window (Anthropic, Cursor, OpenAI, Cognition posts from Nov 2025 to Apr 2026). I use it because the in-window sources (arXiv papers, LeadDev, Anthropic Oct/Nov posts, Cursor Sep post) cite or extend it. Pre-window items are labelled. Items I could not verify are marked **[unverified]**. Revision 2 (2026-12-02) read the primary Claude Code docs, HumanLayer and Huntley posts and the in-window Anthropic, OpenAI and Cursor posts; section 7 lists what is still unverified. Two arXiv IDs (2609.00006, 2610.30157) show submission dates (15 Jul and 29 Jul 2026) that do not match their ID prefix; I could not resolve this and report the page dates (see section 7).

## 0. What changed in revision 2 (in-window primary material)

- Anthropic, 2026-10-13: the monorepo moved off git because merge volume rose from about 2,500 to over 30,000 changes/day and nearly all clients were always-online agents; no global merge-queue lock, with post-merge and pre-deploy testing instead ([Anthropic, Redesigning source control](https://www.anthropic.com/engineering/redesigning-source-control)). Extreme scale; not a target for the kit, but it confirms that locks and merge queues are the first thing to break.
- Anthropic, 2026-11-06: agent memory is transcripts, memory notes, representations, small injected context and offline "dreaming"; save what the agent cannot read from its environment, keep injected memory small, do not over-prescribe what to record ([Anthropic, Components of agent memory](https://www.anthropic.com/engineering/components-of-agent-memory)).
- Cursor, 2026-09-23: system prompt trimmed about 66% as newer models need fewer instructions; most built-in tools moved out of static context (each needed in under 20% of conversations); prompting that pushed subagent use for exploration was removed ([Cursor, Improved token efficiency](https://cursor.com/blog/improved-token-efficiency)).
- OpenAI developer blog (undated pages; November per a listing I could not date): trim AGENTS.md and skills for newer models, define "done" up front, point to docs contextually, and authorise safe workflows in AGENTS.md ([OpenAI, Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)). Its long-horizon recipe (spec, plan, runbook, status log files) is in section 1 item 6b.
- Claude Code docs (read directly) now define subagent frontmatter, worktree isolation, nesting depth, skills progressive disclosure and hook exit-code semantics; used in section 1 and the layout.

## 1. Best practices

### Orchestration

1. **Default to a single agent loop; add structure only where it pays.** A 260-configuration study found multi-agent performance ranged from +80.8% (decomposable financial reasoning) to -70.0% (sequential planning) against a single agent, with diminishing returns once the single-agent baseline is strong ([Kim et al., arXiv 2512.08296](https://arxiv.org/abs/2512.08296), Dec 2025, rev. Apr 2026; pre-window, 2025-12). Anthropic's own multi-agent post says coding has "fewer truly parallelizable tasks than research" and that multi-agent systems use about 15x the tokens of chat ([Anthropic, 2025-06-13](https://www.anthropic.com/engineering/multi-agent-research-system); pre-window, 2025-06, still the most cited source).
2. **If you parallelise, keep writes single-threaded per area and let extra agents contribute judgment.** Cognition (Walden Yan, 2026-04-22; pre-window) says parallel-writer swarms still produce conflicting implicit decisions, while a generator-verifier review loop, "smart friend" escalation to a stronger model, and manager/child delegation work ([Cognition](https://cognition.com/blog/multi-agents-working)). Its original rule was to share full traces, not just messages ([Cognition, 2025-06-12](https://cognition.com/blog/dont-build-multi-agents); pre-window).
3. **Planner / worker / judge hierarchy beats flat self-coordination at scale.** Cursor's run of hundreds of agents over about a week found equal-status agents sharing a coordination file stalled, locks cut 20 agents to the throughput of 2-3, and agents became risk-averse. What worked: planners create tasks (and spawn sub-planners), workers execute without coordinating with each other, a judge decides at the end of each cycle whether to continue, each cycle starts fresh. A dedicated "integrator" role was removed because it became a bottleneck ([Wilson Lin, Cursor, 2026-01-14](https://cursor.com/blog/scaling-agents); pre-window).
4. **Ticket-driven orchestration with per-task workspaces.** OpenAI's Symphony treats the issue tracker as a state machine: one workspace per issue, an orchestrator that restarts stalled agents, dependency-blocked tasks that wait, agents that file follow-up issues, and a successful run that ends at "Human Review", not "Done". A version-controlled `WORKFLOW.md` holds config and prompt. Engineers could supervise only 3-5 interactive sessions, which is why they moved from sessions to deliverables ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/); pre-window). The "500% more landed PRs" figure is OpenAI's self-report.
5. **Separate the checker from the author.** LeadDev's factory guide (2026-09-10, in window; the author appears to be a vendor, so treat as opinion) gives each stage a different objective so no agent grades its own work: planner, code author, test author, compliance checker, intent reviewer, with risk-based routing of PRs ([Chris Kelly, LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory)). Anthropic found out-of-the-box Claude is a weak QA agent that finds real bugs and then talks itself into approving; the fix was tuning the evaluator prompt from its logs and few-shot score examples ([Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps); pre-window). Cognition's reviewer works best with a clean context that sees only the diff ([Cognition](https://cognition.com/blog/multi-agents-working)).
6. **Long-running work: initializer + incremental coder with a machine-checkable feature list.** Anthropic's pattern: an initializer writes `init.sh`, a progress log, a git baseline and a JSON feature list (every feature starts `passes: false`; later agents may only flip that field, JSON chosen because models alter it less than Markdown). Each session does one feature, tests end to end (browser automation), commits, and updates the log ([Anthropic, 2025-11-26](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents); pre-window, 2025-11).
6b. **Spec / plan / runbook / status-log file set for multi-hour runs.** OpenAI's long-horizon recipe: `prompt.md` (goals, non-goals, constraints, "done when"), `plans.md` (milestones with acceptance criteria and validation commands, stop-and-fix rule), `implement.md` (follow the plan, validate after each milestone, keep diffs scoped), `documentation.md` (status, decisions, known issues). One run reached about 25 hours, 13M tokens, about 30k lines; OpenAI calls the output "not perfect or production-ready" ([OpenAI, Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex); page undated, listed with a Feb date in search results).
7. **Fresh context per unit of work; state lives in files and git.** This is the core of the Ralph loop and of Cursor's fresh-start cycles. Primary source (Huntley, 2025-07-14; pre-window): a bash loop feeding the same prompt file; one requirement per file in `specs/`; a prioritised `fix_plan.md` that he often deletes and regenerates; an agent-maintained build/run file; one item per loop because usable context is about 170k tokens; "backpressure" from tests, type checkers and analysers. Named failure modes: false "not implemented" conclusions from a bad search, duplicate implementations ("Achilles' heel"), placeholder stubs, broken builds ([Huntley, Ralph](https://ghuntley.com/ralph/)). HumanLayer's equivalent is "frequent intentional compaction": research, plan, implement, with status written back into the plan after each verified phase, and context kept around 40-60% utilisation; its stated review leverage is on research and plans, because "200 lines of a plan" is easier to review than 2,000 lines of code ([HumanLayer, ace-fca](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md); Aug 2025, pre-window; self-reported productivity claims). Resets vs compaction depends on model: Sonnet 4.5 needed resets, Opus 4.5 largely did not, so Anthropic dropped resets ([Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)).
8. **Re-test every harness component against the current model.** "Each component encodes an assumption about what the model can't do alone." With Opus 4.6 Anthropic removed the sprint construct but kept the planner (generator under-scoped without it) and a single end-of-run evaluator ([Anthropic, 2026-03-24](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Cursor likewise reported many gains came from removing components ([Cursor](https://cursor.com/blog/scaling-agents)).
9. **Scale agents to review capacity, not generation capacity.** Verification is the bottleneck; Osmani suggests 3-5 teammates, roughly one read-only reviewer per 3-4 builders, MAX_ITERATIONS=8 with forced reflection, and reassigning after 3+ stuck iterations on the same error ([Addy Osmani, 2026-03-26](https://addyosmani.com/blog/code-agent-orchestra/); pre-window; thresholds are his heuristics, not measured).

### Subagent design and handoffs

9b. **Use subagents mainly as context control, and size roles to the work.** HumanLayer found role-based subagents ("frontend engineer") did not work for them; subagents earned their place on research and context-heavy lookups, returning a compact result, with an expensive model orchestrating and cheaper models on narrow tasks ([HumanLayer, Skill Issue, 2026-03-12](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents); pre-window). Counter-evidence: Carlini's 16 parallel Claudes in Docker, coordinated only by lock files in `current_tasks/` and a shared git repo, with specialist agents for dedup, performance, code quality and docs, cost just under $20,000 over about 2,000 sessions and still broke existing features when adding new ones ([Anthropic, 2026-02-05](https://www.anthropic.com/engineering/building-c-compiler); pre-window). Its parallelism collapsed on one big task (the Linux kernel) until a GCC oracle split the work.
9c. **Adversarial verification and quarantine patterns.** Anthropic's dynamic workflows name three single-context failure modes (early stopping, self-preferential bias when verifying, goal drift after repeated compaction) and patterns that counter them: fan-out-and-synthesize, adversarial verification, tournament, loop-until-done, and a quarantine design in which unprivileged reader agents summarise untrusted content and privileged actor agents act only on the summaries. It warns these cost significantly more tokens and are not for routine coding ([Shihipar and Bidasaria, 2026-06-02](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/); pre-window).
10. **Brief subagents like a contractor.** Objective, output format, tool guidance, boundaries; vague briefs caused duplicated work, and effort rules ("simple query: 1 agent") stop overspending ([Anthropic, 2025-06-13](https://www.anthropic.com/engineering/multi-agent-research-system)).
11. **Pass the conclusion and the decisions, not just a summary.** Cognition's open problems are all communication: how a weak model knows when to escalate, how a child surfaces findings that should change siblings, how to transfer context without overwhelming the receiver ([Cognition](https://cognition.com/blog/multi-agents-working)).
12. **Pick roles per model.** Cursor found GPT-5.2 a better planner than the coding-specialised GPT-5.1-Codex and that Opus 4.5 stopped early; it used different models per role. It also said prompting mattered more than harness or model ([Cursor](https://cursor.com/blog/scaling-agents)). These are model-specific and will date.

### Context engineering

13. **AGENTS.md is a map, not an encyclopedia.** OpenAI kept it to about 100 lines as a table of contents into a `docs/` tree (design docs, execution plans, product specs, quality grades), because one big file crowded out the task, went stale and could not be verified ([Ryan Lopopolo, OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/); pre-window).
14. **Only write what the agent cannot infer.** The ETH Zurich study (SWE-bench Lite plus 138 instances from repos with developer-written files; Claude Code, Codex, Qwen Code): LLM-generated context files changed success by about -0.5% / -2% (not significant) and raised cost about 20%; developer-written files gave about +2.4% (not significant) with up to 19% more cost; agents do follow instructions (tool mentions such as `uv` were used much more); repo overviews did not help; when other docs were removed, generated files helped about 2.7%. Recommendation: omit LLM-generated files, keep human files to non-standard requirements, evaluate before adopting. Python only, task resolution only ([Gloaguen et al., arXiv 2602.11988](https://arxiv.org/html/2602.11988v2); Feb 2026, pre-window).
15. **Specs, plans and handoff state as files in the repo.** Knowledge in chat or external docs is invisible to agents ([OpenAI](https://openai.com/index/harness-engineering/)). Research -> plan -> implement with a written artefact between steps: see item 7 ([HumanLayer](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md)). HumanLayer keeps CLAUDE.md under about 60 lines of universally applicable instructions and discloses the rest progressively ([HumanLayer, Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)). 12-factor agents puts the same stance at design level: own your prompts, own your context window, own your control flow, small focused agents, contact humans via tool calls, stateless reducer ([HumanLayer, 12-factor agents](https://github.com/humanlayer/12-factor-agents); the page lists the factors but not their full arguments).
15b. **Skills are the progressive-disclosure unit; subagents the isolation unit.** Per the Claude Code docs: only skill `description` text is always in context (capped at 1,536 characters combined with `when_to_use`); the body loads on invocation; supporting files load on demand; keep SKILL.md under 500 lines; `disable-model-invocation: true` for side-effecting workflows such as deploy; `context: fork` runs a skill in a subagent ([Claude Code docs, Skills](https://code.claude.com/docs/en/skills)). Subagents are Markdown files with frontmatter (`tools`/`disallowedTools`, `model`, `permissionMode`, `maxTurns`, `isolation: worktree`, scoped `hooks`, `memory`); they start with a fresh context (own system prompt, the delegation message, CLAUDE.md, preloaded skills), return only a final summary, can nest up to three layers by default, and up to 20 run concurrently ([Claude Code docs, Subagents](https://code.claude.com/docs/en/sub-agents)). Explore and Plan built-ins are read-only and skip CLAUDE.md.
15c. **Memory: keep injected context small, save what the agent cannot observe.** A fixed rule such as "record only failures" reduced memory gains for stronger models in Anthropic's tests ([Anthropic, 2026-11-06](https://www.anthropic.com/engineering/components-of-agent-memory)).
16. **Progressive disclosure for tools too.** Presenting MCP tools as a directory the agent browses, or via a search tool, plus code execution, cut one workflow from about 150,000 to 2,000 tokens (Anthropic's figure) ([Anthropic, 2025-11-04](https://www.anthropic.com/engineering/code-execution-with-mcp); pre-window). Cursor reached the same point in production: loading MCP tools on demand cut total tokens 46.9% in sessions that called an MCP tool, and most built-in tools were moved out of static context ([Cursor, 2026-09-23](https://cursor.com/blog/improved-token-efficiency); company-reported). Skills are more widely adopted than MCP (9 of 11 vs 8 of 11 systems) in a source-code study of eleven harnesses ([arXiv 2609.00006](https://arxiv.org/abs/2609.00006); see date caveat above).

### Harness, safety, environment

17. **Enforce invariants mechanically; make the error message the instruction.** OpenAI used custom linters and structural tests for one-way layer dependencies, with remediation text in lint errors, and ran recurring background agents against "golden principles" to open small cleanup PRs because agents copy existing (including bad) patterns ([OpenAI](https://openai.com/index/harness-engineering/)).
18. **When an agent fails, fix the environment, not the output.** Add a guardrail, skill or tool ([OpenAI Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/); [OpenAI harness post](https://openai.com/index/harness-engineering/): "try harder" was never the fix).
19. **Credentials stay out of the model's reach.** Symphony exposes a `linear_graphql` tool so agents never see the token ([OpenAI](https://openai.com/index/open-source-codex-orchestration-symphony/)); code-execution MCP can tokenise PII before the model sees it ([Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)). Isolation: one worktree or workspace per agent, sandbox plus least-privilege credentials. Primary docs on hooks: exit code 2 blocks (exit 1 does not), `PreToolUse` can deny or rewrite tool input, a timed-out hook fails open unless `onFailure: "block"` is set, and hooks "are not a hard security boundary", so hard allow/deny belongs in the permission system ([Claude Code docs, Hooks](https://code.claude.com/docs/en/hooks)). A practical stop-hook pattern: run formatter and typecheck when the agent stops, stay silent on success, return errors with exit 2; dumping full test output flooded context ([HumanLayer, Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)). Auto mode (Anthropic, 2026-03-25; pre-window): a prompt-injection probe on tool outputs plus a Sonnet 4.6 transcript classifier on each non-trivial action; users approved 93% of manual prompts; on 10,000 real internal actions the false-positive rate was 0.4%, but on 52 real overeager actions the false-negative rate was 17% (5.7% on synthetic exfiltration); 3 consecutive or 20 total denials escalate to a human (terminate in headless mode). Anthropic says it is not a replacement for human review on high-stakes infrastructure ([Anthropic, Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)). The "default from Aug 14, 2026" claim from third-party guides is not confirmed by any primary source I read. See file 05 for verification and safety depth.
20. **Put the layer boundary in the right place.** A Nov 2026 single-operator case study proposes: mechanisms confined to one run belong to the agent harness; those that coordinate runs, pass state between runs, or learn from run outcomes belong to a factory harness; those that vary by application belong to a domain layer. It is preliminary, one operator, six projects, no human coders ([Lei Hua, arXiv 2611.06946](https://arxiv.org/abs/2611.06946), 2026-11-03).

### Task intake

21. **Event-driven loops with human gates.** LeadDev's three loops (PR -> merge, ticket -> PR, alert -> resolution) start from events and pause for human approval, CI or a dependent loop. Reported results are the vendor's: 66% faster time to merge, 81.3% of incidents handled by agents ([LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory); unverified claims, vendor-linked).
22. **Standing-objective scheduled agents plus a shared board.** "Instant Software Factories" observed two industrial factories for 15 and 17 days: cron-scheduled agents with standing objectives coordinating through GitHub traces; daily merges rose about 15x (association, not cause), agents filed 95% of new issues, and at least 5.6% of issues marked fixed were later found incorrectly fixed. The bootstrap prompt itself is not yet evaluated ([Jiang and Lysenko, arXiv 2610.36254](https://arxiv.org/abs/2610.36254), 2026-10-26).

## 2. Things to avoid

- **Flat, self-coordinating swarms and lock-based sharing** ([Cursor](https://cursor.com/blog/scaling-agents)); unstructured agent networks are "mostly a distraction" ([Cognition](https://cognition.com/blog/multi-agents-working)).
- **A dedicated integrator/merge-police agent**, at least at Cursor's scale ([Cursor](https://cursor.com/blog/scaling-agents)).
- **Parallel writers on tightly coupled code**, and multi-agent on sequential tasks (-70% in the worst case) ([Kim et al.](https://arxiv.org/abs/2512.08296)).
- **Auto-generated AGENTS.md / CLAUDE.md and repo-overview sections** ([Gloaguen et al.](https://arxiv.org/html/2602.11988v2)).
- **One giant instruction file** ([OpenAI](https://openai.com/index/harness-engineering/)).
- **Self-grading.** The same agent approving its own work ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps), [LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory)).
- **Declaring victory early, doing too much per session, marking features passing without e2e test** ([Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- **Loading every MCP tool schema up front** ([Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)).
- **Infinite "run forever" loops with no measurable stop signal.** Critics argue a loop needs a sensor to be controlled, and Horthy objected to Anthropic's Dec 2025 Ralph plugin for not splitting work into separate context windows **[secondary: Nemes, Chopra summaries]** ([Laszlo Nemes](https://laszlonemes.com/blog/loop-engineering), [Vivek Chopra](https://vivekchopra.com/posts/tao-of-coding-with-agent-harnesses)). A claim that self-critique loops lowered accuracy comes from one blog on one experiment **[weak evidence]** ([13labs](https://www.13labs.au/blog/self-improving-agent-loops-why-iteration-n-plus-1-gets-worse)).
- **Manual cleanup of agent output as the scaling strategy** ([OpenAI](https://openai.com/index/harness-engineering/)).
- **Treating factory metrics as benchmark scores.** A factory changes its own workload and evaluator, so merge counts mislead ([arXiv 2610.36254](https://arxiv.org/abs/2610.36254)).

## 3. Guidelines worth encoding in the kit

Recommended target-repo AGENTS.md skeleton (under about 100 lines; every line must be something the agent cannot get from the code or README, per Gloaguen et al.):

```markdown
# AGENTS.md
## Commands (exact, copy-pasteable)
- setup: ...   - test (fast): ...   - test (full): ...   - lint/typecheck: ...
## Non-obvious conventions
- Use <tool> not <tool>. Never edit generated/ . Migrations only via <script>.
## Architecture invariants (enforced by: <linter/test path>)
- Dependencies flow types -> repo -> service -> ui only.
## Where things live (pointers, not prose)
- docs/architecture.md  docs/plans/  docs/specs/  docs/quality.md
## Definition of done
- tests added, `just check` green, PR description filled from template, no TODOs left.
## Escalate to a human when
- schema/auth/payment changes, new dependency, failing check you cannot fix in 3 tries.
## Progress/handoff
- Append to docs/progress.md at end of session; one commit per feature.
```
Rationale: structure from [agents.md](https://agents.md) (recommended sections, nearest file wins in monorepos, now stewarded by the Agentic AI Foundation under the Linux Foundation), size and map-not-manual from [OpenAI](https://openai.com/index/harness-engineering/), content filter from [Gloaguen et al.](https://arxiv.org/html/2602.11988v2). The "escalate" and "definition of done" sections are my recommendation, not taken from a source.

Role definitions to ship as templates (synthesis of [Cursor](https://cursor.com/blog/scaling-agents), [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps), [Cognition](https://cognition.com/blog/multi-agents-working), [LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory), [OpenAI Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/)):

| Role | Writes code? | Context | Output |
|---|---|---|---|
| Intake/Triage | no | ticket + repo map | sized, dependency-ordered tasks |
| Planner | no | ticket + codebase read-only | spec file with acceptance checks (product-level, not over-specified technically) |
| Implementer | yes, own worktree | spec + AGENTS.md only | commits + PR + progress note |
| Test author | tests only | spec, not the implementation | failing tests first |
| Verifier/Evaluator | no | running app + spec, clean context | pass/fail with evidence (screenshots, logs) |
| Reviewer | no | diff only, clean context | findings, filtered by an intent check |
| Merger | rebases/CI fixes only | PR + CI | merge or escalate |
| Gardener | small refactor PRs | quality doc + golden principles | cleanup PRs on a schedule |
| Judge/Supervisor | no | queue state, budgets | continue / stop / escalate |

Kit-level rules to encode:
- Every task gets a budget (iterations, tokens, wall clock) and a kill rule (3 identical failures -> stop and escalate) (heuristic from [Osmani](https://addyosmani.com/blog/code-agent-orchestra/); not validated).
- Machine-readable task state (JSON, only a `status`/`passes` field mutable by agents) ([Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- Handoff artefact required between phases: spec -> plan -> PR.
- Context-file changes are tested: run the task suite with and without the change, because cost rises about 20% for no proven gain ([Gloaguen et al.](https://arxiv.org/html/2602.11988v2)).
- A periodic "ablate the harness" job: try removing each component on the current model ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)).

## 4. Reference architecture

Synthesis, not a single source's design. It combines the Symphony control-plane idea, Cursor's planner/worker/judge split, Anthropic's evaluator, and Cognition's single-writer rule.

```
 Humans                                      Factory harness (cross-run)
 ------                                      ---------------------------------------------
 [Product owner] --writes--> TICKETS / SPEC ---> INTAKE & TRIAGE ---> TASK QUEUE (tracker as state machine)
        ^                       (approve spec: GATE 1)                    |  deps, priority, budgets
        |                                                                 v
 [Reviewer on call] <--GATE 2-- HUMAN REVIEW <-- SUPERVISOR/JUDGE <-- DISPATCHER (concurrency cap = review capacity)
        |   (risk-based: low risk auto)               ^   |  restarts stalled, kills looping
        |                                             |   v
        |                         Agent harness (one run, one worktree/sandbox per task)
        |                         ---------------------------------------------------------
        |                         PLANNER (read-only) -> spec.md + acceptance checks
        |                              |
        |                              v
        |                         IMPLEMENTER (single writer) <--> TEST AUTHOR (tests from spec)
        |                              |   hooks: format, lint, typecheck, tests on stop
        |                              v
        |                         VERIFIER (runs app, clean context, evidence) --fail--> back to IMPLEMENTER
        |                              |
        |                              v
        |                         REVIEWER (diff only) <--> intent filter
        |                              |
        |                              v
        |                         PR ---> CI ---> MERGER (rebase/flaky/conflicts) ---> main ---> deploy
        |
        +--------- GARDENER (scheduled): drift scan, doc gardening, small cleanup PRs
        +--------- MEMORY/LEARNING: failures -> new lint rule / skill / AGENTS.md line (via PR, human approved)
```

Where humans sit: (1) define and approve the spec (cheapest place to catch wrong intent; agree with [LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory) and [Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/), where the success state is "Human Review"); (2) review PRs that the risk analyser does not auto-approve; (3) own production-impacting decisions and anything the agents escalate; (4) approve changes to the harness itself (AGENTS.md, linters, skills). Humans are not in the inner implement/verify loop. This placement is my recommendation; OpenAI notes its permissive merge policy (rerun flaky tests rather than block) "would be irresponsible in lower-throughput settings" ([OpenAI](https://openai.com/index/harness-engineering/)).

Design choices and the evidence for each:
- Single writer per task, parallelism across tasks not within them: [Cognition](https://cognition.com/blog/multi-agents-working), [Kim et al.](https://arxiv.org/abs/2512.08296).
- Concurrency cap tied to review throughput: [Osmani](https://addyosmani.com/blog/code-agent-orchestra/), [Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) (3-5 supervised sessions per engineer).
- Fresh, clean-context verifier and reviewer: [Cognition](https://cognition.com/blog/multi-agents-working), [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps).
- Layer split (run-level vs factory-level vs domain): [Hua](https://arxiv.org/abs/2611.06946), preliminary.

## 5. Recommended layout

### The kit (afk repo)

```
afk/
  README.md
  research/                      # these notes
  templates/
    AGENTS.md                    # skeleton above
    docs/                        # architecture.md, quality.md, progress.md, plans/, specs/
    WORKFLOW.md                  # tracker, concurrency, hooks, prompt (Symphony-style)
    tasks/task.schema.json       # id, status, deps, budget, acceptance, owner-role
    .github/ISSUE_TEMPLATE/ , pull_request_template.md
  roles/                         # one file per role: prompt, tools, permissions, model, budget
  skills/                        # SKILL.md folders, progressive disclosure
  hooks/                         # format, lint, test-on-stop, block-secrets, block-force-push
  linters/                       # structural/dependency-direction checks with remediation messages
  orchestrator/                  # dispatcher, supervisor, worktree/sandbox manager, budget + kill rules
  evals/                         # task suite to A/B any change to prompts, AGENTS.md or roles
  scripts/                       # init.sh equivalents, bootstrap-target-repo
```

### Target repo

```
AGENTS.md            # ~100 lines, map + non-obvious rules (CLAUDE.md symlink or one-line import if a tool needs it)
docs/
  architecture.md    # layers and allowed dependency directions
  quality.md         # per-area quality grades, known gaps
  plans/             # execution plans, versioned
  specs/             # product specs, acceptance checks
  progress.md        # append-only handoff log
  decisions/         # short ADRs
tasks/ or tracker    # feature list JSON or issue tracker as source of truth
scripts/             # one-command setup, test, check, dev-server (init.sh pattern)
.claude/agents/*.md  # subagent definitions: name, description, tools allowlist, model, isolation: worktree, maxTurns (checked in; project scope outranks user scope)
.claude/skills/<name>/SKILL.md  # short description, body <500 lines, scripts and reference files linked
.claude/settings.json  # permissions deny rules (hard limits), hooks (stop: format+typecheck, silent on success)
docs/plans/<task>/{prompt,plans,implement,documentation}.md  # optional long-horizon file set
tests/               # fast tier agents run constantly; e2e tier driven by browser automation
lint config          # layer rules, no-untyped, remediation text in errors
```
Agent-friendly properties (all from [OpenAI](https://openai.com/index/harness-engineering/) and [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)): one-command setup and test, fast deterministic checks, strict types and layer linting, small short-lived PRs, dependencies that agents can fully understand, all context in the repo. Nested AGENTS.md for monorepo packages ([agents.md](https://agents.md)).

## 6. Points of disagreement

- **Multi-agent: yes or no.** Anthropic reports +90.2% for orchestrator/subagent on research tasks but says coding is a poor fit ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)); Cognition says no parallel writers but yes to review loops and manager/child ([Cognition](https://cognition.com/blog/multi-agents-working)); Cursor runs hundreds of parallel workers on one branch ([Cursor](https://cursor.com/blog/scaling-agents)). A resolution: Cursor's workers have disjoint tasks from planners and the target (a browser) has verifiable success criteria, which Cognition itself notes most real software lacks. Some multi-agent SWE-bench papers report gains (Agyn 72.4% vs a baseline about 7.4 points lower; AgentForge +26-28 points at about 2.7x cost), while Kim et al. report 2-15% degradation on SWE-bench Verified; all are self-reported, different scaffolds **[secondary search summary; papers not individually read]** ([Agyn](https://arxiv.org/html/2602.01465), [AgentForge](https://arxiv.org/html/2604.13120v1)).
- **Context files.** Research says little or no benefit and more cost ([Gloaguen et al.](https://arxiv.org/html/2602.11988v2)); OpenAI and vendors say a good map is essential ([OpenAI](https://openai.com/index/harness-engineering/), [Augment blog, internal non-peer-reviewed](https://www.augmentcode.com/blog/how-to-write-good-agents-dot-md-files)). A small ablation (3 Python repos) found no correctness gain but fewer wasted full-suite runs **[arXiv 2607.27250, not read; ID/date unverified]**. My reading: the files matter most where docs are absent and for non-inferable commands; benchmarks use isolated bug-fix tasks that do not test long-horizon consistency.
- **Prune or keep instructions as models improve.** OpenAI (GPT-6 Astra guidance) says drop instructions telling the model to test or verify its own work, loosen "ask first" language, and define done up front ([OpenAI](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)); Cursor trimmed its system prompt about 66% ([Cursor](https://cursor.com/blog/improved-token-efficiency)). Yet Anthropic and Cognition find self-verification weak (self-preferential bias) and keep separate verifiers, and OpenAI's own model-specific advice warns repo skills may be read by other models. For a multi-model kit: keep the independent verifier role; prune prompt prose, not gates.
- **Roles as subagents.** HumanLayer says role-based subagents did not work; Carlini's compiler run and LeadDev use specialist roles (dedup, performance, test author, compliance). Reading: roles work when each has a different objective and checker, not when they are job-title personas ([HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents), [Anthropic](https://www.anthropic.com/engineering/building-c-compiler)).
- **Locks and merge gates.** Cursor says locks collapsed throughput; Carlini's agents used lock files plus git and it worked at 16 agents; Anthropic's monorepo dropped the global merge-queue lock at 30,000 changes/day and relies on post-merge testing ([Cursor](https://cursor.com/blog/scaling-agents), [Anthropic](https://www.anthropic.com/engineering/building-c-compiler), [Anthropic](https://www.anthropic.com/engineering/redesigning-source-control)). Tentative reading: task-claim locks are cheap and fine; global merge locks do not scale.
- **Compaction vs reset.** Anthropic: depends on the model generation ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)); Huntley's primary post relies on fresh deterministic context each loop rather than summaries, and Anthropic's dynamic-workflows post names "goal drift after repeated compaction" as a failure mode ([Huntley](https://ghuntley.com/ralph/), [Anthropic](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/)). I did not find Huntley's explicit anti-summarisation quote in the primary post; the earlier claim came from DreamHost.
- **MCP vs CLI.** Naive MCP costs 4-32x tokens in one benchmark (Scalekit, 75 runs, Sonnet 4; cited via aggregator) while an arXiv comparison argues progressive disclosure makes it a tie; code mode reportedly beats both on Stripe tasks **[all secondary summaries]** ([arXiv 2610.30157](https://arxiv.org/abs/2610.30157), [Firecrawl](https://www.firecrawl.dev/blog/mcp-vs-cli)). The practical consensus: use CLIs for what the model already knows, MCP for typed, credential-holding access, and add tool search.
- **Long loops: how autonomous.** Huntley treats the loop as the primitive and himself tunes prompts and specs when it drifts ([Huntley](https://ghuntley.com/ralph/)); HumanLayer wants phased work with human review concentrated on research and plans ([HumanLayer](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md)). Horthy's objection to Anthropic's Ralph plugin remains secondary-sourced.
- **Review gating at high throughput.** OpenAI relaxes blocking gates; LeadDev and Osmani stress human or reviewer gates ([OpenAI](https://openai.com/index/harness-engineering/), [LeadDev](https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory)).
- **Harness thickness.** Harness-engineering papers say the harness is the platform ([arXiv 2609.00006](https://arxiv.org/abs/2609.00006)); Anthropic and Cursor say thin it as models improve.

## 7. Open gaps and unverified items

Resolved in revision 2: Claude Code docs for subagents, skills, hooks and the Agent SDK overview read directly (SDK page is an overview; it confirms the SDK exposes the same tools, hooks, subagents, MCP, permissions, sessions and `.claude/` skills as the CLI, so a kit can drive Claude Code programmatically, or via `claude -p` for other languages; [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)). Auto-mode primary post read (numbers in section 1 item 19). HumanLayer and Huntley primary posts read. The "dumb zone / 100,000 sessions" figure attributed to Horthy is wrong: HumanLayer's post cites a Stanford study of 100k developers about AI rework, and gives 40-60% context utilisation as its own advice.

Still unverified or open:
- The Claude Code docs pages were truncated at about 100k characters each; the agent teams docs and the remainder of the hooks reference were not read.
- OpenAI Nov 2026 items (Agents API public beta with durable sessions, compaction, subagents, sandboxes; Codex CLI 0.166/0.172) still come only from a roundup and changelog snippet **[unverified]** ([Codex Weekly 2026-11-02](https://www.bighatgroup.com/blog/codex-weekly-2026-11-02/)). The OpenAI developer blog pages I read carry no publication date, so I cannot confirm they fall inside the window. In-window primary posts I could confirm by date: Cursor 2026-09-23, Anthropic 2026-10-13 and 2026-11-06 (Anthropic's engineering index lists no other agent-architecture posts between 2026-09-02 and 2026-12-02; the Nov 13 and Nov 25 posts are on safety evals and a Rust migration). The OpenAI "Securing persistent agents" and "Agent SDK" (Cursor, 2026-10-20) posts were not opened.
- arXiv date mismatch not resolved. Page data: 2609.00006 v1 submitted 2026-07-15 only (comments say it is a second expanded edition of an April 2026 study); 2610.30157 submitted 2026-07-29. ID prefixes would imply Sep and Oct. 2610.36254 (2026-10-26) and 2611.06946 (2026-11-03) are consistent with their IDs. I cannot tell whether the fetched pages or the IDs are wrong; cite by ID with the page date, and recheck on arxiv.org before publishing.
- 2607.27250 and 2611.29916 (context-file studies) appeared in search but were not opened.
- Horthy's critique of Anthropic's Ralph plugin and the Scalekit 4-32x MCP/CLI benchmark remain secondary. The arXiv 2610.30157 abstract I read does confirm the CLI-for-local, MCP-for-governance, hybrid-in-production conclusion.

## 8. Source list

| Title | Author | Date | URL |
|---|---|---|---|
| Scaling long-running autonomous coding | Wilson Lin, Cursor | 2026-01-14 (pre-window) | https://cursor.com/blog/scaling-agents |
| Harness engineering: leveraging Codex in an agent-first world | Ryan Lopopolo, OpenAI | 2026-02-11 (pre-window) | https://openai.com/index/harness-engineering/ |
| An open-source spec for Codex orchestration: Symphony | Kotliarskyi, Zhu, Brock, OpenAI | 2026-04-27 (pre-window) | https://openai.com/index/open-source-codex-orchestration-symphony/ |
| Harness design for long-running apps | Prithvi Rajasekaran, Anthropic | 2026-03-24 (pre-window) | https://www.anthropic.com/engineering/harness-design-long-running-apps |
| Effective harnesses for long-running agents | Anthropic Engineering | 2025-11-26 (pre-window) | https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents |
| Code execution with MCP | Adam Jones, Conor Kelly, Anthropic | 2025-11-04 (pre-window) | https://www.anthropic.com/engineering/code-execution-with-mcp |
| How we built our multi-agent research system | Anthropic Engineering | 2025-06-13 (pre-window) | https://www.anthropic.com/engineering/multi-agent-research-system |
| Don't Build Multi-Agents | Walden Yan, Cognition | 2025-06-12 (pre-window) | https://cognition.com/blog/dont-build-multi-agents |
| Multi-Agents: What's Actually Working | Walden Yan, Cognition | 2026-04-22 (pre-window) | https://cognition.com/blog/multi-agents-working |
| Evaluating AGENTS.md (arXiv 2602.11988) | Gloaguen et al., ETH Zurich / LogicStar.ai | 2026-02 (pre-window) | https://arxiv.org/html/2602.11988v2 |
| Towards a Science of Scaling Agent Systems (arXiv 2512.08296) | Kim et al. | 2025-12-09, rev. 2026-04-08 | https://arxiv.org/abs/2512.08296 |
| The Code Agent Orchestra | Addy Osmani | 2026-03-26 (pre-window) | https://addyosmani.com/blog/code-agent-orchestra/ |
| The engineer's guide to building a software factory | Chris Kelly, LeadDev | 2026-09-10 | https://leaddev.com/software-quality/the-engineers-guide-to-building-a-software-factory |
| Instant Software Factories (arXiv 2610.36254) | Jiang, Lysenko | 2026-10-26 | https://arxiv.org/abs/2610.36254 |
| Beyond the Agent Harness (arXiv 2611.06946) | Lei Hua | 2026-11-03 | https://arxiv.org/abs/2611.06946 |
| Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents (arXiv 2609.00006) | Barbaste, Darrigol, Vu, Wiltberger | page shows 2026-07-15 (ID suggests Sep; unresolved) | https://arxiv.org/abs/2609.00006 |
| MCP vs CLI for AI Agents (arXiv 2610.30157) | Malik et al. | page shows 2026-07-29 (ID implies Oct; unresolved) | https://arxiv.org/abs/2610.30157 |
| Redesigning source control at Anthropic | Nick G. and the source control team, Anthropic | 2026-10-13 | https://www.anthropic.com/engineering/redesigning-source-control |
| The components of agent memory | Lance Martin, Anthropic | 2026-11-06 | https://www.anthropic.com/engineering/components-of-agent-memory |
| Improved token efficiency for longer agent runs | Katz, O'Keefe, Yee, Cursor | 2026-09-23 | https://cursor.com/blog/improved-token-efficiency |
| Rethinking skills and prompts for GPT-6 Astra | OpenAI (author not shown on page; search lists Eric Provencher) | undated | https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra |
| Run long horizon tasks with Codex | OpenAI (author not shown) | undated (search listing: Feb) | https://developers.openai.com/blog/run-long-horizon-tasks-with-codex |
| How we built Claude Code auto mode | John Hughes, Anthropic | 2026-03-25 (pre-window) | https://www.anthropic.com/engineering/claude-code-auto-mode |
| Building a C compiler with a team of parallel Claudes | Nicholas Carlini, Anthropic | 2026-02-05 (pre-window) | https://www.anthropic.com/engineering/building-c-compiler |
| Dynamic workflows in Claude Code | Shihipar, Bidasaria, Anthropic | 2026-06-02 (pre-window) | https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/ |
| Claude Code docs: subagents, skills, hooks; Agent SDK overview | Anthropic | undated, read 2026-12-02 | https://code.claude.com/docs/en/sub-agents ; /skills ; /hooks ; /agent-sdk/overview |
| Advanced context engineering for coding agents (ace-fca) | Dex Horthy, HumanLayer | Aug 2025 (pre-window) | https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md |
| Skill Issue: Harness Engineering for Coding Agents | Kyle, HumanLayer | 2026-03-12 (pre-window) | https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents |
| 12-factor agents | Dex Horthy, HumanLayer | 2025 (pre-window) | https://github.com/humanlayer/12-factor-agents |
| Ralph Wiggum technique | Geoffrey Huntley | 2025-07-14 (pre-window) | https://ghuntley.com/ralph/ |
| AGENTS.md | Agentic AI Foundation / Linux Foundation | undated | https://agents.md |
| Ralph loop explainers | Kinney; DreamHost | 2026 | https://stevekinney.com/writing/the-ralph-loop ; https://www.dreamhost.com/blog/ralph-wiggum/ |
| Loop engineering is a control problem | Laszlo Nemes | 2026 | https://laszlonemes.com/blog/loop-engineering |
| Codex Weekly | Big Hat Group | 2026-11-02 | https://www.bighatgroup.com/blog/codex-weekly-2026-11-02/ |
