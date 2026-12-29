# Changelog

## 0.1.43 (2026-12-28)

- Refresh of 2026-12-28: 12 new sources (S611 to S622) with 12 bullets in 8 practice files, among
  them recovery-aware prompt injection, a metamorphic test on privileged effects and biases in
  decision models used as judges; version notes for Langfuse v4.106.0 and the OpenTelemetry GenAI
  conventions, whose v0.1.0 notes drop the required provider name on one span and relax it on one
  metric, where genai-tracing How step 2 states it for all (left for `/revise`).
  Digest: `digests/2026-12-28.md`.

## 0.1.42 (2026-12-22)

- Refresh of 2026-12-22: 18 new sources (S593 to S610) with 18 bullets in 13 practice files, version
  notes for Inspect 0.3.298, promptfoo 0.128.0, Langfuse v4.101.0, Petri 3.2.0, the OpenTelemetry
  GenAI conventions, DeepSeek V4.1 Flash and the RSP updates page, and two Hugging Face items
  removed from the sweep list. Digest: `digests/2026-12-22.md`.

## 0.1.41 (2026-12-07)

- Site maintenance of 2026-12-05 to 2026-12-07: new `cross-spawn` and `minimatch` advisories failed
  `npm audit` on every open PR, fixed in the lockfile (#66); the account-id rule of the forbidden
  strings list matched twelve decimals of a search-index float on Windows and stopped two deploys,
  now skips digits after a dot, with tests (#68); Playwright 1.65.2 needs the Dockerfile on
  `v1.65.2-noble` with its digest, the visual baselines unchanged (#63). `MAINTAINING.md` records
  the float decimals, the image tag check and the conflict of an exact-pinned Playwright PR.

## 0.1.40 (2026-12-05)

- First `/revise` in revise mode: 11 How sentences in 11 practice files rewritten from quotes
  fetched this run and audited claim by claim. genai-tracing How step 4 follows the OpenTelemetry
  GenAI conventions v0.1.0 (the "not yet released" clauses gone, retrieval and the other operations
  moved off `gen_ai.client.operation.duration`); tau2-bench 2.0 semantic communication checks in
  orchestrators-and-simulators and agent-evals, with the S319 telecom case; the 2.0 comparability
  break in benchmark-hygiene and capability-benchmarks; Inspect's current tools (web browsing
  removed) in tool-use-evals; Inspect 0.3.295 and DeepEval 4.3.7 in the harnesses table; the API
  version `2026-10-21` sampling-parameter rule in regression-on-upgrade; the Llama 3 rejection
  sampling hedge in fine-tuning-evals; and the S320 and S308 qualifications carried since September
  in judge-calibration and non-determinism-and-pass-rates. Audit notes on 12 register rows.
  `digests/revise-2026-12-05.md`

## 0.1.39 (2026-12-05)

- Refresh since 2026-11-21: 20 new sources (S573 to S592): eleven arXiv papers (hidden AI-directed
  text on GitHub, adaptive visual prompt injection, predicting which judge loophole RL exploits,
  A11yDetectBench, GUITAR-Bench, the power of a small pairwise judge set, PhoneBench's tested
  checkers, TraceFaith, AETHON's external AUROC, re-grading prompt-injection benchmarks by replay,
  TMin), three UK AISI posts (attack policy and monitor miss rates, the Zero Energy cyber range,
  harder-to-monitor systems), OpenAI's GPT-6.2 in ChatGPT and dots system cards, Anthropic's Rust
  migration of the Messages API, NVIDIA's computer-use post-training walkthrough, Apollo's Trait
  Selection Decomposition, and OWASP's GenAI Data Security Best Practices v2 Part 3 (register
  only); 20 bullets in 15 practice files, all audited claim by claim with their notes, 18 reworded
  from quoted sentences and none dropped; Inspect AI 0.3.295, promptfoo 0.127.0, DeepEval 4.3.7,
  Langfuse v4.94.0 and 31 unreleased OpenTelemetry GenAI semconv PRs recorded; arXiv queries paged
  past `max_results=10` to cover the window, huggingface.co/zai-org removed, sweep notes fixed on
  9 items; `digests/2026-12-05.md`.

## 0.1.38 (2026-11-21)

- Refresh since 2026-11-13: 17 new sources (S556 to S572): ten arXiv papers (Benchmark Factory,
  SWE-CoWork, risk-certified prompts for judge guardrails, verifiers hacked by padding under an
  exact oracle, OfficePrism, injections in image-rendered documents, AutoPI, a scale-reversal
  probe for judges, scoring topology in zero-shot judging, SWE-Recreation), Anthropic's guidance
  on building safety evaluations, Amazon's BenchProofer, OpenAI's CSAM image classifier model card
  and GPT-6.2 System Card, the Gemini 4 Neon launch post, NVIDIA's tool-calling parser conformance
  corpus, and OWASP's GenAI Data Security Best Practices v2 Part 2 (register only); 20 bullets in
  15 practice files, all audited claim by claim, 17 reworded from quoted sentences and none
  dropped; Inspect AI 0.3.291, promptfoo 0.126.0, Langfuse v4.83.0 and the first OpenTelemetry
  GenAI semantic conventions release (v0.1.0) recorded; sweep notes fixed on 10 items and register
  ids added on 7, none added or removed; `digests/2026-11-21.md`.

## 0.1.37 (2026-11-16)

- Four requirements in depth on `learning-path/ai-qa-requirements.md`: retrieval metrics (R11),
  grader calibration (R12), desktop application automation and clinical imaging systems (R4),
  each with what the phrase covers, sourced fundamentals, a worked example and what to show; no
  postings read and no counts changed; interview questions 39 to 42; 33 new sources (S523 to
  S555) and notes on S033 and S052 updated; five items added to "Gaps to fill next".

## 0.1.36 (2026-11-13)

- Refresh since 2026-11-06: 14 new sources (S509 to S522): nine arXiv papers (a nine-dimension
  prompt injection taxonomy, a judge's pro-reasoning bias, monitors that models can learn to evade,
  patch-correctness evidence, an outside-the-model monitor, AgentScript-Eval, agentic injection
  attackers, CapLite, DeepResearch RewardBench), Google DeepMind's Multimodal Knowledge Agent
  benchmark, Gemini 4 Carbon availability and Gemini 4 Hydrogen launch posts and AlphaProof Code,
  and OWASP's Securing Agentic Applications V2 (register only); 17 bullets in 12 practice files,
  all audited claim by claim, 13 reworded from quoted sentences and none dropped; Inspect AI
  0.3.289 (0.3.288 removes the web browser tools), DeepEval 4.3.4, Langfuse v4.80.0 (v4.77.0
  removes automatic tokenization) and two OpenTelemetry GenAI breaking merges missed on
  2026-11-06 recorded; sweep notes fixed on 17 items, none added or removed;
  `digests/2026-11-13.md`.

## 0.1.35 (2026-11-07)

- First `/pulse` run, 2026-10-08 to 2026-11-07: 47 posts kept (dev.to 12, Ministry of Testing 5,
  Hacker News 30), 21 topics; benchmark validity and agent testing lead; 3 gaps and 6 partial
  topics proposed; `learning-path/hot-topics.md`.

## 0.1.34 (2026-11-07)

- First `/revise --audit` run, 8 sampled bullets citing unaudited sources: 6 of 7 audited
  reworded from quoted sentences (S143, S147, S228, S229, S243, S072), S150 supported, S268
  skipped as PDF-only; audit notes on 8 rows; `digests/revise-2026-11-07.md`.

## 0.1.33 (2026-11-07)

- `/pulse` sweep fixes from its first run: Ministry of Testing queries one at a time (429 in
  parallel); Hacker News `hitsPerPage=20` with a window filter (a 50-hit response was cut off),
  and the cap shared across queries so the last ones are not crowded out.

## 0.1.32 (2026-11-07)

- `/revise`: the only skill that edits What and How. Revise mode rewrites sentences named by open
  contradictions in the digests or citing a source whose version moved, recording the old
  sentence, the new one and a quote fetched by a `web-reader`; `--audit` audits a sample of
  bullets claim by claim, unaudited sources first, records dated audit notes on the register rows,
  tracks the error rate run over run and proposes folding recurring bullets into How. Reports go
  to `digests/revise-YYYY-MM-DD.md`; `check-diff-paths` has a `revise` profile.

## 0.1.31 (2026-11-07)

- `/pulse`: counts the AI testing topics in recent dev.to, Ministry of Testing and Hacker News
  posts on `learning-path/hot-topics.md`, maps each to handbook coverage (covered, partial, gap)
  and lists gaps as proposals for the reviewer; reads through `web-reader`, stores no usernames,
  quotes or links, writes no practice content; `pulse` profile in `check-diff-paths`.

## 0.1.30 (2026-11-06)

- `/refresh` step 2c and kb-refresh step 6: every drafted bullet is audited claim by claim against
  its page by a reader asked to find faults (supported, overstated, unsupported, contradicted,
  added inference, omitted caveats) and is reworded from the quoted sentences or dropped; the
  digest reports the counts. Prompted by the 2026-11-06 audit, where 19 of 46 recent bullets needed
  a fix although their figures were right.

## 0.1.29 (2026-11-06)

- Claim audit of the 46 sourced bullets added by the refreshes of October and November (S450 to
  S498): each bullet split into claims and checked against its page by a reader asked to find
  faults. 19 bullets corrected across nine practices: 15 with overstated, unsupported, contradicted or
  added-inference claims (scope dropped, a hedge removed, a quote attached to the wrong claim, a
  page edited after capture) and 4 omissions that changed the reading; dated audit notes on six
  register rows (S451, S454, S458, S460, S484, S491).

## 0.1.28 (2026-11-06)

- Generating tests from manual cases: playbook 18 (triage the source cases, index the step library,
  context per case, cheap gates before the environment, a meaning check against the source case,
  proving each test can fail, blocked versus failed, per-gate rates on a fixed set); a How step and
  three pitfalls on `ai-generated-tests` (default-value assertions, stale source cases, invented
  steps); a no-op row on `mutation-checking`; interview questions 35 to 38 with the hypothesis
  form of answer; sources S499 to S508 (Cucumber docs, PIT, BDD and acceptance-test generation
  studies, a Gherkin judge study, pseudo-tested methods, test deletion).

## 0.1.27 (2026-11-06)

- Refresh since 2026-11-01: eighteen new sources (S481 to S498): OpenAI's GPT-6 Cyber and ChatGPT
  Images 2.6 cards, METR's review of Anthropic's R&D risk section, Anthropic's provable inference,
  NVIDIA's traces-to-tests loop, the Kimi K3.1 Pro card, OWASP's data security playbook part 1, and
  eleven arXiv papers on prompt injection, judge calibration, agent benchmarks and reward hacking;
  17 bullets across nine practices; DeepEval 4.3.3, Langfuse v4.76.0 and 24 OTel GenAI PRs
  recorded; blogs.microsoft.com removed under the removal rule, notes fixed on three sweep items;
  `digests/2026-11-06.md`.

## 0.1.26 (2026-11-01)

- Refresh since 2026-10-28: six new sources (S475 to S480): OpenAI's GPT-6 Luna update addendum
  (factuality and dual-use refusal regressions) and the GPT-Rosalind-6 addendum (refusal-adjusted
  biology thresholds), Mistral's Large 4 open-weights post, and three arXiv papers (judge prompt
  rephrasing, an enterprise-agent violation benchmark, self-evolving agents losing prompt-injection
  robustness); eight bullets across eight practices, including the tau2-bench 2.0.0 CHANGELOG's
  reward rule for LLM-judged communication checks and OTel PR #617 on time to first chunk; Inspect
  AI 0.3.287 and Langfuse v4.72.0 recorded; the tau2-bench contradiction settled for the reviewer;
  ai.meta.com/blog and the data contamination query removed under the removal rule, and sweep-list
  notes fixed on seven items; `digests/2026-11-01.md`.

## 0.1.25 (2026-10-29)

- Site accessibility, found by axe 4.14's `label-content-name-mismatch` rule (WCAG 2.5.3, Label in
  Name) on the Dependabot PR that bumps it: the `[S0nn]` placeholder link's accessible name now
  opens with its visible text, and the search button's shortcut keys are drawn by CSS and hidden
  from assistive technology, as VitePress 2.0 renders them (axe compares the text visually on
  screen, so the `K` text node made the visible text "Search K" against the name "Search"), through
  a theme copy of VitePress 1.6's button (`.vitepress/theme/VPNavBarSearchButton.vue`) held to the
  installed original by a unit test.

## 0.1.24 (2026-10-29)

- Refresh process, from the 2026-10-28 run: a figure is read a second time from its page or
  abstract before it goes into a bullet, asked for by quantity and never by expected value, and a
  figure the page gives twice or that cannot be paired with its comparison stays out (`/refresh`
  step 2b, kb-refresh step 6); arXiv queries take the top 10 when `--since` is more than seven days
  back, since the top 5 covered only the last three to seven days of a twelve-day window; the
  one-at-a-time rule for arXiv opens every prompt that fetches there and is repeated per part.

## 0.1.23 (2026-10-29)

- Site gates, from the 2026-10-28 repository audit: the content lint rejects a symlink in a content
  folder (it published an excluded file, such as a test fixture or a draft digest, as a page under
  the link's name, with a canonical URL for a route that does not exist) and a root `404.md`
  (VitePress builds it as the not-found page, outside the sidebar, with content the HTML gate never
  parses); post-build fails on a built `404.md` chunk and on any `<script>` that is not one of the
  four a VitePress build emits. Regression tests in `tests/site/unit/`; the record is
  `repo-audit-2026-10-28.md` in the maintainer's plan records.

## 0.1.22 (2026-10-28)

- Refresh since 2026-10-16: twenty new sources (S455 to S474): METR's review of Anthropic's
  August 2026 Risk Report and its red team of OpenAI's agent monitor, Amazon's third-party review
  of its safety eval set, UK AISI and Anthropic on the Mythos 5 cyber-evaluation incident, AISI on
  pretraining data filtering and ReproBAIT, the GPT-6.1 Terra addendum, Cohere on a rare outbound
  call from Qwen3.8-Flash-Next, the Gemini 4 Carbon launch post, seven arXiv papers (BARBICAN,
  Log-To-Leak, ShutdownMod, budgeted strong-verifier audits, Req2Test-Bench, FeatureArc, decision
  models as judges) and two OWASP documents; eighteen bullets across fifteen practices, plus
  bullets for tau2-bench 2.0.0 (scores not comparable with 1.x) and OTel PR #578 (embeddings
  metrics); Inspect AI 0.3.286, promptfoo 0.125.1, DeepEval 4.3.2 and Langfuse v4.71.0 recorded;
  two new contradictions for the reviewer; sweep-list notes fixed or extended on thirteen items;
  `digests/2026-10-28.md`.

## 0.1.21 (2026-10-16)

- Refresh since 2026-10-13: ten new sources (S445 to S454): a study of what an LLM judge must be
  shown, Google's Gemini 4 Argon safety post, SWE-MISBEHAVIOR, NVIDIA NeMo Gym with Siemens,
  Cohere on teams of coding agents, the INFUSE indirect injection benchmark, calibration and
  deferral for injection detectors, Apollo on update-aware reasoning in GLM-5.3, the GPT-Live-1.1
  system card and evaluation awareness in Indic languages; one bullet each in ten practices;
  Inspect AI 0.3.281 (Docker sandboxes block writable host mounts by default from 0.3.280),
  DeepEval 4.3.0 and Langfuse v4.63.0 recorded; register ids and two notes in the sweep list;
  `digests/2026-10-16.md`.

## 0.1.20 (2026-10-14)

- Design decisions the evals have to back: a new practice,
  `practices/4-agents-and-systems/side-effects-and-state.md`, on proving an agent's action takes
  effect once under retries, replays and resumes (idempotency keys, fault-injection tests, effects
  counted in the end state), on testing approval pauses, and on keeping authoritative state in
  the system of record. Playbook 01 gains a "does this box need a model" step with a scored
  baseline and a booking-tool row; playbook 06 a non-inferiority step for cost cuts; playbook 10
  covers prompt version changes and records the margin; playbook 13 treats a replay as a retry.
  Interview questions 29 to 34, two glossary terms, a knowledge-matrix row, ten sources (S435 to
  S444) and an S357 note on untrusted tool annotations.

## 0.1.19 (2026-10-13)

- Refresh since 2026-10-12: five new sources (S430 to S434): the GLM-5.3 model card, Anthropic's
  self-replication evaluation and distillation defences, UK AISI's priorities for frontier best
  practice and the Gemini 4 Argon launch; OTel PR #374 recorded, which removed
  `gen_ai.client.token.usage` in September, and genai-tracing How step 4 updated to the new token
  metrics; GLM-5.3 added to the Moonshot and Zhipu lab page; Inspect AI 0.3.279 and Langfuse
  v4.58.0 recorded; six bullets; the arXiv contamination query rewritten, a Gemini launch feed
  added and arXiv results from the days before `--since` kept when never seen;
  `digests/2026-10-13.md`.

## 0.1.18 (2026-10-12)

- Follow-ups from the 2026-10-12 refresh: four sources (S426 to S429), NVIDIA OpenShell runtime
  controls, two LLM-as-a-judge reliability studies and the RH-Detect reward-hacking benchmark, with
  bullets in guardrails, judge-calibration, rubrics-and-pairwise and agent-evals. GenAI tracing How
  step 4 now names `gen_ai.client.inference.duration` and the renamed streaming metrics; the
  refresh's OTel bullet and S136 note are corrected (the old duration metric was narrowed, not
  replaced).

## 0.1.17 (2026-10-12)

- `/refresh` keeps its sweep list current: the sweep agents report off-target queries, failed or
  undated pages and stale compare notes, and the run fixes them, adds up to two pages or queries
  for a trend seen in two or more accepted sources, and removes dead items, each tested with one
  fetch first and listed in a new "Sweep list changes" section of the digest. arXiv queries run one
  at a time, since a parallel burst is throttled.

## 0.1.16 (2026-10-12)

- Refresh since 2026-10-03: fourteen new sources (S412 to S425) including Anthropic's review of
  unintended agent actions during benchmark runs, UK AISI's Transect transcript tool, OpenAI's
  October GPT-6 Sol and Luna update, TestJack's audit of coding benchmark graders and APEX-Harm;
  Inspect AI 0.3.278, promptfoo 0.124.1 and Langfuse v4.56.0 recorded; eighteen bullets; the arXiv
  judge query fixed and a reward-hacking query added to the sweep list; `digests/2026-10-12.md`.

## 0.1.15 (2026-10-05)

- RAG testing: a practice page (`practices/2-application-evals/rag-evals.md`), playbook 17 (Test a
  RAG application) with a worked example that redoes a five-case demo report (the unanswerable case
  becomes an expected abstention), and a staged RAG build project in the learning path whose
  exercises run from a planted corpus to a report. Interview questions 26 to 28, seven glossary
  terms, the DeepEval recall, relevancy and hallucination rows in the metrics table, a roadmap row
  for a starter repository, and sources S393 to S411.

## 0.1.14 (2026-10-04)

- The refresh and roles skills, which read pages anyone can publish, can no longer be steered by a
  fetched page into files, commands or a commit: fetching moves to a `web-reader` agent with web
  access only, `kb-refresh` pre-approves only its own scripts and the sweep-list domains, and
  `/refresh` and `/roles` stage named paths after `scripts/check-diff-paths.mjs` and check the
  commit message and PR body for forbidden strings (also a `commit-msg` hook).
  `wico-playwright-agent-skills` 2.4.1: writes are contained to the project and project fields
  are validated; the regenerated skill treats traces and saved auth state as secrets.

## 0.1.13 (2026-10-04)

- Security hardening from a review of the site work and an adversarial re-test of the fixes: the
  book accepts plain Markdown (no images, attributes, containers, includes or raw fence labels) and
  typed frontmatter from an allowlist only, opened by a plain `---`, page content is never
  evaluated by Vue, labels are escaped, and a parser-based post-build check fails on handlers,
  `javascript:` URLs, third-party loads and injected markup, with tests for every known payload.
  The privacy check scans visible text as well as raw lines and no longer lets an allowed token,
  the noreply address, markup, lookalike characters or a file extension hide a hit. The Pages
  deploy is split so the job holding deploy permissions runs no repository or dependency code,
  checked on the parsed workflow, re-checked on the exact artifact, with every action pinned to a
  commit SHA. Content folders hold Markdown only. New dev dependencies: `parse5`, `yaml`. `MAINTAINING.md`,
  "## Site".

## 0.1.12 (2026-10-04)

- The handbook as a book at <https://willcoliveira.github.io/ai-testing-handbook/>: VitePress over
  the Markdown in place, learning path first, then parts I to VIII with generated intro pages,
  playbooks, patterns, appendices and about; previous/next and arrow keys; `[S0nn]` citations link
  to the register; black-and-white theme with dark mode, print styles and phone and tablet layouts.
- Gates on every PR, on Linux and Windows: strict links, post-build checks (citations, sidebar
  coverage, third-party hosts, size budgets, forbidden strings in the built HTML), unit tests,
  `npm audit`. A Playwright suite on the `playwright-ts-template` conventions with the
  `playwright-e2e` skill (reading flow, citations, search, layout, dark mode, axe), the full
  four-browser sweep on `main` and weekly, and screenshot tests of a specimen page with baselines
  from the Playwright Docker image.
- Deploy to GitHub Pages on every push to `main` after the gates, then a smoke test on the live
  site. Dependabot monthly: minor and patch grouped, majors alone. Vite overridden to 6.4.3 for
  the dev-server advisories in VitePress 1.6.4. See `MAINTAINING.md`, "## Site".

## 0.1.11 (2026-10-03)

- Refresh since 2026-09-30: six new sources (S387 to S392) including METR's Senate testimony on
  agents defeating a test scorer, UK AISI's hardened environment for dangerous-capability evals
  and Cohere's RCP-nDCG judge; Inspect AI 0.3.276, Langfuse v4.50.0, Petri 3.1.1 and DeepEval
  4.2.8 recorded; ten bullets; `digests/2026-10-03.md`.

## 0.1.10 (2026-10-02)

- Pattern `decision-model-triage-before-an-llm-judge`: a hosted and an open, self-hosted
  decision model measured against an adversarial LLM judge on payment features (calibration,
  live shadow sessions, constructed discrimination tests, a partial fine-tune), and why both stay
  advisory. Pattern sections filled in `llm-as-judge`, `judge-calibration`,
  `rubrics-and-pairwise`, `exploratory-testing-of-agents`, `ci-gates-for-llm-apps` and
  `non-determinism-and-pass-rates`; a precursor note on the judge calibration study in the roadmap.
- Playbook 16 Add a decision model to a testing workflow: typed questions, scrubbing and logging
  what leaves the machine, shadow mode, calibration against existing verdicts, constructed
  discrimination tests, an adoption bar set before the run, and replacement versus gate versus
  advisory, failing open.
- Glossary: adversarial judge, AUROC, claim card, constructed test, decision model, fail open,
  shadow mode, typed question.
- Fixed the dead criteria-authoring links in `llm-as-judge` and `rubrics-and-pairwise`.
- The payments stand-in in `PRIVACY.md` and the governance pages now reads "a platform with
  payment features".

## 0.1.9 (2026-10-01)

- MCP testing: practice `mcp-testing` (contract, tool quality, security, tracing; the 2026-07-28
  stateless spec), playbook 15 Test an MCP server, requirement R19, interview questions 23 to 25,
  MCP rows in the tools and metrics pages; 32 new sources (S355 to S386) including the MCP
  specification, OWASP's MCP cheat sheets, Invariant Labs' disclosures and six arXiv papers.

## 0.1.8 (2026-09-30)

- `learning-path/ai-qa-requirements.md`: the requirements that AI QA roles ask for, consolidated
  from 24 current postings into 18 requirements with fundamentals, a worked example and what to
  build for each, plus a section on evaluation roles at AI labs; five new interview questions
  (18 to 22); 7 new sources (S348 to S354); `/roles` to update the page from new postings.

## 0.1.7 (2026-09-30)

- Interview preparation and two new playbooks: 13 Debug a multi-agent orchestration (tracing a
  subagent's status and context, budgets, handoff contracts, checkpoints and replay) and 14 Test a
  backend-only chatbot (deterministic, judged, red team and performance layers); a DeepEval and
  Ragas metric map in `tools/rag-and-agent-metrics.md`; `learning-path/interview-questions.md` with
  17 sourced answers; 26 new sources (S322 to S347) and 11 sourced bullets across six practices.

## 0.1.6 (2026-09-30)

- Fourth refresh, all areas (35 items, first run of `/refresh`): 9 new sources (S313 to S321: the GPT-6.1 Sol
  system card addendum, listing only, and eight arXiv papers), 10 sourced bullets across eight practices,
  Inspect AI 0.3.273 (multi-model grading fix), DeepEval 4.2.7, Langfuse 4.48.0 and the OTel GenAI
  skill attributes recorded, last_checked bumped on 57 rows. Digest: `digests/2026-09-30.md`.

## 0.1.5 (2026-09-29)

- Third refresh, all areas (full sweep list, 36 items): 6 new sources (S307 to S312, arXiv), 8 sourced
  bullets across seven practices, Inspect AI 0.3.272 and Langfuse 4.47.0 recorded, last_checked bumped
  on 56 rows. Labs, vendor and standards pages had nothing new since 2026-09-28.
  Digest: `digests/2026-09-29.md`.

## 0.1.4 (2026-09-28)

- Second refresh, areas 1 to 4, 6 and 7 plus the vendor pages: 10 new sources (S297 to S306), 17 sourced
  bullets across nine practices, tool release notes for promptfoo, DeepEval and Langfuse, and the three
  headline sources from the first run (OWASP 2026, METR on Opus 5.5, DeepMind double-blind) read in
  full and upgraded from listings to content. Digest: `digests/2026-09-28-areas-1-4-6-7.md`.

## 0.1.3 (2026-09-28)

- First refresh, area 5: 16 new sources (S281 to S296), 18 sourced bullets across nine practices,
  the OWASP LLM Top 10 2026 edition recorded, newer OpenAI system cards noted for reading, six lab
  files updated with listing-level items, the sweep list extended to the vendors added in 0.1.1.
  Digest: `digests/2026-09-28.md`.

## 0.1.2 (2026-09-27)

- Removed the eleven patterns drawn from one healthcare voice-and-SMS programme; that case stays
  private. The practices, playbooks and learning path keep only generic examples. One pattern
  remains. Added the exploratory-session playbook.

## 0.1.1 (2026-09-27)

- Vendor coverage: lab files for DeepSeek, Alibaba Qwen, Moonshot and Zhipu (with ByteDance and
  MiniMax), Microsoft, Amazon, xAI, NVIDIA, Cohere and the open ecosystem; Google extended with the
  Gemini and Gemma material; a cross-vendor matrix in `labs/README.md`; 68 new sources; 170 sourced
  bullets added across the practices; a vendor-balance rule and a report-only checker.
- How-to playbooks: eleven procedures with templates and exit criteria.

## 0.1.0 (2026-09-26)

- Initial reference: eight-area taxonomy, a register of 201 dated sources, 39 practice files,
  5 lab files, tools and benchmarks matrices with 8 tool notes and 12 benchmark cards, a datasets
  guide, a training-lifecycle guide, a 90-term glossary, 12 anonymised patterns (pending review),
  a six-phase learning path with a knowledge matrix, and the manual `kb-refresh` skill.
