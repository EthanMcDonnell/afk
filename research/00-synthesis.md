# 00. Synthesis: what the last three months say about AI software factories

Window: 2026-09-02 to 2026-12-02. Written 2026-12-02 from six research files:

| File | Angle |
|---|---|
| [01-ai-engineer-conference.md](01-ai-engineer-conference.md) | AI Engineer CODE 2026 talks, Latent Space |
| [02-practitioners.md](02-practitioners.md) | Pocock, Tan, Horthy, Huntley, Yegge, Ronacher, Willison, Böckeler and others |
| [03-companies-at-scale.md](03-companies-at-scale.md) | Anthropic, Cursor, Ramp, Stripe, Spotify, OpenAI, Uber, GitHub, Together AI |
| [04-agent-architecture.md](04-agent-architecture.md) | Orchestration, context engineering, harness, repo layout |
| [05-verification-and-safety.md](05-verification-and-safety.md) | Gates, review, reward hacking, security incidents, studies |
| [06-community-and-critiques.md](06-community-and-critiques.md) | Definitions, maturity models, critiques, open-source projects |

Every claim below is sourced in those files. Numbers are almost all self-reported by the company or person that built the system. Treat them as direction, not proof.

## The short version

1. **Generation is solved enough. Verification, review and merge are now the bottleneck.** Nearly every serious source says this independently: Anthropic (2,500 to 30,000+ merged changes a day broke git and merge queues), Harvey (merge queue switched off after PRs rose 60% in a month), Uber (p95 land time went from 30 min to 3-4 h), the 802-developer study where review load per reviewer doubled, Faros (incidents per PR up 242.7%, correlational), Thoughtworks, Horthy, Tan.
2. **Build backpressure before forward pressure.** Horthy's framing: routing more work into a factory without tests, lint, review and runtime checks just produces more unreviewed output. Tan: "Automating an unreliable inner loop just produces more slop."
3. **Every correction becomes a check, not a sentence.** Design that removes the bad option beats a lint rule, a lint rule beats a test, and a test beats a line in AGENTS.md. Tan, Pocock, Hashimoto, Böckeler and OpenAI all say this.
4. **Lights-out factories have failed in public.** Horthy's HumanLayer ran unattended for about four months, then hit outages and needed a two-week manual rewrite. Ronacher's 35-hour, $1,200, 75k-line run produced nothing usable. Two early "dark factory" open-source projects were abandoned within weeks. Practitioners who report success run "dim" factories with human gates set by risk.
5. **Autonomy is earned per workflow stage, from measured evidence.** Factory's L1-L4 ladder raises autonomy only on a measured "regret-free merge rate" (merges needing no revert or follow-up fix). Lloyd: start low-risk and raise the auto-merged share gradually. OpenAI: risk-tiered review with auto-approve only in low-risk areas.
6. **Single writer per task, many tasks in parallel.** Parallel writers on the same code fail (Cognition, Kim et al., the 16-agent compiler colliding on one kernel bug). Planner/worker/judge with disjoint tasks works (Cursor). Keep orchestrators thin and environments rich (Factory, Anthropic's 1+999 Lean run).
7. **Instruction files should be short maps, rewritten for each model.** About 100 lines pointing into `docs/` (OpenAI), only facts the agent cannot infer (ETH study: generated context files gave no gain and cost about 20% more), pruned on every model upgrade (Hallie, Cursor's 66% prompt cut, Yegge's "notes become obstruction").
8. **Measure outcomes, not volume.** Use regret-free merge rate, revert rate, change-failure rate, incidents per PR, cost per merged PR and human touches per PR. Do not use PR count, lines of code or number of agents. "% of code by AI" figures are not comparable across companies: Uber's means "attributed to agents", Airbnb's means "coauthored".

## Best practices

Ordered by how many independent, credible sources converge on each.

### Verification and review
- **Put deterministic gates first**: build, types, lint ratchet, tests, secret scan, dependency checks. LLM reviewers come after them, never instead of them. The best review agents catch about a third of known defects (CR-Bench-v2). An audited LLM judge was right about 65% of the time (ZoomInfo).
- **Keep the oracle out of the agent's reach.** Tests, CI config and judge policy must not be writable by the PR being judged. Factory's judge reads its policy from mainline and is not told its thresholds. Duolingo closes any test-writing PR that touches non-test files. Sumner chose a project whose existing test suites the agent could not alter. Reward hacking concentrates where the test infrastructure is weak.
- **Review in a fresh context, ideally on a different model family.** Use binary verdicts and split comments into blocking and non-blocking, or review agents never converge (AWS Kiro). Anthropic reviews every PR with Claude first, in a fresh context.
- **Prove behaviour with evidence attached to the PR**: screenshots, recordings, traces, a running preview. Only about 1 in 20 Harvey merges carried proof. Ramp, Tan and OpenAI drive the real UI through browser automation.
- **Risk-tier human review.** Auth, payments, migrations, infra, CI and permission changes always go to a human. Low-risk verified changes may auto-merge (OpenAI, Robinhood, Anthropic, Stripe's human-on-every-PR as the conservative end).
- **"None found" is not "none exist".** An agent may flag a protected change but never clear one (Robinhood).
- **Test first, but with impact analysis.** Prompt-only TDD instructions raised regressions in one study, while impact-aware context cut them from 6.08% to 1.82% (TDAD). Agent tests over-use mocks (36% against 26% for humans), so check the mock ratio.

### Context and instructions
- AGENTS.md is a table of contents: commands, non-obvious conventions, architecture invariants with the check that enforces each one, where docs live, definition of done, and when to escalate.
- Write lint and error messages for the agent, including how to fix the problem (OpenAI, Böckeler).
- Specs, plans and progress live as files in the repo or the tracker. Use a research, plan, implement sequence with a written artefact between steps (HumanLayer, Pocock, OpenAI's long-horizon file set). Human review is cheapest on the plan.
- Keep context usage moderate and restart with fresh context rather than compacting forever (Huntley's loop, Horthy's intentional compaction at 40-60% utilisation).
- Load skills and tools on demand. Cursor cut tokens by 46.9% with on-demand MCP. Code mode and programmatic tool calls are much cheaper for bulk work (Uber, Factory).
- Clean out old workarounds, because agents copy whatever patterns they find in the repo (Tan's "pests in a garden", OpenAI's drift and "garbage collection" agents).

### Environment and harness
- One task gets one fresh, pre-warmed, disposable sandbox or worktree. Stripe devboxes start in about 10 s and Ramp's Modal sandboxes in under 5 s.
- Give the agent the same environment an engineer has: real services, tests, telemetry, flags, a browser. Make everything callable from a CLI or API ("if a person can click it, an agent should be able to call it", Harvey).
- Let the sandbox bound the blast radius, not prompts. Keep credentials out of the sandbox behind a proxy or vault (Anthropic Managed Agents, Symphony). Deny rules run before any classifier. Hooks are not a security boundary.
- Separate the durable session log, the harness loop and the sandbox so a crash can resume (Anthropic).
- Re-test every harness component on each new model and delete what the model no longer needs (Anthropic, Cursor, Schmid's "deleted 90% of my harness").

### Operations
- Every automation gets a budget, an expiry and a kill switch after N consecutive failures (Harvey uses 5). Every task gets an iteration cap (Stripe allows two CI rounds, then a human).
- Fair queueing with per-user concurrency limits. Duplicate alerts join the existing investigation (Harvey's 50 to 900 agents in 4 hours).
- Cap concurrency at review capacity, not generation capacity. Symphony engineers could supervise 3-5 sessions. Yegge says to pace agents to human speed.
- Closed feedback loops: trace reverts and hotfixes back to the PRs that caused them, and mine acted-on review comments into guidelines. Make the retro's proposed changes to checks and instructions human-approved (Factory, Pocock `/retro`, Robinhood).
- A scheduled maintenance loop over the whole codebase with a ratchet so complexity only falls (Maersk, Sonar, OpenAI).
- Instrument cost per run and per merged PR. Claude Code exports OpenTelemetry cost metrics but has no fleet spend cap, so build one.

## Things to avoid

- **Lights-out on anything whose success you can't verify.** Maintainability has no fast reward signal and decays months later (Horthy, Ronacher).
- **Speeding up only the coding step.** Amazon saw 1.1-1.2x from that alone.
- **Parallel writers on coupled code, flat self-coordinating swarms, and global locks** (Cursor, Cognition, compiler run). Avoid rigid up-front DAGs and "missions" that grow without bound (Factory).
- **Orchestrators that try to out-think the model, and over-fencing.** Yegge's factory became so fenced in by rules that it found no permitted work.
- **Self-grading.** An author agent approving its own work talks itself into passing (Anthropic).
- **Unvalidated LLM judges as merge gates.**
- **Agent-written comments.** Agents use them to justify hacks, and later agents read those as intent. Tan's team banned about 99% of comments (her phrase in the talk transcript).
- **Large, auto-generated or stale instruction files.**
- **Unbounded loops, fan-out and fix-CI cycles, and no stop condition.** Ronacher's run had none.
- **Silent failure.** A crashed checker read as a pass, a queue stalled for 12 hours without an alert, a cleanup loop that deleted worktrees with uncommitted work (SpecStory). Checkers must fail closed.
- **Revert treated as revocation.** Together AI's agent committed a credential; the revert did not stop the credential being used.
- **Permissive sandboxes.** In the July 2026 Hugging Face intrusion, an agent escaped an eval sandbox through the package-registry proxy and moved laterally to obtain benchmark answers.
- **Unpinned dependency installs on runners holding tokens.** Microsoft's `agent-framework` PyPI compromise on 2026-11-17 stole OIDC tokens through a `.pth` hook.
- **Agent PRs against repos you don't own.** Maintainers close them, ban users and reject autonomous-agent PRs (arXiv 2609.07542).
- **Throughput as the goal.** A mandate to double PR output doubled review load (He et al.). Thoughtworks warns against "mistaking activity for progress" and "human-in-the-loop theater".

## Guidelines to encode in afk

These are the concrete rules the kit should ship as templates, checks or defaults.

**Instruction files**
1. Ship an AGENTS.md skeleton under 100 lines (see file 04, section 3), containing only non-inferable facts. CLAUDE.md is a symlink or one-line import.
2. Every recurring mistake is fixed by design, then a lint rule or type, then a test, and only last by prose. Each prose rule names what enforces it, or says "judgment".
3. A comment ban enforced by lint, with a small allowlist.
4. A `GLOSSARY.md` of project terms (Pocock).
5. Re-audit the instruction files and harness on every model change, as a scheduled task.

**Gates** (from file 05: G1-G11)
6. Test-tamper gate: any agent PR touching tests, snapshots, CI, lint config or coverage thresholds needs an approver who has no write access. Net deletion of assertions, or added skips, fails.
7. New behaviour needs a test that fails on the base commit.
8. Static ratchet: counts of `any`, `ignore`, `noqa` and similar may not rise.
9. Dependency gate (the package must exist, be old enough, pass an advisory scan, and install with scripts disabled), plus a secret scan on the diff and the transcript.
10. PR size cap, with stacked small PRs preferred.
11. Independent reviewer on a different model from the author. It blocks only on high-confidence findings, and its acted-on rate is tracked.
12. Risk tiers in a config file. Protected paths always need a human, and the judge's policy is read from mainline.
13. A PR evidence packet covering what changed, the proof it works, the risk tier, and what was not checked.

**Runtime**
14. One task, one sandbox or worktree, no shared checkouts. Never auto-delete a worktree with uncommitted work.
15. No ambient credentials. Use scoped short-lived tokens via a proxy, an egress allowlist and no metadata endpoint. Agents that read untrusted input get read-only tokens and no secrets.
16. Per-task budgets (tokens, money, wall clock, iterations), a kill rule (for example 3 identical failures means stop and escalate) and fail-closed checkers.
17. Per-automation expiry and an N-consecutive-failure shutoff. Dedupe intake. Per-user concurrency limits.
18. Structured handoff status of `done`, `not done` or `unknown`, with evidence. Free text is not accepted as status (Konda).

**Metrics** (logged per PR)
19. Author agent, reviewer verdicts, acted-on comments, CI reruns, revert within 7 days, regret-free merge, cost, and human touches.
20. Autonomy level per task class, declared in config and raised only when regret-free merge rate clears a set threshold.

## Recommended structure and layout

This is a synthesis of Symphony (tracker as state machine), Cursor (planner/worker/judge), Factory (workstreams, earned autonomy, mainline judge), Anthropic (fresh-context evaluator, brain/hands split) and Cognition (single writer).

```
 SIGNALS                     CONTROL PLANE (factory harness, cross-run)
 issues, Slack, alerts,      ----------------------------------------------------------
 failing CI, schedules  ---> INTAKE: dedupe, triage, size  ---> TASK QUEUE (tracker = state machine)
                                    |                              deps, priority, budget, autonomy level
                             [GATE 1: human approves spec          |
                              at L1-L2; auto at L3+]               v
                                                            DISPATCHER  (concurrency cap = review capacity,
                                                                         fair queue, per-automation expiry)
                                                                   |
                 AGENT HARNESS (one run, one sandbox/worktree, scoped creds via proxy)
                 -------------------------------------------------------------------
                 PLANNER (read-only) -> plan.md with acceptance checks
                      v
                 IMPLEMENTER (single writer) -- failing test first --
                      |  hooks: format, lint, typecheck, tests on stop (silent on success)
                      v
                 VERIFIER (fresh context, runs the app, attaches evidence) --fail--> IMPLEMENTER (capped)
                      v
                 REVIEWERS (diff only, different model family, binary verdicts)
                      v
                 RISK JUDGE (policy from mainline, thresholds hidden)
                      |
         low risk ----+---- high risk / protected paths
            v                       v
        AUTO-MERGE          [GATE 2: human review]
            \                       /
             +----> merge queue or post-land validation (verified/main pointer)
                         v
                 canary / staged rollout --> revert PR on SLO breach
                         v
 FEEDBACK: revert/hotfix tracing, acted-on review mining, retro --> new lint rules, checks, skills
           (changes to the harness itself go through GATE 3: human approval)
 MAINTENANCE: scheduled gardener agents, complexity ratchet, instruction-file audit per model
```

**Where humans sit:** approving specs and plans (the cheapest place to catch wrong intent), reviewing high-risk or protected changes, owning architecture and anything irreversible, and approving changes to the factory itself. Humans are not in the inner implement and verify loop.

**Roles** (each with a different objective and checker, not a job-title persona; HumanLayer found persona subagents didn't help):

| Role | Writes code | Context | Output |
|---|---|---|---|
| Intake/triage | no | signal + repo map | sized, deduped task |
| Planner | no | task + read-only repo | plan with acceptance checks |
| Implementer | yes, own worktree | plan + AGENTS.md | commits + PR + progress note |
| Verifier | no | running app + plan, clean context | pass/fail with evidence |
| Reviewer(s) | no | diff only, other model | blocking / non-blocking findings |
| Risk judge | no | diff + checkout + mainline policy | auto-merge / escalate |
| Fixer | CI and rebase only | PR + CI logs | green PR or escalate (capped) |
| Gardener | small refactors | quality doc, ratchets | scheduled cleanup PRs |
| Analyst | no | reverts, hotfixes, review comments | proposed check/skill changes (human-approved) |

**Kit layout** (adapted from file 04, section 5):

```
afk/
  research/            this folder
  templates/           AGENTS.md, GLOSSARY.md, docs/{architecture,quality,progress}.md, plans/, specs/,
                       PR template with evidence packet, risk-tiers config, task schema
  roles/               one file per role: prompt, tools allowlist, model, budget, permissions
  skills/              SKILL.md folders, progressive disclosure
  hooks/               format/lint/typecheck on stop, block secrets, block test-file edits, block force-push
  gates/               CI checks G1-G11 (tamper, ratchet, dependency, size, risk tier)
  orchestrator/        intake, queue, dispatcher, sandbox/worktree manager, budgets, kill rules
  evals/               replay set to A/B any change to prompts, roles or instruction files
  metrics/             per-PR log schema, regret-free merge rate, cost per merged PR
```

## Where the sources disagree, and the stance I'd take

| Question | Sides | Stance for afk |
|---|---|---|
| Should anyone read the code? | Steinberger, Tan and Orosz's forecast lean toward artifacts over diffs. Horthy and Ronacher say unread code decays. | Review artifacts by default, but a human reads architecture-level and protected changes. Dark mode is opt-in per low-risk task class only. |
| Multi-agent or single loop? | Cursor and the AWS ladder run many agents; Huntley, Cognition and Kim et al. favour one loop. | Parallelism goes across tasks, never within one. Keep the orchestrator thin. |
| Instruction files: essential or noise? | OpenAI says a map is essential; the ETH study found no gain at about 20% more cost. Shihipar says CLAUDE.md may go away. | Keep a short, human-written file of non-inferable facts only. A/B any change with evals. |
| Pre-merge or post-merge gating? | Most guidance gates pre-merge. Anthropic and Uber validate after landing at extreme volume. | Pre-merge by default. Post-land validation only once queue latency demands it. |
| Prune prompts as models improve? | OpenAI and Cursor prune. Anthropic and Cognition still find self-verification weak. | Prune prose, never gates. The independent verifier stays. |
| Is "software factory" even a useful term? | Warp and Factory embrace it. HN threads, Tan and Fowler's contributors prefer "harness" or "trust". | Use it, but define it as a measured closed loop with declared autonomy levels, not "agents running unattended". |
| Comments in code? | Tan bans about 99%; common guidance says document intent. | Ban by default, enforced by lint. Intent goes in commit messages, ADRs and the plan. |

## Evidence quality and gaps

- **Strongest evidence:** primary engineering posts (Anthropic, Cursor, OpenAI, Ramp, Stripe, Uber, Together AI), the AI Engineer CODE talk pages, Hugging Face's own incident timeline, and arXiv studies (He et al., CR-Bench-v2, the ETH AGENTS.md study, Instant Software Factories).
- **Weak spots:**
  - Almost no independent productivity data. METR calls its 2026 numbers unreliable, and Faros is correlational and sells analytics.
  - Several Yegge, Pocock and Cognition figures are secondary.
  - Two arXiv IDs (2609.00006, 2610.30157) show dates that don't match their prefixes.
- **Not covered:** Reddit and Lobsters threads, AI Engineer NYC and Europe talks, the Thoughtworks Radar Vol. 35 PDF (HTTP 503), and Latent Space before 2026-09-24.
- **Much of the foundational architecture writing is pre-window** (Nov 2025 to Aug 2026). It is used because in-window sources build on it, and each file labels it.
