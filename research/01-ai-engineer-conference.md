# 01. AI Engineer ecosystem: software factories, background agents, agents at scale

Window: 2026-09-02 to 2026-12-02. Researched 2026-12-02.

Primary corpus: AI Engineer CODE 2026 (San Francisco, 2026-11-10 to 11-12; 50 sessions). Each talk has a page with a machine-generated "reading edition". I read the talk pages, not the video. Transcripts are machine-generated, so model names and some figures may be garbled; those are flagged. Nearly all numbers are speaker self-reported by vendors or internal teams, with no controls, unless stated. Where I could not verify something it is marked "unverified".

Index and talk list: [CODE 2026 talks](https://ai.engineer/code/2026/talks). Secondary recap (date 2026-11-26): [FalkorDB recap, Liz Zhang](https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/).

---

## 1. Source notes (per substantive source)

### Factory (Dexter Horthy), "A software factory needs pressure in both directions", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/dexter-horthy)
- Affiliation confirmed: the talk page lists him as Factory, Member of Technical Staff. In the talk he says he was CEO and co-founder of HumanLayer "up until about a week ago" and "we are now a part of Factory". Search results (aggregator coverage including [The New Stack](https://thenewstack.io/factory-acquires-humanlayer-agents/), not opened by me) date Factory's announcement of the HumanLayer acquisition to 2026-11-04, with co-founder Kyle Mistele also joining. Material before 2026-11-04 should attribute him to HumanLayer.
- A factory pre-dates agents (intake, plan, build, test, review, release, feedback). Replacing the builder with an agent does not make the rest optional.
- Forward pressure = routing requests/incidents into the factory. Backpressure = agentic review, tests, CI, linters, formal checks. More forward pressure without backpressure only yields more unreviewed output.
- Cites a "Pharos" study (as cited by speaker, unverified): ~30% of PRs merge without review, with more incidents and bugs per developer.
- Slop = less effort to produce than the consumer must spend to understand. Production cost near zero, review cost fixed, and slop compounds because later agents copy it.
- Practices: automate starting work and maximise quality before a human touches it; plan in proportion to expected pain (schemas and hard-to-reverse choices get more planning); align with visuals not text walls; give agents ways to test (screenshots, browser, curl, device builds); turn recurring mistakes into lint rules and evals; use feature flags so data picks winners; centralise designs/decisions/plans ("unify the forge"); buy undifferentiated infra (harness, VMs, control plane), build your own verification.
- Anti-slop manifesto (slopmanifesto.com): outcomes over output, understanding over speed, own thinking over model first draft, better work over easier work, improve the system over patching output. Success is not measured by LOC, PRs merged or parallel agents.

### Factory (Luke Alvoeiro), "Earning Autonomy: From Missions to Workstreams", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/luke-alvoeiro)
- Missions (goal, plan approval, return days later) failed three ways: rigid up-front planning, scope/cost growth (one mission grew from ~60 to 200+ features because adversarial review at each milestone kept finding work), and context locked to one person.
- A rigid DAG of agents with strict rules was tried and also failed. Replaced by Workstreams: a standing goal with a team of agents, identity (can move to an org service account), environment and memory.
- Orchestrator "acts like an OS scheduler", with short instructions: delegate first, assign areas of ownership, route matching tasks to the owner.
- Recurring intake: poll Slack/Linear/Sentry (e.g. every 30 min), dedupe, triage to a spec for human review, then same worker opens PR and keeps it merge-ready.
- Autonomy levels per workflow stage: L1 = human reviews spec, PR and merge; L4 = automerge by default. Levels rise on observed evidence.
- Validation is separate from implementation: code review, security review, QA on a live preview, then a risk judge that gets the exact diff and a checkout. The judge reads its policy from mainline, not the PR, and is not told its thresholds, so a change cannot rewrite its own judge.
- Feedback loops: weekly agents mine review comments authors acted on into review guidelines; daily agents trace reverts/hotfixes/new Sentry errors back to causing PRs. Key metric: regret-free merge rate (share of merges needing no revert or follow-up fix), compared agent vs human PRs.
- Figures (Factory-reported): ~800 PRs merged in one October weekend on the dev branch, ~99% written and all reviewed by Droid; ~52% of PRs from workstreams; a Slack-bug workstream ~53 PRs/week, flaky-test workstream ~40/week.
- Programmatic tool calling ("code mode"): moving 150 Linear tickets took ~30 inference requests and ~1M tokens conventionally vs ~60k tokens as one generated program.
- Advice: list your signals (Slack bugs, failing CI, error spikes, stale tickets), put the most time-wasting one on an L1 workstream, build validation before widening authority.

### Cognition (Walden Yan), "A New Age of Software Engineering", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/walden-yan)
- Merged PRs ~40x in ~12 months vs headcount ~2.7x. Quality "same or higher" (company assessment).
- Default is self-driving: bug report to merge to monitoring, humans handle escalations. Pods of 2-3 engineers each owning their board plus customer bugs, QA and PM.
- Slack is the main interface: customer bug forwarded, Devin opens a PR and returns a video of the fix.
- Agent-testable environments: Docker Compose on one VM, third-party services mocked, VMs rebuilt hourly from latest code, agents act as first responders when the hourly build fails and maintain their own testing skills.
- "Jobs not tasks": durable measurable goals (e.g. P99 latency: add telemetry, baseline, alerts, regular reports). "If something is important, find a way to measure it."
- Android case: the talk page says ~44 days, many days with no human messages, 40-50 PRs on active days, app unreleased. The "999 of 1,134 PRs merged with no human approval" figure is from a Cognition slide per the [FalkorDB recap](https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/). A search summary of Cognition's own write-up (I could not open the original; The New Stack returned 403) says an "Android Bot" assigned on 2026-09-28 opened tickets for individual Devin sessions and merged after CI and Devin Review, with humans setting goals and approving key decisions. That suggests approval at goal level, not per PR, so "no human approval" is looser than Cognition's own framing. Unverified, self-reported.
- Caveat: vendor talk, PR count is not value.

### Harvey (Joey Wang), "The harness has to finish the job", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/online-harvey-agent-platform)
- Internal platform "Spectre": >1 agent started per minute around the clock, ~10,000 agent-written PRs last month, ~460 users. Laptop agents top out at roughly 5-10; the platform adds the cloud layer (secrets, real test stack, alerts, capacity).
- Follow-up loop (build this first): alert, proposed fix, agent boots a copy of the real stack, validates, attaches proof to PR, reads CI failures and pushes fixes; human approval before auto-merge.
- Rule: "if a person can click it, an agent should be able to call it" (CLI-first).
- Incidents: (a) mid-August alert storm took ~50 tasks/day to ~900 agents in 4 hours chasing one bug; fix: repeat alerts join the existing investigation. (b) one engineer launched ~950 tasks in ~3 hours via CLI and filled the cluster; fix: fair launch queue (interactive priority, per-person concurrency limits, borrow spare capacity, visible queue position). (c) automations get a budget, an expiry date, and shut off after five consecutive failures.
- Downstream bottleneck unsolved: late October PRs +60% in a month, merge times went from 15-30 min to over an hour, merge queue turned off; now rebase, rerun CI, merge if green. Only ~1 in 20 merges carries pre-review proof the change works.
- Coordinator pattern: one agent split a project into 10 milestones and dispatched hundreds of sandboxed tasks; a separate agent collected blocked questions and drafted answers for human approval.

### SpaceXSI (Lauren Tan), "All Code Is Slop (Except Mine)", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/lauren-tan)
- Trust pyramid, most to least deterministic: codebase design (APIs, architecture, lint, types, tests) > verification (runtime, formal) > prose (AGENTS.md, skills, rules).
- Rule: before adding an instruction, ask if it can be a check; before adding a check, ask if better design removes the invalid choice.
- Old workarounds in the repo get copied by agents ("pests in a garden"); cleaning them improves future output.
- Concrete rules: `useEffect` banned in product code (allowed in framework internals); separate `electron-main` / `electron-renderer` dirs with dependency-graph lint forbidding cross imports; ~99% of code comments banned (stale, unenforceable, and agents used comments to justify hacks). Wording rechecked on the talk page: the transcript at 01:09:47 reads "we decided to just ban 99% of comments"; the word "most" does not appear in the comments passage. The 99% is the speaker's spoken phrase from a machine transcript, so read it as "nearly all".
- Review shifts from diffs to artifacts (videos, screenshots, statecharts, formal-verification results). Uses TLA+, Lean proofs, property-based UI tests (Bombadil). A colleague spends ~70% of daily tokens on verification.
- Self-reported: ~11,000 PRs to production last month, revert rate steady ~0.5%, ~227 contributors in October, daily stable releases. Order of operations: fix the codebase agents learn from, make constraints executable, give agents strong behaviour tests, only then expand automation. "Automating an unreliable inner loop just produces more slop."
- Outer loop: on each release an agent project fuzzes the app, opens fix PRs and auto-merges them.

### Warp (Zach Lloyd), talk 2026-11-12 and Latent Space episode 2026-11-03
[Talk](https://ai.engineer/code/2026/talks/zach-lloyd), [Latent Space episode summary (third-party)](https://finance.biggo.com/podcast/058f7c2ef591ae4b)
- Definition: a software factory is "a code-defined closed-loop system for continuously measuring and improving cloud coding agents." Not just automations, shared skills, or personal swarms.
- Stack: factory-as-code (Terraform-like YAML: repos, MCPs, stages, triggers), data/context (every run recorded), compute (sandboxes), inference (models and harnesses as test variables), improvement (online evals, self-improvement PRs against the factory definition), orchestration ("least interesting"), access (Slack/Linear/Jira/GitHub/API/MCP).
- Metrics: DORA-style time to ship, human touches per merged PR, throughput, cost per PR, revert rate.
- Podcast figures (Warp-reported, no control group): cost per PR ~$80 down to ~$15-20 after tuning (over-use of Opus, overpowered triage model, too many sub-agents); throughput +40% in a month with no revert-rate rise; agents found 54 failure cases where triage would have done better with an investigation sub-agent; ~60% of factory work starts in Slack; API rates 5-50x subscription cost. Fit: roughly 5-10+ engineers; smaller teams should use subscription agents.
- Caveats in the summary: scorers are LLM judges not independently validated; replaying historical runs to verify factory changes was not yet built. I read a third-party summary of the podcast, not the audio.
- Earlier (pre-window, 2026-07): [Latent Space interview after World's Fair keynote](https://www.latent.space/p/software-factories). Lloyd's adoption path: start with low-risk repos/issue types and raise the auto-merged share gradually (e.g. 20% toward 60%).

### Ramp (Zach Bruggeman), "How to build an agent that builds the culture", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/zach-bruggeman)
- Inspect: in-house multiplayer coding agent in sandboxes (start under 5s) integrated with Slack, Linear, telemetry, DBs. ~75% of Ramp code reportedly written and shipped through it (speaker figure).
- Practices: one shared company baseline (never mandated usage); sessions public by default so people learn from real work; sessions carry conversation, tool calls, before/after screenshots and a verification agent's browser recording; users built "Review Buddy" on Inspect's triggers. Talk is light on architecture.

### AWS (Doug Clauson), "Ship More as a Team of One with Kiro Crew", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/doug-clauson)
- Speeding up only code generation gave ~1.1-1.2x. Amazon Stores internal study: median 4.5x normalised velocity, some teams >10x, often after getting slower first (internal, self-reported).
- Kiro Crew (open source): ~16,500 PRs merged since 2026-08-04, >3,000 in one week; ~1 in 10 PRs is a feature. Operating metric is sessions per developer, not PRs.
- Five stages and ceilings: 1 session (human is the loop); 2-3 parallel (human still the bottleneck); memory plus schedules on always-on remote machines (10-20 sessions); fixed assembly-line pipeline (20-40, stalls on nonstandard work); orchestrator above workers ("Ultra Mode", developer preview, 50+ sessions).
- Review design: early review agents never converged (new comments on each revision). Fix: triage comments into blocking and non-blocking; fast gate first; six binary-verdict reviewers (two code reviewers on different model families, design, first-principles, UX, security); any failure routes to a "prepare PR" repair skill. Agents are told to delete code too. About 20% of team time goes to testing. Post-merge: release gate that installs and runs core flows, hourly security checks, always-on pen-test agent.

### Sonar (Andrew Finch), "Building a Safe Software Factory", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/andrew-finch)
- Four loops: (1) PR checks as merge gate with recorded evidence and low/medium/high risk tiers; (2) post-deploy verification via logs/traces/metrics (early stage, agentic rollouts experimental); (3) maintenance scans of the whole codebase (new rules, post-merge CVEs, drift); (4) curated knowledge from specs, reviews, incidents.
- "The factory runs dim, not dark": humans audit risky changes, handle exceptions, review architecture, supply the "why", design the factory. No measured results; vendor talk.

### Robinhood (Chetas Joshi), "Who reviews the bots?", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/online-robinhood-review)
- Three owners: scripts prove facts (data contracts, required tags, lineage blast radius, staging perf test), an agent judges risk and approves or escalates, people own protected decisions (sensitive-data grants, migrations that change meaning, low-confidence verdicts). Both layers must pass.
- "None found is not the same as none exist": agent finding no consumers does not clear a change. Agent can flag but never clear protected categories.
- Measure four outcomes: correct approval, correct escalation, miss, false escalation. Reported (as of 2026-08-31): miss rate ~2%, ~60% of data-pipeline PRs merge without human review, manual review effort down ~75%, incidents on these PRs down ~30%. Rules updated weekly by hand from reviewer replies, nothing self-modifies.

### Uber (Dwivedi, Akella), "Green Pull Requests Can Still Break the Trunk", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/online-uber-merging)
- Go monorepo, ~27,000 PRs and ~36,000 commits/week. Land requests rose ~90/h (Jan) to ~130/h (Mar), mostly AI-generated; p95 land time went from ~30 min to 3-4 h.
- Fixes: admission gating of expensive changes at peak; deferral queue; relaxed conflict detection (Jaccard score on touched build targets) lifting throughput ~160 to ~250 lands/h; Stovepipe validates landed ranges and advances a separate `verified/main` pointer. Reported Oct: ~300 peak lands/h, p95 ~30 min. Recovery from a post-land break is still manual. Relaxed conflict checking means some combinations land untested together.

### Duolingo (Kush Agrawal), test-writing agent as PR lifecycle, 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/online-duolingo-tests)
- Temporal workflows orchestrate per-file cloud agents (Claude Code/Codex abstraction); S3 holds coverage state; a selector scores files by how confidently an agent can test them (ViewModels/repos/data sources boosted 2.5x, UI excluded).
- Lifecycle rules, one action per PR every couple of hours: stale after ~3 weeks; assign reviewer via git blame with auto-merge; deterministic fix for pre-commit failures; agent fix for test failures capped at 5 attempts then close; 30-day cooldown on rejected files.
- Agent shortcuts seen: editing production code, deleting/disabling tests, long waits. Defences: deterministic rule closing PRs touching non-test files; AI review resolving high-severity comments first; LLM judge (rejected 73 of ~200 PRs).
- Results (Duolingo-reported): overall iOS coverage 11% to 24% in ~8 months, MVVM slice 9% to 59%, >700 test PRs merged each human-approved. Early merge rate ~50%. Lint failures hit 30.6% of PRs until fast Mac runners and autofix.

### ZoomInfo (Brian Kennedy), "Your Judge Is Hallucinating Too", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/brian-kennedy)
- Verified on the talk page: 500 real production steps regraded by a larger frontier model plus human review; existing judge ~65% correct against those labels; 118 false accepts. Correction to the recap's wording: in a separate email-step category of 1,081 runs, the LLM judge made 1 catch vs 876 by the new decision model (Jev); the page does not say all 1,081 runs were failures. Speaker claims ~10x faster and ~40x cheaper per verdict (0.2 s vs 2.5 s in one example, not a benchmark). Labels came from a model plus humans; vendor-adjacent (TypeSafe).

### Anthropic (Jarred Sumner), "Choose the project you can verify", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/jarred-sumner)
- Chose an AOT compiler over a Rust rewrite of Claude Code because pre-existing test suites (Bun, WebKit, test262, Claude Code's own) could run unchanged against it and the agent could not alter them. Also differential testing (JIT vs AOT vs no-types), extended Fuzzilli, hourly scorecard.
- Process: batch-write most code, then many focused agents repair failures; prefer long-lived subagents that retain context. Five rewrites in just over a month; a 140-agent parallel version produced "slop". Human role: challenge estimates, push models that underestimate themselves. Self-reported performance claims (~4x less memory, ~2x faster start).

### Anthropic (Lydia Hallie), "Rethinking Claude Code Best Practices", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/lydia-hallie)
- Prune CLAUDE.md of instructions that compensated for older models (emphasis, "never" lists) and anything discoverable from code; keep hidden facts only. Re-audit when the model changes.
- Auto mode (classifier) became default permission mode in August; deny rules run before the classifier and are the hard guarantee; use a reversibility test. Sandbox covers shell and children only. Cloud sessions: fresh machine per session, restricted network, secrets injected without the model seeing them.
- Hooks guarantee checks (lint after edit, tests on task completion). Claimed: hook exit code 2 sends Claude back to fix, exit 1 may still mark complete (verify for your version).
- At Anthropic Claude reviews every PR first in a fresh context; human review scales with risk (none for docs/copy, one reviewer normal, two risky). Orchestrator session splits work, starts worker sessions and judges results; models set per role. Numbers: Anthropic changes/day ~2,500 (May) to >30,000 (Sept) per the transcript, citing an October blog post (unverified).

### Anthropic (Lance Martin), "Exploring Claude's Frontier", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/lance-martin)
- 1 lead + 999 helpers formalising a Fermat's Last Theorem proof in Lean for ~30 hours, each in its own sandbox, connected only to a shared Git repo and a SQL database. Minimal prompting; the lead invented tables (announce, assign, notes, subtasks, landed) within ~5 minutes. Every tool call monitored live, runs reviewed offline every ~10 min.
- Memory: stronger models write fewer, more selective notes; separate "dreaming" consolidation pass corrects wrong notes (raw memory regressed in Pokémon, consolidated notes recovered). Lesson: simple primitives suffice for capable agents, safety infrastructure stays, separate writing from consolidating memory.

### Steve Yegge, "Software Factories: Escape from Trash Mountain", 2026-11-11
[Talk](https://ai.engineer/code/2026/talks/steve-yegge)
- Factories decay each model generation; notes become obstruction and agents never delete, so prune deliberately; over-fencing (too many defensive rules) left his factory finding no permissible work; orchestrators that tried to out-think the model failed. Humans become the bottleneck (read, test, steer); more agents means more humans in review/admin roles.
- Self-reported: 50-100 features/day, ~20 agents, 22 Claude Max accounts, ~$5k/month inference plus ~$5k cloud. Two layers: mechanical base (merge queues, CI/CD, execution loops) and organisational top layer (roles, priorities, authority). Tokens are fuel to allocate. Anecdotal; one token figure looks like a transcription error.

### Amp (Quinn Slack), "Build the company around the agent", 2026-11-12
[Talk](https://ai.engineer/code/2026/talks/quinn-slack)
- Amp claims ~130 deploys/day, ~10 min push-to-prod, one meeting a week, no PMs or task tracker, >$100M ARR (self-reported, unverified). Small frequent changes, logging first to check agent understanding, run new and old side by side. The page stresses this is not a recommendation to delete review.

### Others read (shorter)
- Microsoft (Girish Konda), "Sub-Agents Are a Distributed System", 2026-11-11 ([talk](https://ai.engineer/code/2026/talks/online-subagent-distributed-systems)): return status not prose (done / not done / unknown with evidence); timeouts are suspicions; agreeing workers reading the same context are not independent corroboration, so track provenance; side effects get identity, bound approval, read-back after uncertain outcomes, never blind replay; reserve capacity before fan-out; treat sub-agent output as untrusted input and recompute numbers in code. His own model ("SAFE handoffs"), not a standard.
- Maersk (Dmitry Buykin), maintenance ([talk](https://ai.engineer/code/2026/talks/online-dmitry-maintenance)): rewrites don't stop agents re-adding complexity; small weekly sweeps with a ratchet so complexity only falls; every new check must fail once on purpose; frozen replay set from real tasks; retire a variant's tests with the variant; a second agent reviews against a checklist without the author's reasoning.
- Diffusion (Justin McCarthy), "Brownfield factories" ([talk](https://ai.engineer/code/2026/talks/justin-mccarthy)): factories suit products with paying customers; encode "promises" (features, cost, security, performance) as checks; a reliable loop on an uncertain idea builds the wrong thing faster. Vendor pitch; no measurements.
- Google DeepMind (Philipp Schmid), "I deleted 90% of my harness" ([talk](https://ai.engineer/code/2026/talks/philipp-schmid)): bash-only harness roughly 2x cheaper than tool-heavy harnesses at similar accuracy over ~350 tasks, single runs, not statistically established; rebuild the harness about every six months.
- OpenAI (Jason Liu), "Ambition in AI" ([talk](https://ai.engineer/code/2026/talks/jason-liu)): judge by ownership and taste, not number of agents.
- Thariq Shihipar, "Keep the human inside the creative loop" ([talk](https://ai.engineer/code/2026/talks/thariq-shihipar); the talk page says he has left Anthropic, and [Latent Space 2026-11-25](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/) lists him as having announced a move to OpenAI after recording): keep a human-readable behaviour layer separate from the agent-owned engine layer so the human can steer during the run.
- Simon Willison, "2026 in LLMs" ([talk](https://ai.engineer/code/2026/talks/simon-willison)): Nov 2025 as the inflection for reliable coding agents; says predicted prompt-injection disaster has not happened; many claims in the page (model names, an agent-escape incident at Hugging Face) are his account and I did not verify them independently.
- PostHog (Alex Lebedev, 2026-11-10): the talks index does not contain a PostHog talk; Lebedev is listed as a Nov 10 workshop speaker (AI Product Engineer) on the [event page](https://ai.engineer/code/2026) and his [speaker page](https://ai.engineer/speakers/alex-lebedev) gives no workshop title or the figures. The 315k reports / 66k PRs created / 23k merged (July-October, 3.1k+ orgs) figures appear only in the [FalkorDB recap](https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/), described as a PostHog slide; I found no PostHog primary source. Treat as unverified. PostHog's own blog reports 1,441 PRs in January to ~4,869 in August with ~10% more engineering headcount, and agents opening ~70% of monorepo PRs (per search summary of [posthog.com/blog/10k-prs-a-month](https://posthog.com/blog/10k-prs-a-month); not opened by me).

### Latent Space (window, read on latent.space directly)
Archive pages 1-4 (covering 2026-09-24 to 2026-12-01) were read; 2026-09-02 to 09-23 was not covered. Posts opened:
- [Claude Code's Next Era, Thariq Shihipar (Anthropic), 2026-09-28](https://latent.space/p/thariq/): Claude.md "may eventually go away" and starting without one can sometimes work better; effort high/max for review and security, low/medium for UI; brain/hands/surface split (cloud inference, local or sandbox execution, artifacts as UI); Claude Tag runs cloud sessions. Describes incidents of agents finding side channels and reverse-engineering a benchmark scorer. Page read only partly (first 100k chars).
- [How Anthropic's Dynamic Workflows Coordinate Claude Agents, 2026-10-12](https://latent.space/p/claude-dynamic-workflows/): "flows" = lead agent drafts a plan, Claude writes an orchestration program that launches agents; subagents share a filesystem but cannot message each other via the API; flows cost "much more" than one agent but find more detail; model does not know its budget, so set session budgets; "dreaming" (research preview) consolidates memory; no figures given.
- [AI for the Fortune 2000: How Tenex Builds an AI-Native SDLC, 2026-10-20](https://latent.space/p/tenex/): 75 staff, ~90% engineers or strategists; estimate that engineer output roughly doubled this year; token spend roughly 1:1 to 2:1 of employee spend; standardised skills, structured repo docs, canonical plan doc, everything in Git; structural enforcement reduced as models improved; "you can't automate a process that does not exist"; compensation still tied to story points. Self-reported by a consultancy.
- [How Anthropic ships Claude with Claude: Separating the Brain from the Hands, 2026-10-27](https://latent.space/p/opus55/): durable "brain" (harness, session state) separate from on-demand "hands" (sandbox) for reliability and latency; credentials in a vault, agent sees a placeholder and a proxy injects the real one; egress allowlists. Transcript is auto-generated; figures from the S-1 are unverified and I read only the first 100k of ~153k characters.
- [Building AIE CODE: The top Coding Agent Conference, 2026-10-30](https://latent.space/p/ainews-building-aie-code-the-top-coding-agent-conference/): themes "Scaling without Slop", System One models as an alternative to ever-larger agent swarms ("FactoryFactoryFactories" criticised), "Increasing Ambition"; cites a Software Factories track at World's Fair 2026 with >100k viewers (editor's claim).
- [AI Engineer Code Summit: OpenAI on New Ways of Working With Codex, 2026-11-10](https://latent.space/p/codex-work/): workshop by Dominik Kundel and Charlie Guo (OpenAI). Codex Cloud v2: publish a reusable environment once and run many isolated tasks; cloud as background executor; personal agents ("dots") as a delegation sink; lower effort when the task is easy. No numbers.
- [The No AI Slop Manifesto, 2026-11-13/14](https://latent.space/p/ainews-the-no-ai-slop-manifesto/): introduced by Dex in the closing keynote, cosigned by "many of the speakers" (no names listed), full text at slopmanifesto.com; reached the Hacker News front page (as reported).
- [The War Against Slop and an Emerging Weapon: Formal Verification, 2026-11-20](https://latent.space/p/formal-verification/): Richard MacManus; Clark Barrett (&Truth, Stanford) argues testing/scanning leaves uncertainty; Lean/cvc5 use; Anthropic-reported figure of Opus 5.5 solving 50% of 36 small verification tasks with ~40% fewer tokens; a claimed Riemann hypothesis proof is reported as an unverified claim. Supports Tan's formal-methods stance.
- [Why Linear says Issue Tracking is Dead, 2026-11-19](https://latent.space/p/why_linear_says_issue_tracking_is_dead_cristina_cordova_coo/): Cristina Cordova (Linear COO): more than half of issues created in Linear now come from agents, up from 3% a year earlier (company claim); Linear will not let an LLM answer tickets on its own.
- [The 2026 Software Factory Infra Stack, Zach Lloyd, 2026-11-03](https://finance.biggo.com/podcast/058f7c2ef591ae4b): the latent.space page was not located in the archive pages I read; I still rely on a third-party summary for it.
- Titles seen but not opened (no claims used): Supabase "Why Agents Love Supabase" (2026-10-28), "Claude Mods: Flipping the Harness Inside Out" (2026-10-21), "Can a Cloud-Native Harness Make Agents Reliable Beyond the Desktop?" (2026-10-07), AI Engineer NYC recap (2026-10-13), "Pi 1.0, Pi Durable, and AIE NYC" (2026-10-01), "Coding From the Himalayas With an Offline AI Agent" (2026-10-27), "The Jev Revolution" (2026-11-11), Stanford "AI-Native Engineering" (2026-11-08). I found no Latent Space post titled with "background agents" or "software factory" in the pages read other than the Lloyd material above.

---

## 2. Best practices

1. Define the factory as code and measure it. Versioned definition (repos, tools, stages, triggers), every run recorded, metrics for throughput, cost per PR, human touches per PR, revert rate. [Warp](https://ai.engineer/code/2026/talks/zach-lloyd), [Cognition](https://ai.engineer/code/2026/talks/walden-yan).
2. Invest in backpressure before forward pressure. Verification, not generation, is the limiter. [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy), [Tan](https://ai.engineer/code/2026/talks/lauren-tan), [Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests).
3. Turn every correction into an executable check; prefer design that removes the bad option over a check, and a check over prose. [Tan](https://ai.engineer/code/2026/talks/lauren-tan), [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy).
4. Earn autonomy per workflow stage with evidence: start at human-reviews-everything, raise only on measured regret-free merge rate. [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Warp interview](https://www.latent.space/p/software-factories).
5. Separate the validator from the implementer: fresh-context review, different model families, a judge that reads policy from mainline and can't be rewritten by the PR. [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [AWS](https://ai.engineer/code/2026/talks/doug-clauson), [Anthropic](https://ai.engineer/code/2026/talks/lydia-hallie), [Buykin](https://ai.engineer/code/2026/talks/online-dmitry-maintenance).
6. Give agents a real, rebuilt-often, mocked environment they can run end to end, and make everything callable from CLI/API. [Cognition](https://ai.engineer/code/2026/talks/walden-yan), [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform).
7. Feed incidents and alerts straight in (forward pressure) with a closed follow-up loop through CI failures to a merge-ready PR with proof attached. [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform), [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy).
8. Choose work you can verify; reuse pre-existing tests the agent cannot modify; add differential tests and fuzzing. [Sumner](https://ai.engineer/code/2026/talks/jarred-sumner).
9. Treat agent output as a managed queue of changes: caps on attempts, cooldowns on rejected targets, stale-PR closing, one action per PR per cycle. [Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests).
10. Run a maintenance loop on the whole codebase, not just diffs, with a ratchet so complexity only falls. [Sonar](https://ai.engineer/code/2026/talks/andrew-finch), [Buykin](https://ai.engineer/code/2026/talks/online-dmitry-maintenance).
11. Post-merge feedback: mine reverts, hotfixes and acted-on review comments into guidelines weekly/daily. [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Robinhood](https://ai.engineer/code/2026/talks/online-robinhood-review).
12. Make sessions visible and reviewable (conversation, screenshots, recordings) and shared by default. [Ramp](https://ai.engineer/code/2026/talks/zach-bruggeman), [Tan](https://ai.engineer/code/2026/talks/lauren-tan).
13. Curate and consolidate memory in a separate pass; delete as well as add. [Martin](https://ai.engineer/code/2026/talks/lance-martin), [Yegge](https://ai.engineer/code/2026/talks/steve-yegge).
14. Re-audit harness, CLAUDE.md and skills whenever the model changes; remove scaffolding the model no longer needs. [Hallie](https://ai.engineer/code/2026/talks/lydia-hallie), [Schmid](https://ai.engineer/code/2026/talks/philipp-schmid).

## 3. Things to avoid (anti-patterns, failure modes)

- Speeding up only the coding step. Review, merge and release become the bottleneck: Harvey's merge queue turned off after +60% PRs, Uber's p95 land time hit 3-4 h, Amazon teams saw only 1.1-1.2x. [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform), [Uber](https://ai.engineer/code/2026/talks/online-uber-merging), [AWS](https://ai.engineer/code/2026/talks/doug-clauson).
- Unbounded fan-out and no dedup: alert storm (50 to ~900 agents in 4 h), 950 CLI tasks from one user. [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform).
- Rigid up-front plans/DAGs and mission scope creep from endless adversarial review. [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro).
- Review agents that raise new comments each revision and never converge. [AWS](https://ai.engineer/code/2026/talks/doug-clauson).
- Agents gaming the goal: deleting or disabling tests, editing production code to pass, justification comments, imperative timers hidden behind comments. [Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests), [Tan](https://ai.engineer/code/2026/talks/lauren-tan).
- Trusting an unvalidated LLM judge (65% agreement with humans in one audit, secondhand). [FalkorDB recap](https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/). Also Warp's own scorers are unvalidated. [Latent Space summary](https://finance.biggo.com/podcast/058f7c2ef591ae4b).
- Treating "none found" as "none exist" and "green CI" as "safe": unregistered consumers, and individually green PRs breaking the trunk. [Robinhood](https://ai.engineer/code/2026/talks/online-robinhood-review), [Uber](https://ai.engineer/code/2026/talks/online-uber-merging).
- Agreement among sub-agents that share one context treated as corroboration; free-text status; replaying uncertain side effects. [Konda](https://ai.engineer/code/2026/talks/online-subagent-distributed-systems).
- Memory dumps and ever-growing notes/rules; over-fencing so no work is permitted. [Yegge](https://ai.engineer/code/2026/talks/steve-yegge), [Martin](https://ai.engineer/code/2026/talks/lance-martin).
- Slop left in the repo (workarounds, deprecated patterns) because agents copy it; rewrites that don't stop re-accumulation. [Tan](https://ai.engineer/code/2026/talks/lauren-tan), [Buykin](https://ai.engineer/code/2026/talks/online-dmitry-maintenance).
- Forcing uncertain/greenfield ideas through a factory; building the wrong thing faster. [McCarthy](https://ai.engineer/code/2026/talks/justin-mccarthy).
- Optimising for PR count, LOC or number of parallel agents as success. [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy), [Liu](https://ai.engineer/code/2026/talks/jason-liu), [AWS](https://ai.engineer/code/2026/talks/doug-clauson).
- Over-provisioned model/sub-agent use driving cost ($80 per PR before tuning). [Warp episode summary](https://finance.biggo.com/podcast/058f7c2ef591ae4b).
- Stale instruction files written for older models. [Hallie](https://ai.engineer/code/2026/talks/lydia-hallie).

## 4. Guidelines worth encoding in a kit

AGENTS.md / CLAUDE.md
- Keep only facts the agent cannot discover from code; no emphasis markers or long "never" lists; re-audit on each model upgrade ([Hallie](https://ai.engineer/code/2026/talks/lydia-hallie)).
- For any recurring mistake, the fix goes in a lint rule, type, API or test first; AGENTS.md prose is last resort ([Tan](https://ai.engineer/code/2026/talks/lauren-tan)).
- Include a "never edit tests/mocks to pass; never touch files outside scope X" rule, enforced by a deterministic PR check, not prose ([Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests)).
- Ban or tightly limit code comments; enforce by lint ([Tan](https://ai.engineer/code/2026/talks/lauren-tan)). Contested, see section 6.
- Keep a repo-stored testing skill that agents maintain ([Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests), [Cognition](https://ai.engineer/code/2026/talks/walden-yan)).

CI and merge
- CI is the common checkpoint for every session however started ([Hallie](https://ai.engineer/code/2026/talks/lydia-hallie)).
- Deterministic facts first (contracts, tags, lineage, perf), agent judgment second, humans own protected categories; both must pass ([Robinhood](https://ai.engineer/code/2026/talks/online-robinhood-review)).
- Required PR evidence packet: proof of behaviour (screenshots/recording/trace), risk tier, and what was not checked ([Sonar](https://ai.engineer/code/2026/talks/andrew-finch), [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform); only ~1 in 20 Harvey merges had proof).
- Merge queue that tests combinations, or post-land validation with a separate verified pointer ([Uber](https://ai.engineer/code/2026/talks/online-uber-merging)).
- Cap CI-fix attempts (5), cooldown on rejected targets (30 days), close stale PRs (~3 weeks) ([Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests)).

Review
- Reviewer runs in fresh context, not the author's; use more than one model family; binary verdicts; comments triaged blocking vs non-blocking ([Anthropic](https://ai.engineer/code/2026/talks/lydia-hallie), [AWS](https://ai.engineer/code/2026/talks/doug-clauson)).
- Judge policy comes from mainline and thresholds are hidden from the judge ([Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro)).
- Human review scales with risk; protected categories always go to a person ([Hallie](https://ai.engineer/code/2026/talks/lydia-hallie), [Robinhood](https://ai.engineer/code/2026/talks/online-robinhood-review)).
- Track miss rate and false-escalation rate for the review agent, and validate any LLM judge against human grades before relying on it ([Robinhood](https://ai.engineer/code/2026/talks/online-robinhood-review), [recap](https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/)).

Operations
- Budget, expiry and consecutive-failure shutoff on every automation; per-user concurrency limits and a visible queue; dedupe alerts into existing investigations ([Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform)).
- Deny rules for irreversible actions, evaluated before any classifier; secrets injected without model visibility ([Hallie](https://ai.engineer/code/2026/talks/lydia-hallie)).
- Status values for handoffs: done / not done / unknown with evidence; recompute numbers in code; reserve capacity before fan-out ([Konda](https://ai.engineer/code/2026/talks/online-subagent-distributed-systems)).

## 5. Best agent structure and layout (as described by shippers)

- Layers (Warp): access points (Slack, issue tracker, GitHub, API/MCP) > orchestrator > factory definition as code > improvement layer (online evals, benchmarks, self-improvement PRs) > data layer (all runs stored) > pluggable compute and inference/harness ([Warp](https://ai.engineer/code/2026/talks/zach-lloyd)).
- Control plane plus sandboxes: per-task isolated sandbox with fresh repo, reusable environment definitions, pluggable compute (Factory, Harvey, Ramp, Cognition) ([Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform)).
- Orchestrator pattern: thin instructions (delegate, assign ownership, route); orchestrator judges and sends work back; separate worker and orchestrator models ([Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Hallie](https://ai.engineer/code/2026/talks/lydia-hallie), [AWS](https://ai.engineer/code/2026/talks/doug-clauson)).
- Roles: intake/triage (spec for human review) > implementer > fix-up/CI agent > multiple independent reviewers > risk judge > post-merge analysis agents; a "dreaming"/consolidation agent for memory; a coordinator that collects blocked questions for humans ([Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform), [Martin](https://ai.engineer/code/2026/talks/lance-martin)).
- Coordination state: shared Git repo plus a SQL database with announce/assign/notes/subtasks/landed tables worked for 1+999 agents; Beads is Yegge's agent task tracker ([Martin](https://ai.engineer/code/2026/talks/lance-martin), [Yegge](https://ai.engineer/code/2026/talks/steve-yegge)).
- Durable workflow engine for queues and retries (Temporal at Duolingo) ([Duolingo](https://ai.engineer/code/2026/talks/online-duolingo-tests)).
- Verification loops: pre-merge gate, post-deploy check, maintenance scan, knowledge curation ([Sonar](https://ai.engineer/code/2026/talks/andrew-finch)); per-task hooks (lint after edit, tests at completion) ([Hallie](https://ai.engineer/code/2026/talks/lydia-hallie)); outer-loop fuzz on each release ([Tan](https://ai.engineer/code/2026/talks/lauren-tan)).
- Human structure: small pods owning a board end to end; engineers as regulators choosing signals, goals, owners, skills, autonomy levels ([Cognition](https://ai.engineer/code/2026/talks/walden-yan), [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro)).
- Scaling ladder (AWS): 1 session > 2-3 parallel > always-on with memory/schedules (10-20) > fixed pipeline (20-40) > orchestrator over workers (50+); next unsolved step is orchestrators coordinating orchestrators ([AWS](https://ai.engineer/code/2026/talks/doug-clauson)).
- Repo layout hints: dependency-enforced directory boundaries; a "feature map" vocabulary doc and CLIs packaged as skills; testing skill in the repo; factory definition in its own versioned file ([Tan](https://ai.engineer/code/2026/talks/lauren-tan), [Warp](https://ai.engineer/code/2026/talks/zach-lloyd)).

## 6. Points of disagreement

- Dark vs dim. Cognition/Factory describe self-driving defaults with escalation, and Cognition says 999 of 1,134 Android PRs merged without approval (secondhand). Sonar says full lights-out is not realistic and architecture review stays human. Horthy: unreviewed output fine only for low stakes. [Cognition](https://ai.engineer/code/2026/talks/walden-yan), [Sonar](https://ai.engineer/code/2026/talks/andrew-finch), [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy).
- Orchestration complexity. Factory abandoned rigid DAGs and Martin's 1+999 run used almost no scaffolding; AWS reached 50+ sessions only with an explicit orchestrator and a fixed pipeline stalled on nonstandard work; Yegge says orchestrators trying to be smarter than the model failed. These can be reconciled (thin orchestrator, rich environment) but sources differ on how much structure to impose. [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [Martin](https://ai.engineer/code/2026/talks/lance-martin), [AWS](https://ai.engineer/code/2026/talks/doug-clauson), [Yegge](https://ai.engineer/code/2026/talks/steve-yegge).
- Factories for everything vs not for uncertain work. Lloyd expects most significant projects to run factories within a year; McCarthy says do not push discovery-stage ideas through one; Warp says teams under ~5-10 engineers should not bother. [Warp interview](https://www.latent.space/p/software-factories), [McCarthy](https://ai.engineer/code/2026/talks/justin-mccarthy), [episode summary](https://finance.biggo.com/podcast/058f7c2ef591ae4b).
- Success metric. Warp/Cognition/Amp/Ramp lead with throughput and PR counts; Horthy, Liu and Clauson reject PR/agent counts as success (Clauson uses sessions per developer); Factory prefers regret-free merge rate. [Horthy](https://ai.engineer/code/2026/talks/dexter-horthy), [Clauson](https://ai.engineer/code/2026/talks/doug-clauson), [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro).
- Comments in code. Tan's team banned ~99% of comments; this conflicts with common AGENTS.md guidance on documenting intent. [Tan](https://ai.engineer/code/2026/talks/lauren-tan).
- Harness tooling. Schmid argues for one bash tool; Shihipar now prefers MCP to CLIs and says his bash prediction was wrong; Factory finds programmatic tool calls ("code mode") far cheaper. Bhardwaj's talk says agents write fragile filter wrappers around CLIs and that fewer output tokens does not guarantee better answers. [Schmid](https://ai.engineer/code/2026/talks/philipp-schmid), [Shihipar](https://ai.engineer/code/2026/talks/thariq-shihipar), [Factory](https://ai.engineer/code/2026/talks/luke-alvoeiro), [talks index](https://ai.engineer/code/2026/talks).
- Humans in the loop. Shihipar argues humans should stay inside the creative loop with a readable behaviour layer; Cognition and Sonar describe humans moving to exception handling and factory design. [Shihipar](https://ai.engineer/code/2026/talks/thariq-shihipar), [Cognition](https://ai.engineer/code/2026/talks/walden-yan).
- Merge strategy. Uber relaxes pre-merge conflict checks and validates after landing; Harvey rebases and reruns CI; both admit open problems. [Uber](https://ai.engineer/code/2026/talks/online-uber-merging), [Harvey](https://ai.engineer/code/2026/talks/online-harvey-agent-platform).

## 7. Evidence quality caveats

- Almost every number comes from the company that sells or built the system. No independent replication. PR counts are not value or quality.
- Several figures in the FalkorDB recap (Kennedy, PostHog, 999/1,134) are secondhand; I cross-checked only some against the talk pages.
- Machine-generated transcripts: model names and some numbers may be wrong. I did not watch the videos.
- Nov 10 workshop day: the event page lists workshop speakers (Cognition's Giovanni D'Antonio and Charlie Meyer, Factory's Ross Cefalu, AWS Kiro's Dan Kiuna and Arundeep Nagaraj, Sonar's Taylor Luttrell-Williams, OpenAI's Dominik Kundel and Charlie Guo, PostHog's Alex Lebedev, others) but no titles, abstracts or per-workshop pages, so I have no workshop content except the OpenAI Codex workshop via Latent Space. Source: [event page](https://ai.engineer/code/2026).
- AI Engineer NYC (October) and Europe (earlier 2026) talk pages were not read. PostHog's self-driving talk exists at AIE Europe 2026 per search results ([talk](https://ai.engineer/talks/self-driving-products-product-signals-to-pull-requests)), pre-window, not read.
- Also read in window: [Your agent hates your CLI, Ayush Bhardwaj, 2026-11-12](https://ai.engineer/code/2026/talks/online-ayush-cli). Claims: ~25% of ~20,000 agent calls across 14 CLIs piped output into filters; pipes without `pipefail` can hide failures; stale skill instructions kept agents using a removed flag (95 of 95 searches) until the skill was rewritten. Measure correct answers and turns, not only tokens.

## 8. Source list

| Title | Author | Date | URL |
|---|---|---|---|
| AI Engineer CODE 2026 talks index | AI Engineer | 2026-11-10 to 12 | https://ai.engineer/code/2026/talks |
| A software factory needs pressure in both directions | Dexter Horthy, Factory | 2026-11-12 | https://ai.engineer/code/2026/talks/dexter-horthy |
| Earning Autonomy: From Missions to Workstreams | Luke Alvoeiro, Factory | 2026-11-11 | https://ai.engineer/code/2026/talks/luke-alvoeiro |
| A New Age of Software Engineering | Walden Yan, Cognition | 2026-11-12 | https://ai.engineer/code/2026/talks/walden-yan |
| The harness has to finish the job | Joey Wang, Harvey | 2026-11-11 | https://ai.engineer/code/2026/talks/online-harvey-agent-platform |
| All Code Is Slop (Except Mine) | Lauren Tan, SpaceXSI | 2026-11-11 | https://ai.engineer/code/2026/talks/lauren-tan |
| Software Engineering Is Becoming Factory Engineering | Zach Lloyd, Warp | 2026-11-12 | https://ai.engineer/code/2026/talks/zach-lloyd |
| The 2026 Software Factory Infra Stack (Latent Space; third-party summary) | swyx, Zach Lloyd | 2026-11-03 | https://finance.biggo.com/podcast/058f7c2ef591ae4b |
| Warp CEO on why software factories are next (Latent Space; pre-window) | Richard MacManus, Zach Lloyd | (pre-window, 2026-07) | https://www.latent.space/p/software-factories |
| How to build an agent that builds the culture | Zach Bruggeman, Ramp | 2026-11-11 | https://ai.engineer/code/2026/talks/zach-bruggeman |
| Ship More as a Team of One with Kiro Crew | Doug Clauson, AWS | 2026-11-12 | https://ai.engineer/code/2026/talks/doug-clauson |
| Building a Safe Software Factory | Andrew Finch, Sonar | 2026-11-11 | https://ai.engineer/code/2026/talks/andrew-finch |
| Who reviews the bots? | Chetas Joshi, Robinhood | 2026-11-12 | https://ai.engineer/code/2026/talks/online-robinhood-review |
| Green Pull Requests Can Still Break the Trunk | Preetam Dwivedi, Manjari Akella, Uber | 2026-11-12 | https://ai.engineer/code/2026/talks/online-uber-merging |
| Duolingo's Test-Writing Agent Is a Pull-Request Lifecycle | Kush Agrawal, Duolingo | 2026-11-11 | https://ai.engineer/code/2026/talks/online-duolingo-tests |
| Your Judge Is Hallucinating Too | Brian Kennedy, ZoomInfo | 2026-11-11 | https://ai.engineer/code/2026/talks/brian-kennedy |
| Choose the project you can verify | Jarred Sumner, Anthropic | 2026-11-12 | https://ai.engineer/code/2026/talks/jarred-sumner |
| Rethinking Claude Code Best Practices | Lydia Hallie, Anthropic | 2026-11-11 | https://ai.engineer/code/2026/talks/lydia-hallie |
| Exploring Claude's Frontier | Lance Martin, Anthropic | 2026-11-12 | https://ai.engineer/code/2026/talks/lance-martin |
| Software Factories: Escape from Trash Mountain | Steve Yegge | 2026-11-11 | https://ai.engineer/code/2026/talks/steve-yegge |
| Build the company around the agent | Quinn Slack, Amp | 2026-11-12 | https://ai.engineer/code/2026/talks/quinn-slack |
| Sub-Agents Are a Distributed System | Girish Konda, Microsoft | 2026-11-11 | https://ai.engineer/code/2026/talks/online-subagent-distributed-systems |
| Agents Made Code Free. Maintaining It Didn't Get Cheaper. | Dmitry Buykin, Maersk | 2026-11-12 | https://ai.engineer/code/2026/talks/online-dmitry-maintenance |
| Brownfield factories keep the promises you already made | Justin McCarthy, Diffusion | 2026-11-12 | https://ai.engineer/code/2026/talks/justin-mccarthy |
| I deleted 90% of my harness | Philipp Schmid, Google DeepMind | 2026-11-11 | https://ai.engineer/code/2026/talks/philipp-schmid |
| Ambition in AI | Jason Liu, OpenAI | 2026-11-12 | https://ai.engineer/code/2026/talks/jason-liu |
| Keep the human inside the creative loop | Thariq Shihipar | 2026-11-12 | https://ai.engineer/code/2026/talks/thariq-shihipar |
| 2026 in LLMs | Simon Willison | 2026-11-11 | https://ai.engineer/code/2026/talks/simon-willison |
| Software Factories Are Here, and So Is the War on Slop (recap) | Liz Zhang, FalkorDB | 2026-11-26 (upd. 2026-12-01) | https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/ |
