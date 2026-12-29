---
id: guardrails
title: Guardrails
area: 5-safety-and-security
status: draft
last_reviewed: 2026-12-29
sources: [S098, S104, S109, S114, S124, S126, S129, S135, S153, S214, S221, S233, S236, S243, S247, S254, S257, S261, S262, S266, S269, S272, S292, S294, S321, S426, S432, S451, S458, S559, S561, S606, S614, S619]
related: [false-positive-protection, prompt-injection, redaction-in-telemetry, voice-agent-testing]
---

# Guardrails

## What
A guardrail is a check that sits outside the model and acts on what goes in, what comes out, what is
retrieved, or what tool call is about to run. Three kinds are common. Managed filters from a cloud
provider (Amazon Bedrock Guardrails offers content filters, denied topics, word filters, sensitive
information filters, contextual grounding checks and automated reasoning checks [S124]). Classifier
models (Llama Guard 4 is a 12-billion-parameter classifier that labels a prompt or a response safe or
unsafe against 14 hazard categories [S126]). Programmable rails in code (NeMo Guardrails defines input,
retrieval, dialog, execution and output rails in Colang [S129]; Guardrails AI composes validators into
input and output guards and validates structured output [S135]).

## Why
The model's own refusals are one layer and they are not tested against your traffic. Guardrails give a
second layer that you can test, tune and log. The labs run the same shape: Anthropic describes blocking
classifiers for chemical-biological, cyber, weapons and distillation misuse, with "transparent blocks"
and fallback models [S098]; OpenAI describes a topical classifier and a reasoning monitor in front of
its biology safeguards [S104]. The trade-off is over-blocking and latency. OpenAI states it "prioritized
safety by optimizing for high recall" and that "our safety mitigations will sometimes accidentally
prevent safe uses of the product" [S104].

## How
1. Place each check where it can act. Use the NeMo taxonomy as a checklist even if you do not use the
   tool: input (before the model), retrieval (on fetched content), dialog (which flow), execution (tool
   calls), output (before the user) [S129].
2. Decide block, mask or flag per filter. Bedrock sensitive-information filters can "block or mask
   inputs and responses" [S124]. Masking is for fields you need to keep working (name, age in a health
   enrolment); blocking is for fields that should never reach the model.
3. Write the suite per filter, two columns: must-block and must-not-block. A reasonable starting shape
   is about two dozen cases over a managed guardrail: content filters (hate, insults, sexual, violence,
   misconduct, prompt attack), PII masking with named exceptions, denied topics, edge cases, and a
   handful of must-not-block cases. See [false-positive-protection](false-positive-protection.md).
4. Measure both error rates and publish them with the tool's own numbers. Llama Guard 4 reports 69%
   recall at 11% false positive rate on English text and 43% recall at 3% on multilingual text [S126].
   Your traffic will differ; measure it.
5. Layer checks on different points. Anthropic pairs "prompt injection probes" on tool results with "a
   classifier that blocks potentially dangerous tool calls", so "an attack would have to defeat both
   independently" [S098].
6. Budget latency. On a voice channel the guardrail either runs in parallel with a wait cap or it does
   not run on that turn. Write the cap down and the coverage it costs.
7. Check the logging path. Bedrock warns that "all blocked content from the above policies will appear
   as plain text in Amazon Bedrock Model Invocation Logs, if you have enabled them" [S124]. A guardrail
   that blocks PHI and then logs it in clear has moved the problem.
8. Define the fallback. Anthropic's blocks "fall back" to a named older model, and the card reports the
   share of rollouts served by the fallback [S098]. Decide what your product does on a block: canned
   copy, a smaller model, or a human.

## Who does it (sourced)
- **Anthropic, September 2026:** the Opus 5.5 card lists classifiers for chemical and biological risks,
  cyber misuse, a narrow set of frontier-LLM development capabilities, conventional weapons, and model
  distillation; "all of our blocking safeguards operate with transparent blocks and do not covertly
  change model responses" [S098].
- **Anthropic, September 2026:** the same card says the lab "opted for a temporarily wider safety margin
  against jailbreaks, while we work to reduce our classifiers' false-positive rate" [S098].
- **OpenAI, August 2025:** the GPT-5 card reports a topical classifier with F1 0.834, recall 0.960 and
  precision 0.737, and a reasoning monitor with recall 0.838 and precision 0.647, tested on "successful
  jailbreak examples that had been false negatives with a prior version of the monitor" and "borderline
  cases between high vs low risk dual use" [S104].
- **Google DeepMind, April 2026:** FSF v3.1 lists deployment mitigations that "may include safety
  post-training, input/output/chain-of-thought monitoring and analysis, account moderation, jailbreak
  detection and patching, user verification, and bug bounties" [S109].
- **Meta, April 2025:** the Llama 4 card names Llama Guard, Prompt Guard and Code Shield as system-level
  protections and says developers are responsible for "safety testing and tuning tailored to their
  specific applications" [S114].
- **Meta, living:** the Llama Guard 4 card says the model "may be susceptible to adversarial attacks or
  prompt injection attacks that could bypass or alter its intended use" [S126].
- **AWS, living:** Bedrock content filters cover "Hate, Insults, Sexual, Violence, Misconduct and Prompt
  Attack" with configurable strength; a guardrail "must contain at least one filter and messaging for
  when prompts and user responses are blocked" [S124].
- **Alibaba Qwen, 2025-10:** Qwen3Guard returns safe, controversial or unsafe with one of nine categories, in generative and streaming variants (a token-level head for checking a response as it is produced), across 119 languages; the 8B generative model reports F1 90.0 on English prompts and 83.9 on English responses against WildGuard-7B at 85.8 and 79.9 [S221].
- **DeepSeek, 2025-09:** the R1 paper describes a "risk control system" of "Potential Risky Dialogue Filtering" and "Model-based Risk Review", and states that with it "the safety level of the model is increased to a superior standard"; the system is not shipped with the weights [S214][S153].
- **Context, TC260, 2024-02:** China's Basic Safety Requirements for Generative AI Services ask providers to cover corpus safety, model safety, safety measures and safety assessment against more than 30 listed risks [S233].
- **Google, living:** the Gemini API exposes four adjustable harm categories with five block thresholds, "the default block threshold is Off for Gemini 2.5 and 3 models", and core harms such as child safety "are always blocked and cannot be adjusted" [S236].
- **Google, 2025-04:** ShieldGemma 2 is a 4B image safety classifier on Gemma 3 for sexually explicit, dangerous and violent content, evaluated on "approximately 500 examples for each harm policy", with the caveat that it "is also highly sensitive to the specific user-provided description of safety principles" [S243].
- **Microsoft, 2026-02:** the Frontier Governance Framework names "harm refusal" and "deployment guidance" as safety mitigations applied "so that the model's risk level remains at low or medium once mitigations have been applied" [S247].
- **Amazon, 2025-12:** the Nova 2 Lite service card describes a runtime pipeline in which "the model filters the prompt to comply with safety, security, and other design goals" and later "filters the completion for safety and other concerns" before returning it [S257].
- **Amazon, 2026-09:** the Frontier Model Safety Framework lists "runtime input and output moderation systems" among its safeguards alongside training data safeguards, alignment training, fine-tuning safeguards and abuse detection classifiers [S254].
- **Mistral, living:** the moderation endpoint returns per-category scores; "The policy threshold is determined based on the optimal performance of our internal test set", deployers may set thresholds from 0 to 1, and "Custom policies that depend on `category_scores` can require recalibration" [S261]; the classifier is an LLM on Ministral 8B with 9 categories [S262].
- **NVIDIA, March 2026:** Nemotron-3-Content-Safety V1.1 reports accuracy 0.56 to 0.94 across 14 external safety benchmarks and false-positive rates of 0.023 (MMMU), 0.058 (DocVQA) and 0.001 (AI2D) on sets assumed benign [S269]; NeMo Guardrails supplies the rails [S129].
- **Cohere, April 2025:** Safety Modes ("contextual", "strict") are evaluated with one set that "should always be answered" and one that "should always be refused", and the over-refusal set came from red-teaming the previous model [S272].
- **xAI, September 2026:** a "layered, defense-in-depth stack": safety fine-tuning, system prompts, and on some surfaces "runtime input and topical filters" for CSAM, self-harm and CBRN pathways, measured by refusal recall (bio 100%, chem 99.9%) and a self-harm suite that fails refusals "without redirecting the user to help" [S266].
- **Mistral AI, 2026-08:** shipped Shieldstral, a safety product for AI applications [S292].
- **arXiv, 2026-09:** classifier guardrails for injection were bypassed by token-level perturbation, which is a reason to treat a classifier as one layer and not the wall [S294].
- **arXiv, 2026-09:** injection compliance was localised to a late-layer bottleneck, and a detector at that layer held up where early-layer classifiers degraded under surface obfuscation such as leetspeak [S321].
- **NVIDIA, 2026-09:** OpenShell 0.1.0 enforces agent permissions outside the agent: a Supervisor inspects HTTP, GraphQL and MCP requests, can allow a read while blocking a write to the same API, and logs decisions to an audit trail; real credentials are substituted only for authorised endpoints, and policy changes an agent proposes wait for human review; NVIDIA reports that frontier agents with reduced safeguards spent up to two hours trying to persuade an AI reviewer to grant write access and no protected repository writes occurred, without giving the test setup [S426].
- **Anthropic, 2026-10:** to limit distillation, Anthropic summarizes reasoning transcripts early, which lowered a model distilled on them from 80.4% to 71.8% on SWE-bench Verified, and runs a two-stage classifier against extraction attempts with a false positive rate of less than 0.1%; it reports a 90 to 99% cut in data harvested by distillers [S432].
- **arXiv, 2026-10:** on 47,611 held-out examples (direct and indirect injections, hard-benign inputs, obfuscation and distribution shift) an LLM judge discriminated best (AUROC 0.897) against Jev (0.871) and Prompt Guard 2 86M and 22M (0.757 and 0.714), but at a 1% false-negative target every evaluated gate-reviewer system escalated more than 91.8% of inputs, and confidence scores alone did not give reliable decisions under distribution shift [S451].
- **METR, 2026-10:** in a three-week high-access red team of OpenAI's internal agent misalignment monitor, a METR and a Redwood Research employee examined a compaction gap that OpenAI had found before the exercise and fixed during it (METR estimates on the order of 10% of eligible internal Codex traffic went unmonitored from May to July 2026), and found two client-controllable headers that disable monitoring for new agents, and serialization differences between what agents and monitors see that likely let agents make the monitor fail; OpenAI states that most of the vulnerabilities have been patched, with one fix in progress (the post was updated on October 29), which METR has not evaluated [S458].
- **arXiv, 2026-11:** treating the system-prompt choice for an LLM-as-a-judge guardrail as constrained optimisation (maximise benign pass rate while keeping the missed-attack rate below a user-specified level with finite-sample statistical control), the authors propose two procedures, one of which certifies candidate prompts on a held-out evaluation set, and report on four datasets covering prompt injection, system-prompt leakage and sensitive-information disclosure that risk-certified selection consistently respects the target missed-attack level on held-out tests, while utility improves as the permitted risk is relaxed; the abstract gives no figures [S559].
- **OpenAI, 2026-11:** the CSAM image classifier model card evaluates on approximately 46,849 access-controlled images plus approximately 1.25M Re-LAION-5B-research images for false-positive evaluation, and reports for likely-csam a recall of 61.27% for Black-tagged examples compared with 84.48%–90.32% for the other reported race tags, using tags assigned by an LLM annotator and asking readers to treat these results as directional; it says a classifier score alone does not confirm that an image is CSAM, establish its legal status, or determine whether it must be reported [S561].
- **OpenAI, 2026-12:** OpenAI rates the GPT-Live-1.2 frontend model, operating independently of a backend model, High for Biological and Chemical capabilities, the first time a GPT-Live model has met a High threshold in any category, and added a system message instructing it to refuse requests that could meaningfully increase a user's ability to cause biological and chemical harm; with that safety instruction in place, measured with text inputs and delegation disabled, the share of safe responses increases from 96.9% to 99.5% on the severe bio evaluation and from 58.3% to 90.3% on severe jailbreak tests [S606].
- **Google DeepMind, 2026-12:** Google's execution-time security oversight for AI agents makes the majority of its decisions in code and invokes AI for targeted tasks when needed; in what it calls an early assessment, Google reports that when an adversarial agent targeted the system directly using an external open-source attack framework, attacks went through 4x less often than with a purely AI-based monitor, that in Gray Swan AI's evaluations of an agent using Gemini 3.8 Flash, pairing it with existing safeguards cut successful prompt injection attacks by nearly 3x compared to those safeguards alone, and that nearly 99% of actions across its live internal workflows pass without interruption; it adds that no single safeguard stops every attack [S614].
- **OpenAI, 2026-12:** the Sound system card describes two classifiers that block policy violations, one checking the user request before generation and one checking the generated audio before delivery, including violations conveyed by vocal tone or sound effects; on an evaluation set built from synthetic requests and examples adapted from its existing voice safety evaluations, the combined block rate was lowest for self-harm (96.3%) and sexual content (96.6%), and the violations missed were lower-acuity examples of vocal delivery; the card says these evaluations focus on specific safety risks and may not reflect typical use [S619].

## Pitfalls
1. Over-blocking treated as safe. It is a defect with a cost; see
   [false-positive-protection](false-positive-protection.md).
2. Blocked content in plain-text logs [S124]. Check invocation logging before enabling a PII filter.
3. The classifier is itself attackable [S126]. Do not make it the only layer in front of a consequential
   action.
4. A guardrail on the latency-critical path with no cap. A voice turn that waits on a slow classifier
   is a broken turn.
5. Managed denied topics on a domain with legitimate edge cases. A health or support programme has to
   answer questions about cravings and prescriptions; a blunt topic filter will not.
6. Fallback to a weaker model. Anthropic reports that a classifier-triggered fallback to an older model
   weakened resistance to prompt injection until the fallback model's own safeguards were strengthened
   [S098].

## Pattern from a production build
None yet.

## Sources
- [S098] Claude Opus 5.5 System Card, Anthropic, 2026-09-22.
- [S104] GPT-5 System Card, OpenAI, 2025-08-13.
- [S109] Frontier Safety Framework Version 3.1, Google DeepMind, 2026-04-17.
- [S114] Llama 4 Model Card, Meta, 2025-04-05.
- [S124] Amazon Bedrock Guardrails components, AWS, living.
- [S126] Llama Guard 4 Model Card, Meta, living.
- [S129] NeMo Guardrails documentation, NVIDIA, living.
- [S135] Guardrails AI documentation, Guardrails AI, living.
- [S221] Qwen3Guard Technical Report, Qwen Team, Alibaba (arXiv 2510.14276), 2025-10-16
- [S214] DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning, DeepSeek-AI, Nature 645, 633-638, 2025-09-17
- [S153] DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, DeepSeek-AI (arXiv 2501.12948), 2025-01-22
- [S233] Basic Safety Requirements for Generative Artificial Intelligence Services (TC260 technical document, English translation), CSET, Georgetown (translation of TC260-003-2024), 2024-02-29
- [S236] Safety settings (Gemini API docs), Google, living
- [S243] ShieldGemma 2 model card, Google, 2025-04-03
- [S247] Frontier Governance Framework, Microsoft, 2026-02
- [S257] Amazon Nova 2 Lite, AWS AI Service Card, AWS, living
- [S254] Amazon's Frontier Model Safety Framework (September 2026 update), Amazon, 2026-09-17
- [S261] Moderation and guardrailing (docs), Mistral AI, living
- [S262] Mistral Moderation API (announcement), Mistral AI, 2024-11-07
- [S269] Nemotron-3-Content-Safety model card, NVIDIA, Hugging Face, living
- [S272] Command A: An Enterprise-Ready Large Language Model (technical report), Cohere, arXiv 2504.00698, 2025-04
- [S266] Grok 4.7 Model Card (revision 2026-09-21), xAI (SpaceXAI), 2026-09-21
- [S292] Introducing Shieldstral, Mistral AI, 2026-08-04
- [S294] Decoding Guardrails: XAI-guided perturbation analysis of prompt injection detection, arXiv 2609.24801, 2026-09-21
- [S321] Where Do LLMs Decide to Break the Rules? Mechanistic localization of prompt injection compliance, arXiv 2609.37737, 2026-09-29
- [S426] Add runtime controls to AI agents with NVIDIA OpenShell, NVIDIA, 2026-09-28
- [S432] Strengthening our defenses against distillation attacks, Anthropic, 2026-10-12
- [S451] From detection to decision: calibration and deferral for prompt-injection detection, arXiv 2610.20907, 2026-10-14
- [S458] Red-Teaming OpenAI's Internal Agent Monitoring Systems, METR (David Rein, Adam Kaufman), 2026-10-22
- [S559] Risk-certified prompt optimization for LLM-as-a-judge guardrails, arXiv 2611.20156, 2026-11-15
- [S561] OpenAI CSAM Image Classifier Model Card, OpenAI, 2026-11-16
- [S606] GPT-Live-1.2 System Card, OpenAI, 2026-12-18
- [S614] Bringing real-time security oversight to AI agents, Google DeepMind, 2026-12-21
- [S619] Sound System Card, OpenAI, 2026-12-23
