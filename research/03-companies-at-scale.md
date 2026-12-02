# 03: Companies shipping autonomous coding at scale

Research date: 2026-12-02. Window: 2026-09-02 to 2026-12-02. Older items are labelled "(pre-window, YYYY-MM)".

Method and limits: I read primary pages for Anthropic, Cursor, Ramp, Spotify and Stripe (Stripe via its own post). I could not read Anthropic's engineering index directly (403) and got the listing via a summarising fetch. Many headline percentages (Coinbase, Uber, Airbnb, Shopify, Devin, Copilot) come from secondary write-ups surfaced by search and are marked UNVERIFIED. All company-published numbers are self-reported and unaudited. Little of the primary material falls inside the 3-month window: most of the best engineering posts are 2026-02 to 2026-08. I have kept them because they are the sources the window's commentary still cites, and I label each by date.

## 1. Source notes (substantive sources)

### Anthropic: "Redesigning source control at Anthropic" (2026-10-13, in window)
Authors: Nick G. and the source control team. [URL](https://www.anthropic.com/engineering/redesigning-source-control)
- Merged changes per day grew from about 2,500 (May 2026) to over 30,000 (Sept 2026). Roughly 25M CI checkouts per day. Main history is almost 100 GB.
- Git mirrors, shallow clones and sparse checkouts stopped scaling. The team (seven people) built a server-heavy, always-online source control system ("Scion") plus a code review tool, and migrated in five months. Claimed about 200x less CPU/memory than the mirror setup, and checkouts dropping from minutes to seconds.
- Merge queues with global locks "don't fit agent scale". They rely on post-merge and pre-deploy testing and accept that concurrent changes can conflict.
- Reviewers examine change intent, not every line. Engineers often had to reject agent-proposed patterns that violated system constraints. "Superfan" Claude agents monitor individual components.
- Caveat: self-reported; "changes" is not defined as agent-authored.

### Anthropic: "Building a C compiler with a team of parallel Claudes" (2026-02-05, pre-window)
Author: Nicholas Carlini. [URL](https://www.anthropic.com/research/building-c-compiler)
- 16 parallel Claude instances, nearly 2,000 sessions, about two weeks, just under $20,000 API cost, about 2B input / 140M output tokens, 100k-line Rust compiler that builds Linux 6.9.
- Harness: `while true` loop in a container; each agent in its own Docker container cloning a shared bare git repo; lock files in `current_tasks/`; no orchestrator.
- Broke: an agent ran `pkill -9 bash` and killed its own loop; all 16 agents hit the same kernel bug and overwrote each other; new features regressed old ones until CI was added; tests must be near-perfect because the agent optimises what the verifier measures. GCC used as an oracle to split one big task into parallel ones.

### Anthropic: "Scaling Managed Agents: Decoupling the brain from the hands" (2026-04-08, pre-window)
Authors: Lance Martin, Gabe Cemaj, Michael Cohen. [URL](https://www.anthropic.com/research/managed-agents)
- Splits agent into session (append-only event log), harness (loop), and sandbox (disposable "cattle" containers). A crashed harness resumes from the log.
- Credentials kept out of the sandbox; MCP calls go through a proxy that fetches tokens from a vault.
- p50 time-to-first-token down about 60%, p95 down over 90% from lazy container provisioning.
- Harness workarounds for model weaknesses go stale (a context-reset hack for Sonnet 4.5 became unnecessary on Opus 4.5).

### Anthropic: "An update on recent Claude Code quality reports" (2026-04-23, pre-window)
[URL](https://www.anthropic.com/research/april-23-postmortem)
- Three separate changes (lowered default reasoning effort, a caching bug that dropped prior reasoning every turn, a verbosity-limiting system prompt) degraded Claude Code. Internal evals, code review, unit and e2e tests all missed the caching bug; a broader ablation suite later showed a 3% drop from the prompt change. Remedies: per-model evals for every system-prompt change, soak periods, gradual rollouts, more staff on the public build.
- Relevance: a vendor's own factory regressed silently; harness/prompt changes need evals.

### Anthropic listing, other posts (titles and dates only; I did not read them)
"Harness design for long-running application development" (2026-03-24), "Effective harnesses for long-running agents" (2025-11-26), "How we built Claude Code auto mode" (2026-03-25), "Beyond permission prompts: Claude Code sandboxing" (2025-10-20), "How we contain Claude across products" (2026-05-25), "The components of agent memory" (2026-11-06). Source: [Anthropic engineering index](https://www.anthropic.com/engineering) (read via summarising fetch).

### Cursor: "Run cloud agents on machines you manage" (2026-09-02, in window)
Author: Jack Pertschuk. [URL](https://cursor.com/blog/self-hosted-machines)
- Cloud agents create "more than 60% of the pull requests we merge internally" (self-reported). Earlier secondary reports said 35% ([DevOps.com](https://devops.com/cursor-cloud-agents-get-their-own-computers-and-35-of-internal-prs-to-prove-it), date not verified).
- Only execution moves into your network: agent loop and inference stay in Cursor's cloud. A worker opens an outbound HTTPS connection; "Pools" are named queues; a controller spawns machines from a spawn script; idle workers hibernate (snapshot) and restore within a reconnect window. Eight sandbox providers supported (AWS Lambda, Cloudflare, Coder, Daytona, E2B, Modal, Namespace, Vercel).
- Tool outputs and transcripts still go to Cursor.

### Cursor: "Bots for the last mile: Rollouts, Security Review" (2026-09-23, in window)
Author: Rustam Lalkaka. [URL](https://cursor.com/blog/rollouts-and-security-reviewer)
- Security Reviewer: average review time 4.8 to 3.8 min; comment acceptance 45-50% to 60-70%. Rollouts writes a monitoring plan pre-merge, compares live signals to baseline post-deploy, can pause a rollout or open a revert PR that waits for approval. Neither bot merges on its own as described.
- Thesis: writing code is no longer the slow part; post-PR work is.
- Other Cursor posts in window (titles only, unread): "Introducing the Agent SDK" (2026-10-20), "Improved token efficiency for longer agent runs" (2026-09-23), per the [Cursor blog index](https://cursor.com/blog).

### Ramp: "Inspect" (2026-10-27, in window)
Author: Karim Atiyeh. [URL](https://ramp.com/blog/introducing-inspect)
- Inspect accounts for 74% of merged PRs over the past month; 99% of engineering, design and product use it; builders ship 6x the code per person vs a year ago (self-reported; attributed only "partly" to Inspect). Output includes "visual proof". Clients: Slack, GitHub, Linear, web, mobile. Multiplayer sessions. Adoption spread by people watching shared sessions, not a mandate.

### Ramp: Pragmatic Engineer, "Why Ramp built Inspect" (2026-08-25, pre-window by 8 days)
Authors: Gergely Orosz, Jessica Salmon, Ivan Klaric. [URL](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect) (paywalled; only the open part read)
- Stack: Cloudflare Durable Objects and Agents SDK, Modal sandboxes, OpenCode harness (HTTP API, model-agnostic). Sandbox contains Postgres, Redis, RabbitMQ, Temporal, Chromium, VS Code Server. Under 5 s to a provisioned environment.
- About 60% of merged PRs in January, 75% by May; 1M sessions by July; 200+ internal agents; built by a 5.5-person team. Verification: tests, telemetry, feature flags, screenshots and live previews.
- What failed: v1 was a Chrome extension for designers; low adoption; pivot to remote environments.

### Stripe: "Minions" Part 2 (2026-02-19, pre-window) and InfoQ (2026-03-20)
Author: Alistair Gray. [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2); [InfoQ](https://infoq.com/news/2026/03/stripe-autonomous-coding-agents/)
- Over 1,300 minion-produced PRs merged per week (up from 1,000); all human-reviewed.
- Devboxes: EC2 instances, pre-warmed pool, ready in about 10 s, "cattle, not pets", about six per engineer at a time. Agents run with full permissions and no confirmation prompts because the devbox bounds the blast radius.
- Blueprints: code-defined workflows mixing deterministic nodes (lint, push) with agent nodes (implement, fix CI).
- Hard cap of two CI runs; after the second push the branch goes to a human.
- Toolshed MCP server with nearly 500 tools; minions get a small subset. Over three million tests. Cursor-format rule files, mostly scoped to subdirectories.
- Forked from Block's Goose.

### Spotify: "Coding Is No Longer the Constraint" (2026-06-03, pre-window)
Talk by Niklas Gustavsson. [URL](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- 2.5M+ automated maintenance PRs merged, mostly auto-merged without human review (covers all automation, not only Honk). 76% increase in PR frequency and 76% more PRs to review. 99%+ of engineers use AI tools weekly.
- Fleetshift orchestrates fleet-wide changes; Honk makes the changes, running Claude via the Agent SDK in Kubernetes pods; CI across OSes, lint and static analysis as feedback.
- Fragmented codebases measurably degraded agent performance; consistent code helped. The constraint moved to review capacity.
- Earlier: Honk Part 1, 1,500+ merged PRs ([2025-11, pre-window](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)); Part 2 says Claude Code is the top-performing agent ([2025-11](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)). Search snippets only; not re-read.

### OpenAI: "Harness engineering: leveraging Codex in an agent-first world" (2026-02-11, pre-window)
Author: Ryan Lopopolo. [URL](https://openai.com/index/harness-engineering/)
- Experiment repo with zero hand-written lines: about 1M lines, about 1,500 merged PRs, 3 engineers growing to 7, about 3.5 PRs per engineer per day, about five months, longest single run over six hours. Self-reported; a showcase repo, not OpenAI's whole codebase.
- Practices: short AGENTS.md (about 100 lines) as a table of contents with a versioned `docs/` tree; layered architecture with enforced dependency directions; custom linters whose errors include remediation text; each worktree boots its own app instance, with the agent driving the UI via Chrome DevTools Protocol and reading logs, metrics and traces; agent-to-agent review; relaxed blocking merge gates with short-lived PRs; background "garbage collection" agents that open small refactor PRs, many automerged.
- Broke: a single large instruction file crowded out context and went stale; agents copied existing (including bad) patterns so quality drifted, and Friday "AI slop" cleanup (about 20% of the week) did not scale; human QA became the bottleneck.

### OpenAI DevDay (2026-09-29, in window; via Simon Willison's live blog, not a primary OpenAI post)
[URL](https://simonwillison.net/2026/Sep/29/openai-devday-2026-live-blog/) (statements are as reported by the blogger, unaudited)
- Internal "Defense Factory" security sprint: about a quarter of product engineers, 53 critical findings fixed on day one; 36% of discoveries were duplicates; an adversarial `verify-fix` step kept rollback rate to 1%. Pipeline: Scan, Deduplicate, Validate, Prioritize, Patch, Verify, Review. Patch generation is a setting teams turn up as they trust results.
- Codex described as fully in the cloud; Codex harness and Codex Security CLI open source; threat models in SECURITY.md. Claim that Ultrafast mode helped merge the ChatGPT and Codex desktop apps in 28 days.
- Willison reported a bad Codex cloud experience in his own use (anecdote).
- I did not find a primary OpenAI figure for the share of internal PRs written by Codex.

### Uber: "Running a Software Factory Efficiently at Uber Scale" (2026-08-27, pre-window by about 6 days)
Author: Uday Kiran Medisetty. [URL](https://www.uber.com/us/en/blog/efficient-software-factory/)
- More than 70% of PRs are "attributed to local or cloud agents" (agent-involved, not agent-authored; the post does not give an autonomous share). 3,600+ employee-built agent skills, 30K+ skill executions a day. Feb to Aug 2026: weekly active users 7x, agentic requests 9.4x.
- Cost: total AI spend "relatively stabilized since April"; with the model held constant, cost per 1,000 requests down almost 34% from peak; cost per session down 52% from the June peak.
- Mechanisms: a single MCP gateway fronting 1,000+ MCP servers; tool search and "code mode" (loops run in a subprocess so only summaries reach the model; claimed 55-71% savings on sample queries, over 90% on bulk workflows); auto-compaction at 400K tokens, medium reasoning default, 1-hour prompt cache for interactive sessions and 5 minutes for subagents; subagents on cheaper models; spend nudges at 50/80/100% rather than hard caps; a session dashboard flagging 16 anti-patterns; "uReview" AI review on all PRs. A 24M-node context graph: a grounded query took 38 s and was right, an ungrounded run took 20 min and was wrong.
- Broke: MCP schema bloat (50-70K tokens per session), idle gaps expiring the 5-minute cache, vendor MCP servers exposing whole product surfaces.
- The post does not mention "Minion"; the "15% of PRs through Minion" figure in secondary sources remains unverified. The author notes savings are specific to Uber.

### GitHub: "Universe 2026: Evolving every layer of the stack" (2026-10-28, in window)
Author: Jay Parikh. [URL](https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/)
- Primary post has no agent PR share. Contents: Copilot app (issue to merge), Copilot Fusion (routes tasks across models), Copilot projects (parallel managed sessions across repos), cloud session continuity across app, VS Code, CLI and web, Copilot automations (triggered or scheduled cloud workflows), code review Max. New Git architecture (simplify primitives, decouple storage from compute, minimize coordination), 4M CPU cores and 160 PB storage added this year, multi-region Azure move due early 2027. Fusion Max claimed within two points of Opus 5.5 Max at half the cost (vendor claim).
- Secondary only (not in GitHub's post): "over 40% of PRs started with an agent by September, from 17% in March", 5,000 concurrent agents per repo in internal testing ([dev.to recap](https://dev.to/playfulprogramming/github-universe-2026-my-recap-from-san-francisco-23hd), unverified).
- Agent HQ was introduced at Universe 2025 ([2025-10-28, pre-window](https://github.blog/news-insights/company-news/welcome-home-agents/)).

### AWS re:Invent 2026 / Kiro (2026-11-30 coverage, in window)
Mike Wheatley, SiliconANGLE. [URL](https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/) (secondary; no AWS post read)
- Shared Kiro Crew: shared agent crews where a correction taught to one agent becomes a reusable skill for all; tasks such as PR review, nightly dependency updates, security alert triage; works across IDE, CLI, web, mobile. Project Code Confidence (C2): LLMs plus Lean-style verification to find bugs; tested on 22 open-source projects (nine flaws in one Rust library); early access. AWS page: https://aws.amazon.com/ai/agentic-ai/c2/ (not read).
- Kiro autonomous agent was a preview in 2025-12 ([AWS](https://www.aboutamazon.com/news/aws/amazon-ai-frontier-agents-autonomous-kiro), pre-window, from search listing only). No Amazon scale numbers found.

### Together AI: security event disclosure (2026-11-21, in window; primary read)
[URL](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)
- An AI coding agent working on the public "xorl" repo committed a credential giving access to a private Hugging Face repository holding prompt samples (collected for routine testing). Automated scanning flagged it and the commit was reverted, but an unauthorised party used the credential in the exposure window and downloaded customer prompt samples (mainly 2026-06-24, 07-04, 07-08, 07-14). External forensics and law enforcement involved; scope review ongoing.
- Remediation: scoped or short-lived or keyless credentials, credential checks on all PRs, updated rules for AI coding agents, zero data retention default for new accounts. Lesson: revert is not revocation; a leaked secret must be rotated.
- This promotes the earlier unverified incident to verified (company disclosure). Whether the commit was autonomous or supervised is not stated.

### Airbnb (primary) and Shopify, Coinbase (secondary)
- Airbnb Q1 2026 shareholder letter (SEC 8-K exhibit, covers Q1; earnings webcast 2026-05-07): "Nearly 60% of the code our engineers produce is now coauthored with AI, roughly twice the industry average, by our estimate" ([SEC exhibit](https://www.sec.gov/Archives/edgar/data/0001559720/000119312526211816/d23351dex991.htm)). That is coauthored, not autonomous, and it is pre-window. The Q3 letter I found did not repeat the code figure.
- Shopify: no primary source found. A New Stack summary says its internal agent River takes part in about 1 in 8 merged PRs and that Shopify credits its platform (monorepo, reproducible environments, durable sessions, sandboxes, credential management) more than the agent ([daily.dev summary](https://daily.dev/posts/coinbase-shopify-and-ramp-all-built-their-own-coding-agents-all-three-still-pay-anthropic--cknwf8y3j), listing dated 2026-08-07, original not read, unverified). The "well over 50% AI code" figure also stays secondary ([digitalapplied](https://www.digitalapplied.com/blog/ai-share-of-own-work-tech-companies-disclosed-figures)).
- Coinbase: same summary says its internal agent Forge cut AI spend while processing more tokens via central routing and prompt caching (unverified). CEO "more than 50%" remains secondary ([OfficeChai](https://officechai.com/ai/ai-agents-are-now-writing-more-than-50-of-code-at-coinbase-ceo-brian-armstrong/)); higher figures have no first-party source.
- Cross-company claim in that summary: Coinbase, Shopify and Ramp all built in-house harnesses and still buy Anthropic models (unverified); Stanford/Microsoft work reportedly found agentic workflows can use up to 1,000x more tokens than interactive use (unverified).

### Others checked, nothing usable in window
- Cognition/Devin/Windsurf: secondary reports of Windsurf rebranded Devin Desktop (June 2026) and a Devin "67% merge rate" that comes from a third-party blog, vendor-reported and not located in a Cognition primary ([agentmarketcap](https://agentmarketcap-1.onbex.co/blog/2026/07/13/cognition-devin-67-percent-pr-merge-rate-vendor-production-metric)). Treat as unverified.
- Factory.ai, Sourcegraph Amp, Google Jules, Vercel: searches returned no primary engineering posts. Vercel eve 1.0 agent framework (2026-11-17) reported secondarily only. Replit: changelog (2026-11-13) covers Agent features for ads, commerce and performance scans with user approval steps ([changelog](https://docs.replit.com/updates/2026/11/13/changelog)); no scale metrics. Cursor was reported acquired on 2026-08-14 by one Wikipedia-derived snippet; I could not verify this and it conflicts with nothing I read, so ignore it unless confirmed.

### Merge-rate and other secondary figures
- Merge rates: Copilot coding agent in dotnet/runtime about 68% vs 87% for humans; fully autonomous 55.1%, with human commits 86.2% ([Robert Stowe summary](https://robertstowe.com/agent-pull-requests-merge-at-65-humans-at-85/)); Devin 67% ([agentmarketcap](https://agentmarketcap.ai/blog/2026/04/07/devin-67-percent-pr-merge-rate-autonomous-coding-agent-performance), vendor-origin, unverified); an academic study of 220,612 agent PRs found 64-68% merge vs about 85% for humans ([arXiv 2607.21832](https://arxiv.org/html/2607.21832)).
- Incidents: Cursor agent on Claude Opus 4.6 deleted PocketOS's production Railway volume and backups, April 2026 (secondary, via incident registry, unverified). The Together AI incident is now verified above.
- Remaining gaps: no primary in-window posts found from Cognition, Factory, Sourcegraph Amp, Google Jules, Block, Linear, Vercel, Shopify or Coinbase; OpenAI's internal Codex PR share not found; AWS primary posts not read. Search tool results are a US-only snapshot, so this is a gap, not evidence of absence.

## 2. Best practices
1. Isolated, disposable, pre-warmed environments per task: Stripe devboxes (about 10 s, [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)), Ramp Modal sandboxes (under 5 s, [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)), Anthropic containers as cattle ([Managed Agents](https://www.anthropic.com/research/managed-agents)).
2. Give the agent the same environment as an engineer (services, tests, telemetry, flags). Ramp's explicit principle ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)).
3. Mix deterministic steps with agent steps; bound agent loops (Stripe blueprints, two CI rounds).
4. Let the sandbox, not prompts, bound the blast radius; keep credentials out of the sandbox ([Managed Agents](https://www.anthropic.com/research/managed-agents)).
5. Invest in the verifier: near-perfect tests, fast subsets, oracles ([C compiler](https://www.anthropic.com/research/building-c-compiler)); visual proof and telemetry checks ([Ramp](https://ramp.com/blog/introducing-inspect)).
6. Consistent codebases and enforced standards (lint, golden state) raise agent success ([Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)).
7. Multiple intake surfaces (Slack, Linear, GitHub, web) and shared/multiplayer sessions drive adoption ([Ramp](https://ramp.com/blog/introducing-inspect)).
8. Automate the post-PR stage: security review, rollout monitoring, revert PRs with approval ([Cursor](https://cursor.com/blog/rollouts-and-security-reviewer)).
9. Use fleet-style orchestration for migrations; auto-merge only low-risk, verified changes ([Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)).
10. Keep harness model-agnostic and re-test its assumptions each model generation ([Managed Agents](https://www.anthropic.com/research/managed-agents), [Ramp](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)).
11. Keep session history in a durable log outside the context window, so crashes resume and compaction loses nothing ([Managed Agents](https://www.anthropic.com/research/managed-agents)).

## 3. Things to avoid
- Treating "% of code written by AI" as comparable across companies. Definitions range from coauthored to autonomous (see unverified list above).
- Unbounded fix-CI loops: Stripe caps at two rounds.
- One monolithic task across many agents: all 16 compiler agents collided on the kernel bug ([C compiler](https://www.anthropic.com/research/building-c-compiler)).
- Weak verifiers: agents optimise what you measure; passing tests breeds false confidence (same source).
- Agent regressions late in a project without CI (same source).
- Human-scale infrastructure (git mirrors, global merge locks) under agent volume ([Anthropic source control](https://www.anthropic.com/engineering/redesigning-source-control)).
- Review as the unaddressed bottleneck: Spotify saw 76% more PRs to review.
- Silent harness regressions: three overlapping changes escaped Anthropic's own evals ([postmortem](https://www.anthropic.com/research/april-23-postmortem)).
- Credentials reachable from agent-run code: Together AI's agent committed a credential and customer prompt samples were downloaded; reverting the commit did not stop use ([Together AI](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)).
- One giant instruction file, and agent copying of bad patterns: OpenAI's experiment saw both ([OpenAI](https://openai.com/index/harness-engineering/)).
- Uncontrolled context and cost: MCP schema bloat, expired caches, ungrounded agents ([Uber](https://www.uber.com/us/en/blog/efficient-software-factory/)).
- Building for a narrow audience: Ramp's v1 Chrome extension failed ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)).
- Self-limiting loops: agent killed its own process with `pkill -9 bash` (C compiler).

## 4. Guidelines worth encoding in a kit
1. One task, one fresh sandbox, pre-warmed; destroy afterwards.
2. Sandbox grants full permissions inside; nothing sensitive inside; secrets via proxy.
3. Workflow is a graph of deterministic and agent nodes; agent nodes have iteration caps.
4. Definition of done = machine-checkable (tests, lint, type, screenshot, telemetry), run by deterministic nodes, not self-reported.
5. Humans review intent and risk-tiered; low-risk verified changes can auto-merge; others get a human.
6. Track merge rate, rework rate and review latency, not PR count.
7. Repo-scoped rule files (subdirectory scoped, few global), synced across harnesses.
8. Small default tool set from a central tool server; load more on demand (Stripe: about 500 tools, small subset).
9. Append-only session log; resumable harness.
10. Post-merge guardrails: staged rollout, regression detection, revert PR.
11. Evals for harness and prompt changes before rollout.
12. Repo is the system of record: short AGENTS.md as an index, versioned docs, linters with remediation text, mechanical architecture rules ([OpenAI](https://openai.com/index/harness-engineering/)).
13. Secret scanning on every PR, short-lived credentials, and a rotate-on-leak step; never rely on revert ([Together AI](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)).
14. Cost controls: one tool gateway, on-demand tool loading, cache TTL matched to idle gaps, cheaper subagent models, spend nudges, and cost per merged PR as the metric ([Uber](https://www.uber.com/us/en/blog/efficient-software-factory/)).
15. Background "garbage collection" agents for drift, with small auto-merged refactors ([OpenAI](https://openai.com/index/harness-engineering/)).
16. Security as a pipeline (scan, dedupe, validate, patch, adversarial verify, review) with a rollback metric ([DevDay live blog](https://simonwillison.net/2026/Sep/29/openai-devday-2026-live-blog/), unaudited).

## 5. Suggested agent structure
- Intake: Slack, Linear, GitHub issues, web, mobile, API, recurring schedules, fleet jobs (Ramp, Stripe, Spotify).
- Orchestration: a workflow graph (Stripe blueprints) for single tasks; a fleet orchestrator (Spotify Fleetshift) for repo-wide changes; for open-ended long tasks, a simple loop with task lock files and no orchestrator (C compiler), roles specialised.
- Execution: harness separated from sandbox (Managed Agents); sandbox providers are swappable (Cursor lists eight); queue/pool of workers that hibernate.
- Context: scoped rules, central MCP tool server, repo catalogue exposed to agents (Spotify Backstage via MCP).
- Verification: in-sandbox build, tests, lint, then CI (capped), plus visual or telemetry proof, plus AI reviewer (Cursor Security Reviewer).
- Merge flow: human review by default; auto-merge for low-risk fleet changes; post-merge testing in place of global merge queues at extreme volume (Anthropic); rollout monitor with revert PR.

## 6. Table

| Company | System | Scale metric (self-reported) | Source |
|---|---|---|---|
| Anthropic | Claude Code, internal source control | 2,500 to 30,000+ merged changes/day, May to Sept 2026 | [Anthropic](https://www.anthropic.com/engineering/redesigning-source-control) |
| Anthropic | 16-agent C compiler | about $20k, about 2,000 sessions, 100k lines | [Anthropic](https://www.anthropic.com/research/building-c-compiler) |
| Cursor | Cloud agents (internal) | more than 60% of internal merged PRs | [Cursor](https://cursor.com/blog/self-hosted-machines) |
| Ramp | Inspect | 74% of merged PRs; 1M sessions by July | [Ramp](https://ramp.com/blog/introducing-inspect), [PE](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect) |
| Stripe | Minions | 1,300+ merged PRs/week, human-reviewed | [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) |
| Spotify | Honk + Fleetshift | 2.5M+ automated maintenance PRs, mostly auto-merged | [Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) |
| OpenAI | Codex experiment repo | about 1,500 PRs, 1M lines, 3 to 7 engineers, 0 hand-written lines (2026-02) | [OpenAI](https://openai.com/index/harness-engineering/) |
| OpenAI | Codex security sprint | 53 critical fixes day one, 1% rollback (live blog, unaudited) | [Willison](https://simonwillison.net/2026/Sep/29/openai-devday-2026-live-blog/) |
| Uber | agents, MCP gateway, uReview | more than 70% of PRs agent-attributed (involved, not authored); 3,600+ skills; session cost down 52% (2026-08-27) | [Uber](https://www.uber.com/us/en/blog/efficient-software-factory/) |
| GitHub | Copilot app, Fusion, projects | no agent-share number in primary post; "over 40% of PRs agent-started" is secondary | [GitHub](https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/) |
| Airbnb | AI-coauthored code | nearly 60% of code "coauthored with AI" (Q1 2026 letter, primary) | [SEC](https://www.sec.gov/Archives/edgar/data/0001559720/000119312526211816/d23351dex991.htm) |
| Shopify | River agent | about 1 in 8 merged PRs (UNVERIFIED secondary); "well over 50% AI code" (secondary) | [daily.dev](https://daily.dev/posts/coinbase-shopify-and-ramp-all-built-their-own-coding-agents-all-three-still-pay-anthropic--cknwf8y3j) |
| Coinbase | Forge agent | more than 50% of code (UNVERIFIED secondary) | [OfficeChai](https://officechai.com/ai/ai-agents-are-now-writing-more-than-50-of-code-at-coinbase-ceo-brian-armstrong/) |
| Together AI | agent credential leak | incident, 2026-11-21 (primary) | [Together AI](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) |
| Microsoft (dotnet/runtime) | Copilot coding agent | about 68% merge rate (UNVERIFIED secondary) | [Stowe](https://robertstowe.com/agent-pull-requests-merge-at-65-humans-at-85/) |

## 7. Points of disagreement
- Review: Stripe keeps humans on every PR; Spotify auto-merges millions of maintenance PRs; Anthropic reviews intent and drops merge queues. Risk tier and change type explain much of this, but there is no shared standard.
- Where the agent loop runs: Cursor keeps inference and loop in its cloud and moves only execution; Anthropic separates harness from sandbox; Ramp and Stripe build in-house. Build-vs-buy is open.
- Local vs remote: Ramp says remote sandboxes unlock parallelism; Stripe still uses interactive tools (Cursor, Claude Code) for supervised work alongside minions ([InfoQ](https://infoq.com/news/2026/03/stripe-autonomous-coding-agents/)).
- Orchestrator or not: the C compiler used none; Stripe uses fixed blueprints; Spotify uses a fleet orchestrator.
- Metric meaning: "PRs merged from agent sessions" (Ramp, Cursor) includes human-steered sessions; Ramp's own summary is adoption evidence, not productivity.
- Metric definitions differ widely: Uber "attributed to agents" (70%+), Airbnb "coauthored" (about 60%), Cursor and Ramp "from agent sessions" (60-74%), OpenAI zero hand-written lines in one showcase repo. None are audited and none are comparable.
- Merge gates: OpenAI's experiment relaxed blocking gates because corrections are cheap; Stripe caps CI at two rounds and requires human review; Anthropic drops merge queues. Cost of a wrong merge decides it.
- Build vs buy: secondary reports say Coinbase, Shopify and Ramp build harnesses yet still buy frontier models; GitHub and Cursor sell the platform. Not verified.
- Cursor's internal share is 35% in older secondary reports and over 60% in its own Sept 2026 post; the dated trend is plausible but I did not verify the earlier figure's date.

## 8. Source list
- Redesigning source control at Anthropic. Nick G. and team. 2026-10-13. https://www.anthropic.com/engineering/redesigning-source-control
- Building a C compiler with a team of parallel Claudes. Nicholas Carlini. 2026-02-05. https://www.anthropic.com/research/building-c-compiler
- Scaling Managed Agents. Lance Martin, Gabe Cemaj, Michael Cohen. 2026-04-08. https://www.anthropic.com/research/managed-agents
- An update on recent Claude Code quality reports. Anthropic. 2026-04-23. https://www.anthropic.com/research/april-23-postmortem
- Run cloud agents on machines you manage. Jack Pertschuk. 2026-09-02. https://cursor.com/blog/self-hosted-machines
- Bots for the last mile. Rustam Lalkaka. 2026-09-23. https://cursor.com/blog/rollouts-and-security-reviewer
- Inspect by Ramp. Karim Atiyeh. 2026-10-27. https://ramp.com/blog/introducing-inspect
- Why Ramp built Inspect. Gergely Orosz et al. 2026-08-25. https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect
- Minions Part 2. Alistair Gray. 2026-02-19. https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2
- InfoQ on Stripe Minions. Leela Kumili. 2026-03-20. https://infoq.com/news/2026/03/stripe-autonomous-coding-agents/
- Coding Is No Longer the Constraint. Spotify Engineering (Niklas Gustavsson talk). 2026-06-03. https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint
- 1,500+ PRs Later (Honk Part 1). Spotify. 2025-11 (pre-window). https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1
- Agentic pull requests empirical study. arXiv 2607.21832. https://arxiv.org/html/2607.21832
- Harness engineering: leveraging Codex in an agent-first world. Ryan Lopopolo. 2026-02-11. https://openai.com/index/harness-engineering/
- OpenAI DevDay 2026 live blog. Simon Willison. 2026-09-29. https://simonwillison.net/2026/Sep/29/openai-devday-2026-live-blog/
- Running a Software Factory Efficiently at Uber Scale. Uday Kiran Medisetty. 2026-08-27. https://www.uber.com/us/en/blog/efficient-software-factory/
- GitHub Universe 2026: Evolving every layer of the stack. Jay Parikh. 2026-10-28. https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/
- Security event: prompt leakage for requests in June and July 2026. Together AI. 2026-11-21. https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026
- Airbnb Q1 2026 shareholder letter (8-K exhibit). Airbnb. 2026-05. https://www.sec.gov/Archives/edgar/data/0001559720/000119312526211816/d23351dex991.htm
- At re:Invent, AWS accelerates agentic coding. Mike Wheatley, SiliconANGLE. 2026-11-30. https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/
- Replit changelog. 2026-11-13. https://docs.replit.com/updates/2026/11/13/changelog
- Secondary and unverified: links given inline in section 1.
