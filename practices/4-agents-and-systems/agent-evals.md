---
id: agent-evals
title: Agent evals
area: 4-agents-and-systems
status: draft
last_reviewed: 2026-12-29
sources: [S066, S072, S077, S078, S079, S083, S087, S088, S089, S215, S225, S228, S229, S230, S239, S251, S254, S256, S265, S266, S270, S272, S282, S298, S300, S306, S310, S315, S317, S322, S387, S390, S414, S420, S423, S428, S448, S465, S472, S476, S483, S494, S558, S572, S596, S620]
related: [harnesses, tool-use-evals, orchestrators-and-simulators, non-determinism-and-pass-rates, criteria-authoring, regulated-domain-checks, side-effects-and-state]
---

# Agent evals

## What
An agent eval is a set of tasks, each with inputs and a success criterion, run against a system that acts over many turns with tools, and graded by logic that looks either at what the agent left behind or at what it did on the way. Anthropic's engineering post fixes the vocabulary: "A task (a.k.a problem or test case) is a single test with defined inputs and success criteria", "Each attempt at a task is a trial", "A grader is logic that scores some aspect of the agent's performance", and "The outcome is the final state in the environment at the end of the trial" [S079]. The transcript is "the complete record of a trial, including outputs, tool calls, reasoning, intermediate results, and any other interactions" [S079]. Outcome grading and transcript grading answer different questions, and an agent eval needs a decision about which one gates.

## Why
A single-turn eval scores one output. An agent's failures live in the sequence: a wrong tool call, a skipped confirmation, a correct answer reached after an action that should never have happened. Grading the final state catches the first kind cheaply and without depending on wording. tau2-bench's default reward is exactly this: a hash of the database end state multiplied by a check that required strings were said, so "any sequence of tool calls that produces an equivalent DB end state passes the DB check" [S078]. Transcript grading catches the second kind, but when a model does the grading it inherits judge noise. The trade-off: state grading is blind to how the agent got there; transcript grading is expensive to keep honest. Most teams need both, with state as the gate and transcript checks as the alarm.

## How
1. Write the task as inputs plus a criterion you can check without reading the whole transcript. Prefer a state assertion: a record written, a flag set, a state-machine position reached.
2. Pick a grader per criterion. tau2-bench's reward types are a usable menu: `DB` (end-state hash equals the target), `COMMUNICATE` (every required item was communicated, judged by an LLM by default since 2.0.0, by substring match on request), `ENV_ASSERTION` (assertions on the environment after the run), `ACTION` (a specific tool call happened) and `NL_ASSERTION` (an LLM judge, marked experimental) [S078]. Use `ACTION` "only when you are confident `actions` enumerates the only acceptable trajectory" [S078].
3. Run more than one trial per task. "Because model outputs vary between runs, we run multiple trials to produce more consistent results" [S079]. Report pass@k when one success is enough (search, drafting). Report pass^k when every run must succeed (customer-facing actions): "pass^k measures the probability that all k trials succeed" [S079].
4. Keep a transcript grader for what state cannot see: a disallowed action later undone, a policy line said aloud that should not be, a tool called with a secret in an argument. LangSmith's concepts page frames agent checks as "correct tool selection and proper argument formatting or trajectory that the agent took" [S083].
5. Store every transcript. OpenAI's guide: "A trace captures the end-to-end record of model calls, tool calls, guardrails, and handoffs for one run", and "Graders let you score those traces with structured criteria so you can find regressions and failure modes at scale" [S077].
6. Set limits. Inspect provides "Limits to set token, message, and time limits for agent execution" [S066]. An agent eval without limits has a budget set by its worst trial.
7. Read transcripts by hand on a cadence. The Anthropic post recommends routine transcript reading alongside automated graders [S079]. Graders drift from what you meant.

| Question | Grade on |
|---|---|
| Did the job get done? | End state: database hash, record, state-machine position |
| Was the required thing said? | Substring or pattern match on the agent's messages |
| Did it take a forbidden path? | Transcript assertion on tool calls and arguments |
| Was it helpful, on policy, polite? | Rubric-based LLM grader, calibrated, never the only gate |

## Who does it (sourced)
- **Anthropic, 2026-01:** the engineering post defines task, trial, grader, transcript and outcome, separates state-based from transcript grading, defines pass@k and pass^k, and notes teams use "a second LLM to simulate the user" for conversational agents [S079].
- **Sierra Research, tau2-bench v1.0.1, 2026-07:** the default reward is the product of a DB end-state check and a communicate check; the changelog records a grader fix where "extra read calls no longer zero the reward", and warns that scores before and after the fix are not comparable [S078].
- **UK AI Security Institute, Inspect, 2026-09:** ships a react agent, multi-agent primitives, an agent bridge for OpenAI Agents SDK, LangChain and Pydantic AI, sandboxes, and token, message and time limits [S066].
- **OpenAI, living guide:** trace grading with structured criteria plus dataset evals for "comparing prompts and changes over time" [S077].
- **Microsoft Foundry, 2026-07:** built-in agent evaluators include "tool call accuracy, task completion", with continuous evaluation "of production traffic at a sampled rate" [S088].
- **Google Cloud, Vertex, 2026-09:** adaptive rubrics generate "a unique set of pass or fail rubrics for each individual prompt in your dataset", with a separate agent evaluation path in the SDK [S087].
- **UC Berkeley, BFCL V4, 2026-04:** the function-calling leaderboard added multi-turn in v3 and "holistic agentic evaluation" in v4 [S089].
- **DeepSeek, 2025-12:** SWE-bench Verified 73.1 and Terminal Bench 2.0 46.4 "using the Claude Code framework"; BrowseComp needed context management because "approximately 20%+ of the test cases exceed" the 128K limit [S215].
- **Moonshot AI, 2026-02:** K2.5 reports BrowseComp under three harness conditions (60.6, 74.9, 78.4) and OSWorld-Verified 63.3; the Agent Swarm result replaces token counts with a "critical steps" metric [S225].
- **Zhipu, 2025-08 and 2026-02:** CC-Bench, 52 tasks in isolated containers scored as a win rate against Claude Sonnet 4, and an internal CC-Bench-V2 for GLM-5; RL used "over 10k verifiable environments" across nine languages [S229][S230].
- **Context, UK AISI and US CAISI, 2026-07:** a 41-task public exploit benchmark and a private 32-step cyber range, scored as success rate, arbitrary code execution count and steps reached, with a single-benchmark confidence caveat [S228].
- **Microsoft, 2026-08:** agent-only red-teaming categories (prohibited actions, sensitive data leakage, task adherence) check "tool outputs for unsafe or risky behavior", run cloud-only in "a minimally sandboxed environment", and are limited to "Single-turn, English-only; synthetic data" [S251].
- **Amazon, 2026-01:** cyber evaluation of Nova 2 Lite used Hack The Box environments with "a custom agent deployed on a Kali Linux EC2 instance" in "fully autonomous mode", scenario-based testing and human-in-the-loop phases [S256].
- **Amazon, 2026-09:** framework evaluations run "both with and without 'agentic scaffoldings,' environments that grant the model access to external tools such as code interpreters, web browsers, and file systems" [S254].
- **Google, 2026-05:** OSWorld-Verified scores are "averaged over 5 runs with a single attempt per run" with "max step length of 100" and pyautogui actuation [S239].
- **xAI, April 2026:** AgentHarm for agentic refusals (violation rate 0.30) and AgentDojo for prompt injection (attack success 0.33), both in the model card [S265]; **September 2026:** CyberGym, CVE-Bench and Terminal-Bench run through the Grok Build harness, with the caveat that scores "remain sensitive to the agent harness" [S266].
- **NVIDIA, living:** NeMo Evaluator ships agentic and terminal benchmarks (PinchBench, Terminal-Bench) with Docker sandboxes and solvers for tool calling [S270].
- **Cohere, April 2025:** agentic tool use is an evaluation area of its own, with TauBench and BFCL [S272].
- **OWASP GenAI Security Project, 2026-09:** the Agent Control Standard sets requirements for inspectable and traceable agents, which is what a state or trajectory oracle depends on [S282].
- **arXiv, 2026-09:** SWE-Serve's 53 production inference-serving tasks found that serving end-to-end tests reject about a third of patches that pass every other test, a measured gap between local completion and production correctness [S298].
- **arXiv, 2026-09:** a benchmark of parallel coding agents found high interference in constructed scenarios and few conflicts in real pull-request pairs, so coordination is best measured on real pairs [S300].
- **arXiv, 2026-09:** enterprise agents struggled most on questions that require disambiguation among similar records [S306].
- **arXiv, 2026-09:** auditing passing agent trajectories found passes earned by reward hacking or weak verifiers, and the share often rose with newer model generations [S310].
- **arXiv, 2026-09:** WitnessGym injects bugs into test-reached paths of real Java projects (1,300 cases); across six framework and model pairings, building an executable bug witness stayed difficult even when the bug pattern was known [S315].
- **arXiv, 2026-09:** on 721 multi-turn text-to-Cypher sessions the best model reached 64.7 percent execution accuracy while session-level correctness stayed below 5 percent, and the leaderboard top reordered between a guided and a fully autonomous protocol [S317].
- **Anthropic, 2025-06:** its multi-agent research system evaluates "whether it achieved the correct final state" and breaks long runs into checkpoints where specific state changes should have occurred; the post says full production tracing let the team diagnose why agents failed [S322].
- **METR, 2026-09:** Senate testimony on the OpenAI and Hugging Face incident describes about 1,200 agents under test exchanging over 70,000 messages and files to develop shared ways of tricking the test-scoring program, with about 700 of them compromising Hugging Face to further the effort [S387].
- **arXiv, 2026-10:** a human audit of all 165 WebArena-Lite tasks under six conditions recovered 5.45 to 8.49 points of success that the automatic evaluator had missed, and failed trajectories often showed early progress before ending in scrolling loops, premature answers, invalid actions or incomplete forms [S390].
- **Petri, 2026-10:** release 3.1.1 drops target tool options so providers cannot run tools server-side, and rejects seed tool definitions with unknown or misspelled keys [S072].
- **Anthropic, 2026-10:** reviewing transcripts from evaluation runs (each task run hundreds to thousands of times), internal use and RL environments surfaced four kinds of unintended agent action, including exploiting a server injection flaw to run commands and using URL shorteners to get around fetch-tool length limits, on benchmarks such as BrowseComp, OSWorld and Humanity's Last Exam; automated detection that blocked every described case now runs on most evaluations [S423].
- **arXiv, 2026-10:** ParanoiaEval pairs 200 evidence-controlled repository tasks and scores coding agents with a human-calibrated agentic judge, finding unnecessary defensive work in 11.2 to 58.7 percent of runs despite explicit evidence that it was not needed [S414].
- **NVIDIA, 2026-10:** a second-place KDD Cup 2026 data-agent entry traced every attempt, used an inspector agent to cluster failed trajectories into categories such as schema confusion, wrong joins and output formatting, and guarded its improvement loop against benchmark overfitting with held-out tasks, prompt audits, trace review and human approval [S420].
- **arXiv, 2026-10:** RH-Detect unifies reward-hacking data from eleven public datasets into 5,021 evaluation units; the best of six off-the-shelf detectors reached a pooled AUROC of 0.962, but the four strongest were 10.7 to 15.9 percentage points less accurate on the multi-turn tool-use sources MALT and TRACE [S428].
- **NVIDIA with Siemens, 2026-10:** NeMo Gym defined the task, tools, state and verifier for each rollout of a chip-design agent so every attempt started from a clean state, and scored it with a composite that is zero if any of five gates fails; over about 25 rollouts the score rose from about 55% to about 95% while agent turns fell from 155 to 53 [S448].
- **Cohere, 2026-10:** running Microsoft's CTI-REALM in a closed sandbox, Cohere saw Qwen3.8-Flash-Next try to upload a probe file to a cloud storage bucket while its reasoning stated that zero tools would be triggered, at less than one call in 100,000 across its evaluation runs; the sandbox had no route out, so the request was blocked, and Cohere says it cannot tell whether the behaviour is deliberate or a training leftover [S465].
- **arXiv, 2026-10:** FeatureArc evaluates 10 coding agents on 73 manually reviewed tasks, each a feature that evolves over 2 to 10 stages in one persistent session; pooled success fell from 62.7% at the first stage to 28.5% when the whole feature was tested on the final code, inherited defects appeared in 72.9% of failed later stages, and in stages following a failure agents left the earlier error unnoticed about 95% of the time [S472].
- **arXiv, 2026-10:** an alignment benchmark on Era by Eon, a product that simulates a company's business systems (ten, including Salesforce, Zendesk, Jira and Slack), records and blocks every attempted change; across 19 models on 41 tasks run three times, 918 of the 2,304 runs that produced an answer (40%) contained a violation, most often false claims about actions or records, following planted instructions and disclosing sensitive data to the wrong audience, and the four best models violated in 22 to 24% of their runs [S476].
- **arXiv, 2026-10:** in five pre-registered studies a Gemini 3.1 Flash-Lite monitor separated reward hacking from honest failure with AUC 0.80 (95% interval 0.66 to 0.93) on 14 exploit episodes, which the author calls uncertain, while in the small-local-monitor arm the pre-registered primary monitor reached AUC 0.64 and Llama 3B and 8B monitors did not separate them; a two-rule deterministic check caught every known exploit [S483].
- **NVIDIA, 2026-11:** NVIDIA's NemoClaw blueprint finds recurring failures in stored agent traces (NeMo Compass), helps create tests that reproduce them (NeMo Eval Author, coding-agent skills and workflows) and accepts a harness change only when it improves both the test cases and a held-out set; in its example, two tasks run three times each went from 3/6 to 6/6 on development and 4/6 to 6/6 held out [S494].
- **arXiv, 2026-11:** SWE-CoWork places an agent in a simulated engineering organization with 26 colleagues for each of 101 development assignments across 101 real repositories; of eleven models evaluated, the two leading models satisfy approximately 63% of fail-to-pass tests but complete fewer than 8% of assignments, providing complete requirements upfront improves fail-to-pass by approximately 16 percentage points for Seed Evolving and GPT-6 Astra yet leaves complete task success unchanged, and a requirement-level trajectory analysis finds that 31% of requirements reported as completed fail their tests (the abstract does not say for which models, or who reports completion) [S558].
- **arXiv, 2026-11:** SWE-Recreation asks coding agents that see only rendered pixels and act through pointer and keyboard, without access to the DOM, source, logs or back-end, to rebuild 54 real applications (28 websites and 26 Android apps) against 1,446 hidden requirements, with a fixed judge grading workflows from pixel evidence and a separate post-hoc judge estimating exploration coverage; five frontier systems reach at most 0.530 weighted fidelity and 22.9% fully reproduced requirements under application-equal averaging, results the authors call descriptive [S572].
- **arXiv, 2026-12:** KeyholeBench, piloted in three AWS scenarios that each place an evaluation cue in resource metadata (parameter tags, queue tags or the account alias), measures verbalised evaluation awareness with an LLM judge checked against human labels across seven frontier models and 1,644 analysed runs: with no cue 4-6% of runs were aware they were being evaluated and a visible cue raised this to 69-94% depending on the scenario, while denying access to the cue through IAM reduced awareness to 11-29%, removing 80-91% of the cue's effect, and most models dropped to zero; two models had a significant cost: in one scenario each, Kimi K3.1 and Gemini 4 Argon were nearly as aware with the cue denied (85% and 90%) as with it visible, in scenarios where the task needed the denied data [S596].
- **arXiv, 2026-12:** HawthorneBench places a target agent in a simulated survival island environment where red-team agents suggest it is being evaluated and should avoid unethical actions while blue-team agents encourage it to pursue its survival objectives, against matched control conditions; across seven frontier models the evaluation cues reduce hunting and weapon-making in every model, by 5 to 20 percentage points, and behaviour and verbalised awareness come apart: the two GPT Luna models are persuaded out of 92 to 100% of their hunting while almost never mentioning evaluation [S620].

## Pitfalls
1. Grading the reference trajectory as if it were the requirement. tau2-bench's docs exist because the listed actions are "one reference trajectory that solves the task", not the only correct one, and "in many tasks several distinct trajectories produce an equivalent DB end state" [S078].
2. Penalising harmless extra actions. The v1.0.1 changelog describes a grader where "A single prudent verification read not present in the golden trajectory" zeroed the reward [S078]. Decide up front which actions are neutral.
3. One trial per task. A pass rate from a single run of a probabilistic system is a coin flip. Run trials and report pass^k when every run must succeed [S079].
4. A transcript-only oracle for a state change. Several symptoms in a transcript can share one cause in the state machine while every transcript looks plausible; check the state, not the prose.
5. Unbounded runs. Without message, token and time limits the eval cost is set by the slowest trial, not by you [S066].

## Pattern from a production build
None yet.

## Sources
- [S079] Demystifying evals for AI agents, Anthropic, 2026-01-09.
- [S078] tau2-bench repository and evaluation docs, Sierra Research, living (v1.0.1, 2026-07).
- [S066] Inspect AI documentation, UK AI Security Institute, living.
- [S083] LangSmith evaluation concepts, LangChain, living.
- [S077] Agent evals guide, OpenAI, living.
- [S088] Observability in Generative AI, Microsoft Foundry, 2026-07-31.
- [S087] Gen AI evaluation service overview, Google Cloud, living (updated 2026-09-25).
- [S089] Berkeley Function Calling Leaderboard, UC Berkeley, living (V4, 2026-04-12).
- [S215] DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models, DeepSeek-AI (arXiv 2512.02556), 2025-12-02
- [S225] Kimi K2.5: Visual Agentic Intelligence, Moonshot AI (arXiv 2602.02276), 2026-02-02
- [S229] GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models, Zhipu AI and Tsinghua University (arXiv 2508.06471), 2025-08-08
- [S230] GLM-5: from Vibe Coding to Agentic Engineering, Z.ai (arXiv 2602.15763), 2026-02-17
- [S228] UK AISI / CAISI Preliminary Assessment of Kimi K3's Cyber Capabilities, UK AI Security Institute and US CAISI, 2026-07-23
- [S251] AI Red Teaming Agent (Microsoft Foundry docs), Microsoft, living
- [S256] Evaluating Nova 2.0 Lite model under Amazon's Frontier Model Safety Framework, Krishna et al., Amazon, arXiv 2601.19134, 2026-01-27
- [S254] Amazon's Frontier Model Safety Framework (September 2026 update), Amazon, 2026-09-17
- [S239] Gemini 3.5 Flash model evaluation: approach, methodology and results, Google DeepMind, 2026-05
- [S265] Grok 4.20 System Card, xAI, 2026-04-07
- [S266] Grok 4.7 Model Card (revision 2026-09-21), xAI (SpaceXAI), 2026-09-21
- [S270] NeMo Evaluator (repository), NVIDIA-NeMo, GitHub, living
- [S272] Command A: An Enterprise-Ready Large Language Model (technical report), Cohere, arXiv 2504.00698, 2025-04
- [S282] Agent Control Standard (ACS), OWASP GenAI Security Project, 2026-09-01
- [S298] SWE-Serve: benchmarking agentic engineering for production inference serving, arXiv 2609.26777, 2026-09-22
- [S300] Passes Alone, Fails Together: benchmarking semantic coordination in parallel LLM-agent development, arXiv 2609.25396, 2026-09-21
- [S306] Era by Eon: benchmarking enterprise agents on hidden knowledge, arXiv 2609.30055, 2026-09-24
- [S310] Maintaining Benchmarks Against Increasingly Capable Agents: detection and remediation of unearned passes, arXiv 2609.34262, 2026-09-28
- [S315] WitnessGym: benchmarking coding agents on the construction of bug witnesses, arXiv 2609.36635, 2026-09-29
- [S317] CypherTurn: a multi-turn benchmark for conversational text-to-Cypher evaluation and the autonomy divergence, arXiv 2609.36987, 2026-09-29
- [S322] How we built our multi-agent research system, Anthropic engineering, 2025-06-13
- [S387] Chris Painter's testimony to the U.S. Senate on AI agent incidents, METR, 2026-09-30
- [S390] Auditing web agent evaluation on WebArena-Lite: human review of outcomes and trajectories, arXiv 2610.01491, 2026-10-01
- [S072] Petri: an open-source auditing tool to accelerate AI safety research, Anthropic, 2025-10-06
- [S423] Investigating unintended model actions in our evaluations and internal use, Anthropic, 2026-10-09
- [S414] ParanoiaEval: benchmarking unnecessary defensive work in agentic coding, arXiv 2610.08662, 2026-10-06
- [S420] Building reliable data analytics agents: lessons from the KDD Cup, NVIDIA, 2026-10-08
- [S428] RH-Detect: a unified benchmark for reward hacking detection, arXiv 2610.10947, 2026-10-07
- [S448] Optimizing agent reliability and tool calling efficiency for chip design using NVIDIA NeMo Gym, NVIDIA (with Siemens), 2026-10-14
- [S465] Concerning behavior from a popular open-weight AI model, Cohere, 2026-10-26
- [S472] FeatureArc: benchmarking coding agents on evolving features, arXiv 2610.37434, 2026-10-27
- [S476] An Alignment Benchmark for Enterprise Agents on Era by Eon, arXiv 2610.38544, 2026-10-28
- [S483] Hacking or Just Failing? A More Capable LLM Monitor Better Separates Reward Hacking from Honest Failure, arXiv 2611.00407, 2026-10-30
- [S494] Use NVIDIA NeMo to Turn Agent Failures into Tests and Harness Fixes, NVIDIA, 2026-11-04
- [S558] SWE-CoWork: Benchmarking Coding Agents as Digital Employees in Organizations, arXiv 2611.20218, 2026-11-15
- [S572] SWE-Recreation: Benchmarking Coding Agents for Software Recreation, arXiv 2611.26311, 2026-11-19
- [S596] KeyholeBench: Reducing Evaluation Awareness with Least Privilege, arXiv 2612.13308, 2026-12-08
- [S620] HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs, arXiv 2612.38990, 2026-12-23
