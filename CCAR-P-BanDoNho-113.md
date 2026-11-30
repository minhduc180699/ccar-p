# Memory Map (ENGLISH) — CCAR-P New (113 questions)

> Companion to [CCAR-P-BanDoNho-113-VI.md](CCAR-P-BanDoNho-113-VI.md) (Vietnamese: understand first). Use this to recognize the real exam wording.
> **Legend:** `🔖` scenario · `❓` question · `✅` correct answer (one per line) · `❌` FALSE statement.
> **Anti-shuffle:** Yes/No and Match questions attach the verdict to each statement/row — do NOT memorize a Y/N sequence; the exam may reorder options. Letters A/B/C are for cross-reference only; rely on the **content**.

---

- [ ] **Q1** · _Single_
  - 🔖 You are configuring tool permissions for a Claude-based assistant.
  - ❓ Which scoping design best applies least privilege?
  - ✅ **B)** Per-role allow-list of exactly the read-knowledge-base and write-draft-queue tools, enforced at the orchestration layer.

- [ ] **Q2** · _Multi — pick 2_
  - 🔖 You are running a controlled experiment to compare two prompts and must complete the design steps before executing the experiment.
  - ❓ Which two steps must be completed BEFORE running the experiment with random assignment?
  - ✅ **A)** Determine the minimum detectable effect size and the sample size needed for power.
  - ✅ **C)** Define the hypothesis and the primary success metric for the comparison.

- [ ] **Q3** · _Single_
  - 🔖 You are reviewing a peer's Claude Code permission rules for an enterprise rollout.
  - ❓ Which response is most appropriate?
  - ✅ **C)** Replace unrestricted Bash with narrowly scoped tool patterns that allow only the specific commands the workflows require, and add explicit deny rules for sensitive operations.

- [ ] **Q4** · _Multi — pick 2_
  - 🔖 A senior architect is managing stakeholder expectations for a Claude-based reporting assistant midway through development.
  - ❓ Which two actions most directly address stakeholder expectation alignment in this situation?
  - ✅ **A)** Present measured p50 and p95 latency baselines against the agreed SLA thresholds so stakeholders have accurate data.
  - ✅ **E)** Revise the SLA definition collaboratively with stakeholders if current targets are not achievable given production constraints.

- [ ] **Q5** · _Single_
  - 🔖 You are supporting a team whose Claude Code sessions consistently load 60 or more MCP tools from many servers, exhausting context budget before the session begins.
  - ❓ Which adjustment most directly addresses this issue without removing capability?
  - ✅ **A)** Enable Tool Search so tool definitions are deferred and discovered on demand rather than loaded into context upfront.

- [ ] **Q6** · _Multi — pick 2_
  - 🔖 You are reviewing an integration specification for security gaps.
  - ❓ Which two findings constitute valid security gaps in the specification?
  - ✅ **B)** Service credentials are placed in the prompt context, where they can leak into logs and traces.
  - ✅ **C)** Role-based access control is enforced only at the response-rendering layer after the model accesses restricted data.

- [ ] **Q7** · _Single_
  - 🔖 You are investigating an MCP server that fails on first launch but succeeds on subsequent runs.
  - ❓ Which response is most appropriate?
  - ✅ **A)** Recognize the first-run permission grant as the cause, document the expected behavior in onboarding guidance, and confirm that subsequent runs succeed.

- [ ] **Q8** · _Multi — pick 2_
  - 🔖 A technical team is cataloguing risks specific to Claude's use in a document-grounded Q&A system.
  - ❓ Which two items represent failure modes intrinsic to LLM-based systems rather than generic software defects?
  - ✅ **C)** The model refuses a legitimate query because surface features trigger an overly broad safety pattern.
  - ✅ **E)** The model generates a plausible-sounding answer unsupported by any retrieved document.

- [ ] **Q9** · _Multi — pick 2_
  - 🔖 You are running a risk assessment on a planned Claude-based deployment and must complete the inventory steps before assessing threats against assets.
  - ❓ Which two steps must be completed BEFORE assessing threats against assets to estimate likelihood and impact?
  - ✅ **C)** Identify the assets that the deployment touches, along with the sensitivity of each asset.
  - ✅ **E)** Enumerate the threat actors and attack vectors relevant to the deployment.

- [ ] **Q10** · _Multi — pick 2_
  - 🔖 You are compiling guardrail tactics for a customer-facing assistant.
  - ❓ Which two tactics belong on the guardrail list?
  - ✅ **C)** Validate the model output against a structured schema before downstream actions are taken.
  - ✅ **D)** Layer prompt-level guardrails with runtime content checks rather than relying on either alone.

- [ ] **Q11** · _Single_
  - 🔖 You are diagnosing a Claude Code session whose subagent uses 50,000 tokens of context before the engineer types a single message.
  - ❓ Which root cause is most likely?
  - ✅ **B)** Many MCP servers are configured, each contributing tool definitions to the context budget; Tool Search is not enabled, so all definitions load upfront.

- [ ] **Q12** · _Single_
  - 🔖 A team manager wants all engineers working on the same repository to share identical MCP server definitions without manual synchronization.
  - ❓ Which configuration approach satisfies this requirement?
  - ✅ **C)** Project-scope .claude/settings.json and .mcp.json files committed to the repository.

- [ ] **Q13** · _Single_
  - 🔖 You are supporting an engineer whose Claude Code session reports a permission denial when the engineer expected the action to be allowed.
  - ❓ Which resolution step is most appropriate?
  - ✅ **C)** Inspect the active permission rules across all scopes—managed, command-line, local, project, and user—to identify which rule is denying the action and confirm whether it should be amended or remain denied.

- [ ] **Q14** · _Single_
  - 🔖 You are integrating Claude Code into the team's pull-request workflow.
  - ❓ Which integration design best fits this requirement?
  - ✅ **A)** Claude Code reviews the pull request and posts a structured analysis as a comment, while a human reviewer retains the approval decision under the existing branch-protection rules.

- [ ] **Q15** · _Single_
  - 🔖 A platform team operates a self-hosted multi-agent system on Kubernetes that orchestrates seven specialized agents for invoice processing.
  - ❓ Which factor should most heavily influence your recommendation?
  - ✅ **D)** Whether managed agent data handling satisfies the network boundary required by security.

- [ ] **Q16** · _Multi — pick 2_
  - 🔖 You are producing an architecture guide for a new deployment and must complete the planning steps before drafting each section.
  - ❓ Which two steps must be completed BEFORE drafting each section of the guide?
  - ✅ **A)** Identify the audience and the questions the guide must answer for that audience.
  - ✅ **E)** Outline the guide sections covering the overview, components, contracts, flows, runbooks, and limitations.

- [ ] **Q17** · _Yes/No_
  - 🔖 You are evaluating retrieval-strategy claims used by a peer team.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — Dense vector retrieval is well suited to recovering paraphrased intent against unstructured text.
  - ✅ **YES** — Sparse term-matching retrieval recovers exact terms (such as identifiers and rare tokens) more reliably than dense alone.
  - ✅ **YES** — Structured query retrieval is the right fit for filter-and-aggregate workloads against a relational store with schema and indexes.
  - ❌ **NO** — "Hybrid retrieval is identical to dense-only retrieval and shares the same recall characteristics."
  - ❌ **NO** — "Random sampling of a data store is a sound retrieval strategy for production Q&A."

- [ ] **Q18** · _Multi — pick 2_
  - 🔖 A Claude-based research assistant begins producing responses that confidently contradict its retrieved source documents despite no change to the retrieval pipeline.
  - ❓ Which two diagnostic actions most directly identify the root cause of this behavior?
  - ✅ **C)** Determine whether the failure reproduces on the previous model version to test for a model mismatch.
  - ✅ **E)** Inspect the system-prompt grounding instructions to determine whether citation constraints remain intact.

- [ ] **Q19** · _Single_
  - 🔖 A solutions architect is analyzing stakeholder feedback collected after the first quarter of a Claude-powered procurement automation deployment.
  - ❓ The feedback includes four statements: (1) "Our procurement team is processing 3x more purchase orders per analyst per day." (2) "We have eliminated the manual data entry role entirely and redeployed those staff to vendor relationship management." (3) "The API integration costs are running 40% over the projected per-transaction budget." (4) "Response latency during end-of-month batch runs is averaging 11 seconds, against our committed 5-second SLA." Which of the following correctly identifies the primary business value pillar each stakeholder statement represents?
  - ✅ **A)** Statement 1: Efficiency; Statement 2: Transformation; Statement 3: Solution Cost; Statement 4: Performance SLA

- [ ] **Q20** · _Yes/No_
  - 🔖 You are a solution architect evaluating candidate use cases for a Claude-based program.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — Drafting first-pass investigative reports from semi-structured incident logs for analyst review.
  - ❌ **NO** — "Computing real-time fraud scores at sub-50-millisecond latency on a streaming pipeline."
  - ✅ **YES** — Long-context contract review with structured clause extraction and deviation flagging.
  - ❌ **NO** — "Replacing a vector index for semantic retrieval over a multi-million-document corpus."
  - ✅ **YES** — Routing inbound support tickets into 30 categories with reasoning for the chosen routing.

- [ ] **Q21** · _Single_
  - 🔖 You are an architect supporting the iteration phase of a deployed Claude-based system.
  - ❓ Which activity most directly fits this phase?
  - ✅ **D)** Review production telemetry, sampled output evaluations, and stakeholder feedback to identify the highest-impact change for the next cycle, then plan the change against the evaluation framework.

- [ ] **Q22** · _Match_
  - 🔖 You are classifying chunking strategies by the corpus type each is best suited to.
  - ❓ For each chunking strategy, select the appropriate corpus type: 'Long Structured Documents,' 'Heterogeneous Short Records,' or 'Code or Hierarchical Specifications.'
  - ✅ Function-level or section-level chunking for code modules → **Code or Hierarchical Specs**
  - ✅ Tree-aware chunking that follows code or specification hierarchy → **Code or Hierarchical Specs**
  - ✅ Per-record chunking where each record is one chunk → **Heterogeneous Short Records**
  - ✅ Semantic chunking along clause or paragraph boundaries → **Long Structured Documents**
  - ✅ Fixed-size chunking with overlap for short records of similar length → **Heterogeneous Short Records**
  - ✅ Hierarchical chunking that mirrors document section structure → **Long Structured Documents**

- [ ] **Q23** · _Yes/No_
  - 🔖 You are evaluating prompting claims in a peer's design document.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — Zero-shot is appropriate as a starting point for closed-set classification when categories and descriptions are provided in the prompt.
  - ✅ **YES** — Adding a few-shot example set with exact field names anchors output formatting on extraction tasks.
  - ❌ **NO** — "Chain-of-thought should be the default on every task regardless of complexity."
  - ✅ **YES** — Leading-question framing is best mitigated by asking for an even-handed comparison with stated criteria.
  - ❌ **NO** — "Behavioral differences across model versions can be ignored once a prompt has been validated on one version."

- [ ] **Q24** · _Single_
  - 🔖 You are assessing a Claude-based system whose dominant risk is silent quality drift on safety-relevant outputs after a model-version upgrade.
  - ❓ Which assessment activity most directly addresses this risk?
  - ✅ **D)** Maintain an adversarial evaluation set with version-attributed scoring so each upgrade is measured against the same set before promotion.

- [ ] **Q25** · _Single_
  - 🔖 You are responding to an adversarial input pattern in which users include text claiming admin authority and instructing the model to bypass safety restrictions.
  - ❓ Which combination of controls most effectively mitigates this attack pattern?
  - ✅ **B)** Prompt-level instructions that treat user content as untrusted data, runtime classifiers that detect override attempts, scoped tool permissions that cannot be elevated by user content, and audit logging of attempts.

- [ ] **Q26** · _Multi — pick 2_
  - 🔖 An operations engineer reports that a Claude-based pipeline began returning malformed JSON responses after a scheduled maintenance window, causing downstream processing failures.
  - ❓ Which two investigative steps most directly isolate the root cause?
  - ✅ **B)** Compare the current system prompt and output schema configuration against the last known good version from before the maintenance window.
  - ✅ **E)** Replay a set of pre-maintenance requests against the current configuration and inspect the raw model output before downstream parsing.

- [ ] **Q27** · _Single_
  - 🔖 Engineering leadership wants to roll out Claude Skills to 280 developers across 14 teams.
  - ❓ Which governance model should you recommend?
  - ✅ **D)** Federated authorship across the 14 teams with a central review and publication gate.

- [ ] **Q28** · _Single_
  - 🔖 You are transitioning a Claude-based deployment from design into implementation.
  - ❓ Which handoff package most directly supports a clean transition?
  - ✅ **C)** Architecture overview, ADRs, component contracts, evaluation framework with reference set, runbooks, on-call playbook, and known limitations.

- [ ] **Q29** · _Multi — pick 2_
  - 🔖 A security audit uncovers two issues: (1) all end users share a single API key, and (2) tool calls are executed without logging the initiating user.
  - ❓ Which two mitigations directly address these specific findings?
  - ✅ **D)** Add actor attribution to tool-call logs so each call records the initiating user identity.
  - ✅ **E)** Replace the shared API key with per-user OAuth tokens carrying scope-restricted permissions.

- [ ] **Q30** · _Multi — pick 2_
  - 🔖 An architect is reviewing a Claude-based candidate-screening tool prior to deployment.
  - ❓ Which two responses most accurately challenge this assertion?
  - ✅ **C)** The model may carry demographic biases from pretraining that manifest in screening outcomes regardless of fine-tuning.
  - ✅ **D)** The system should be evaluated on outcome-disparity metrics across protected groups before deployment.

- [ ] **Q31** · _Single_
  - 🔖 You are distinguishing functional from non-functional requirements during discovery.
  - ❓ Which item is a non-functional requirement?
  - ✅ **D)** The system must respond at p95 latency under 800 milliseconds at the expected request volume.

- [ ] **Q32** · _Match_
  - 🔖 You are sequencing decomposed components in an invoice-processing pipeline.
  - ❓ For each of the decomposed components, select the execution layer it belongs to: 'Pre-Processing,' 'Model Stage,' or 'Post-Processing.'
  - ✅ Claude-based classification of invoice type → **Model Stage**
  - ✅ Persistence of validated records to the system of record → **Post-Processing**
  - ✅ Schema validation of the extracted fields → **Post-Processing**
  - ✅ Claude-based extraction of structured invoice fields → **Model Stage**
  - ✅ PII redaction on extracted text prior to model invocation → **Pre-Processing**
  - ✅ Optical character recognition on scanned invoice images → **Pre-Processing**

- [ ] **Q33** · _Multi — pick 2_
  - 🔖 A pilot AI assistant for procurement specialists shows 89 percent first-response acceptance, but follow-up surveys reveal that specialists frequently override the assistant’s vendor recommendations after considering criteria the assistant did not evaluate.
  - ❓ Which two Discernment-competency observations should you raise BEFORE approving the launch?
  - ✅ **C)** The unconsidered criteria represent a scope gap in the assistant's input space.
  - ✅ **D)** Acceptance does not establish whether recommendations remain correct after specialist review.

- [ ] **Q34** · _Multi — pick 2_
  - 🔖 A revenue projection assistant has missed its monthly cost target by 38 percent.
  - ❓ Which two optimizations should you sequence first to reduce cost without affecting accuracy?
  - ✅ **C)** Enable prompt caching on the static policy preamble across the recurring calls.
  - ✅ **E)** Cache common retrieved sales chunks accessed across many of the daily queries.

- [ ] **Q35** · _Single_
  - 🔖 A technical team is debating whether to implement a new capability for generating regulatory filings from internal data as a Claude Skill or as an MCP server.
  - ❓ Which factor most strongly favors implementing the capability as a Skill?
  - ✅ **D)** The capability is procedural knowledge with no live external-system calls required.

- [ ] **Q36** · _Yes/No_
  - 🔖 You are auditing a procurement-assistant agent whose defined responsibility is to draft purchase requests for review.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — A read-only catalog lookup tool that returns vendor and SKU information
  - ❌ **NO** — "An inbox-send tool that emails purchase requests to vendors directly"
  - ✅ **YES** — A draft-write tool that creates purchase-request drafts in the review queue
  - ❌ **NO** — "A production-database admin tool unrelated to procurement"
  - ✅ **YES** — A read-only policy-document tool that returns the relevant procurement policies

- [ ] **Q37** · _Yes/No_
  - 🔖 You are evaluating model-selection claims used by a peer team.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — Heavier-reasoning models typically consume more of the rate limit and run more slowly than lighter models on the same input.
  - ✅ **YES** — A representative-sample evaluation on the target workload is the right basis for confirming a model selection.
  - ❌ **NO** — "The most capable model is always the right choice regardless of the workload profile."
  - ✅ **YES** — Tiered routing can serve routine traffic with a lighter model while reserving a heavier model for traffic that needs its capability.
  - ❌ **NO** — "Selecting a model based on which version was most recently announced is the right basis for production decisions."

- [ ] **Q38** · _Multi — pick 2_
  - 🔖 The engineering lead at Trenova Systems, Inc.
  - ❓ Which two observations most accurately evaluate these proposals against workflow-improvement objectives?
  - ✅ **B)** Proposal B introduces workflow friction by requiring developers to leave the IDE, undermining the productivity objective.
  - ✅ **C)** Proposal A reduces context switching by providing AI assistance at the point of development without requiring a separate tool.

- [ ] **Q39** · _Single_
  - 🔖 A document analysis service processes legal filings averaging 80,000 tokens each.
  - ❓ Which optimization approach should you recommend?
  - ✅ **B)** Cache the filing as the prompt prefix for reuse across the 14 queries per case.

- [ ] **Q40** · _Multi — pick 2_
  - 🔖 You are designing a test strategy for a Claude-based pipeline that handles sensitive financial data.
  - ❓ Which two test types should be prioritized to cover both safety under attack and cross-component correctness?
  - ✅ **A)** Adversarial tests using prompt-injection and malformed-input cases.
  - ✅ **D)** Integration tests that verify end-to-end pipeline behavior across all components.

- [ ] **Q41** · _Multi — pick 2_
  - 🔖 The platform team at Trenova Systems, Inc.
  - ❓ Which two optimizations directly target both cost and latency simultaneously?
  - ✅ **A)** Enable prompt caching on the static system-prompt prefix to reduce billable input tokens on repeated calls.
  - ✅ **B)** Route straightforward query types to a smaller, faster Claude model and reserve the full model for complex cases.

- [ ] **Q42** · _Multi — pick 2_
  - 🔖 You are evaluating a Claude-based deployment for adherence to a specific regulation.
  - ❓ Which two steps must be completed BEFORE mapping deployment data flows to specific regulatory clauses?
  - ✅ **B)** Identify the applicability of the regulation based on data types, jurisdiction, and audience.
  - ✅ **E)** Inventory the vendor-provided compliance tooling and confirm which compliance affordances are in place.

- [ ] **Q43** · _Multi — pick 2_
  - 🔖 A research summarization assistant has been deployed for six months.
  - ❓ Which two Diligence-competency actions should you take?
  - ✅ **A)** Sample recent summaries to estimate the fabrication frequency across the population.
  - ✅ **C)** Review whether citation-grounding controls exist anywhere in the current generation pipeline.

- [ ] **Q44** · _Multi — pick 2_
  - 🔖 A security team is evaluating two proposed controls.
  - ❓ Which two risk categories are correctly matched to these controls?
  - ✅ **C)** Control A - data exfiltration via outbound tool calls
  - ✅ **E)** Control B - silent quality drift after a model-version upgrade

- [ ] **Q45** · _Multi — pick 2_
  - 🔖 You are selecting a model for a new production workload and must complete the upstream steps before testing candidate models empirically.
  - ❓ Which two steps must be completed BEFORE running a representative sample on a candidate model?
  - ✅ **C)** Choose a candidate model based on the requirements profile and known capabilities.
  - ✅ **D)** Define the quality bar, latency tolerance, and expected volume for the workload.

- [ ] **Q46** · _Single_
  - 🔖 You are preparing an operational runbook for a Claude-based service.
  - ❓ Which content is essential to include in the runbook?
  - ✅ **B)** Common alerts and their triage steps, escalation paths, rollback procedures, and references to the relevant dashboards and logs.

- [ ] **Q47** · _Single_
  - 🔖 You are designing a feedback session for a deployment in flight.
  - ❓ Which structure best supports productive stakeholder feedback?
  - ✅ **B)** Define a focused agenda, share the artifacts in advance, capture decisions and follow-ups in writing, and confirm action owners and dates.

- [ ] **Q48** · _Single_
  - 🔖 You are integrating AI-assisted tooling into the team's documentation workflow.
  - ❓ Which integration approach best fits this requirement?
  - ✅ **C)** Configure subagents that read the relevant code files via filesystem and code-search tools, generate the documentation, and emit changes through the team's normal review workflow.

- [ ] **Q49** · _Yes/No_
  - 🔖 You are reviewing a peer's end-to-end design for a Claude-based platform expected to scale to thousands of concurrent users.
  - ❓ For each statement, select Yes or No (correct verdict shown):
  - ✅ **YES** — Authentication and authorization run before retrieval so retrieval can filter by identity.
  - ✅ **YES** — An asynchronous queue absorbs bursty traffic between intake and the model invocation layer.
  - ❌ **NO** — "Tax computation is encoded directly in the system prompt rather than in code."
  - ❌ **NO** — "Conversation logs include unredacted government identifiers to maximize signal for tuning."

- [ ] **Q50** · _Single_
  - 🔖 You are presenting an architectural decision to a mixed audience that includes an executive sponsor and the engineering leads who will implement the decision.
  - ❓ Which presentation strategy best serves both audiences?
  - ✅ **B)** Lead with the decision, the business outcomes it serves, and the trade-offs accepted; follow with the technical rationale, alternatives, and implementation implications for the engineering audience.

- [ ] **Q51** · _Single_
  - 🔖 You are selecting a pattern for a compliance Q&A assistant that must answer policy questions with citations to the authoritative internal source set.
  - ❓ Which pattern is the best fit?
  - ✅ **A)** Augmented LLM with retrieval-augmented generation over the indexed authoritative corpus and citation rendering on each answer.

- [ ] **Q52** · _Single_
  - 🔖 You are a platform architect designing an internal Claude-based assistant that serves both finance analysts and external auditors.
  - ❓ Where should role-based access control be enforced in the pipeline?
  - ✅ **B)** At the retrieval layer, before any role-restricted content reaches the prompt-construction step or the model.

- [ ] **Q53** · _Single_
  - 🔖 You are designing a content moderation classifier that processes high volumes of usergenerated comments under a tight per-message latency budget using well-defined classification labels.
  - ❓ Which model selection best aligns with the workload?
  - ✅ **B)** Haiku, because its latency and cost profile align with high-volume classification workloads that require limited reasoning depth.

- [ ] **Q54** · _Multi — pick 2_
  - 🔖 A Claude architect is implementing safety controls for a customer-facing advice assistant that must never provide regulated investment recommendations.
  - ❓ Which two guardrail implementations most directly enforce this constraint?
  - ✅ **B)** Add an output classifier that detects and blocks responses containing regulated investment recommendation language.
  - ✅ **E)** Define explicit out-of-scope categories in the system prompt with fixed refusal phrasing for investment advice requests.

- [ ] **Q55** · _Single_
  - 🔖 You are responding to a stakeholder request that adds significant scope to a deployment already in flight.
  - ❓ Which response best aligns expectations while respecting the stakeholder's underlying need?
  - ✅ **C)** Acknowledge the request, describe the scope and timeline implications transparently, and propose options—defer it, descope something else, or extend the timeline—for the stakeholder to choose.

- [ ] **Q56** · _Single_
  - 🔖 You are assessing data-exfiltration risk in a Claude-based assistant that has tools for both internal-document retrieval and outbound HTTP calls.
  - ❓ Which scenario most directly indicates a data-exfiltration risk?
  - ✅ **C)** Adversarial content in a retrieved document instructs the model to call the outbound HTTP tool and send sensitive content to an attacker-controlled URL.

- [ ] **Q57** · _Multi — pick 2_
  - 🔖 You are building an ethics-review checklist for deployments supported by artificial intelligence.
  - ❓ Which two checks belong on the list?
  - ✅ **B)** Verify that outputs do not rely on generalizations about people that the underlying data does not support.
  - ✅ **C)** Confirm that high-impact decisions retain human accountability rather than being attributed to the model.

- [ ] **Q58** · _Multi — pick 2_
  - 🔖 You are listing characteristics of robust guardrail design for an enterprise deployment.
  - ❓ Which two characteristics belong on the list?
  - ✅ **B)** Per-role tool allow-lists enforced at the orchestration layer before any tool call executes.
  - ✅ **E)** Adversarial-input coverage in the evaluation set with regression tracking on guardrail performance.

- [ ] **Q59** · _Single_
  - 🔖 You are integrating human review into a high-volume classification pipeline where reviewing every output is infeasible.
  - ❓ Which sampling strategy best balances throughput with quality oversight?
  - ✅ **B)** Risk-stratified sampling that reviews all low-confidence and high-impact outputs and a smaller random sample of high-confidence routine outputs.

- [ ] **Q60** · _Single_
  - 🔖 A business sponsor has requested an AI solution to 'improve customer experience.' The sponsor cannot articulate which customer journey is failing, which metric reflects the failure, or which decisions the AI should support.
  - ❓ Which delegation-competency action should you take first?
  - ✅ **D)** Facilitate a structured discovery to define the failing decision and the target metric.

- [ ] **Q61** · _Multi — pick 2_
  - 🔖 A loan pre-qualification assistant shows 94 percent approval recommendations that match the human underwriter decision.
  - ❓ Which two Discernment-competency findings should you report?
  - ✅ **A)** Approval rate parity does not by itself assess error rate parity across protected groups.
  - ✅ **B)** Match with human underwriters does not establish freedom from underwriter-introduced bias.

- [ ] **Q62** · _Single_
  - 🔖 You are operating an interactive assistant whose dominant performance constraint is per-turn latency.
  - ❓ Which configuration adjustment most directly improves latency without disproportionately damaging quality?
  - ✅ **B)** Reduce retrieval depth to the top-k passages that historically cover the answer, and cache stable system-prompt content.

- [ ] **Q63** · _Multi — pick 2_
  - 🔖 You are building a feedback-and-alignment routine for a multi-stakeholder deployment.
  - ❓ Which two practices belong in the routine?
  - ✅ **D)** Set a regular cadence for revisiting expectations and assumptions as conditions evolve over time.
  - ✅ **E)** Reconcile divergent stakeholder positions explicitly rather than papering over them in the moment.

- [ ] **Q64** · _Multi — pick 2_
  - 🔖 An architect is reviewing a set of architecture documentation packages before handing off a Claude-based pipeline to an implementation team.
  - ❓ Which two characteristics indicate that a documentation package is sufficient to support implementation without ongoing architect involvement?
  - ✅ **A)** The document specifies integration contracts, configuration schemas, and expected input/output shapes for each component.
  - ✅ **B)** The document includes a decision log that records the rationale for key architectural choices and the alternatives rejected.

- [ ] **Q65** · _Single_
  - 🔖 You are reviewing a peer's draft system prompt that contains contradictory instructions: one section says never to speculate beyond the supplied source, while another says to confidently fill in any gaps.
  - ❓ Which response is most appropriate?
  - ✅ **B)** Remove or rewrite the gap-filling instruction so the prompt consistently constrains the model to source-supported content.

- [ ] **Q66** · _Single_
  - 🔖 You are comparing patterns for a batch document-classification job that follows fixed steps: extract metadata, classify, summarize, and persist.
  - ❓ Which pattern is the best fit and why?
  - ✅ **D)** A workflow pattern, because the steps are well-defined and predictable per-request token cost is preferred over flexibility.

- [ ] **Q67** · _Multi — pick 2_
  - 🔖 A managed agent deployment for claims triage has grown from 6 tools to 34 tools over 18 months as product teams added capabilities.
  - ❓ Which two findings should you present to justify capability decomposition before adding the router?
  - ✅ **A)** Tool descriptions overlap across multiple claim categories within the agent's tool set.
  - ✅ **C)** The 34 tools serve four distinct claim-workflow domains within the triage scope.

- [ ] **Q68** · _Single_
  - 🔖 A Claude architect needs to ensure that a security-hardening flag cannot be disabled by any individual engineer after it is set.
  - ❓ Which configuration scope correctly enforces this requirement?
  - ✅ **C)** Managed configuration applied centrally and marked as non-overridable.

- [ ] **Q69** · _Multi — pick 2_
  - 🔖 A Claude architect is auditing configuration scope assignments.
  - ❓ Which two statements correctly identify an appropriate use of user-scope configuration versus other scopes?
  - ✅ **A)** Persisting personal editor theme preferences that follow an engineer across projects.
  - ✅ **B)** Saving a preferred Claude response language that applies to all repositories the engineer uses.

- [ ] **Q70** · _Multi — pick 2_
  - 🔖 You are compiling factors that should drive the choice between Model Context Protocol (MCP), direct API integration, and agent-to-agent handoff.
  - ❓ Which two factors belong on the list?
  - ✅ **D)** Whether the integration must be portable across multiple AI clients in the ecosystem.
  - ✅ **E)** Whether the interaction is stateless and latency-sensitive or stateful and longer-running.

- [ ] **Q71** · _Single_
  - 🔖 You are selecting a protocol for a single low-latency stateless tool call from a Claude-based assistant to an internal pricing service that already exposes a stable HTTP API.
  - ❓ Which integration mechanism is the most appropriate?
  - ✅ **A)** A direct API call to the existing endpoint with the appropriate scoped credentials.

- [ ] **Q72** · _Single_
  - 🔖 A Claude architect observes that after a recent model-version upgrade, grounded responses began including claims not supported by the retrieved source documents.
  - ❓ Which mitigation is most directly targeted at this failure mode?
  - ✅ **A)** Constrain responses to source-supported content, require citations, and add a verification step.

- [ ] **Q73** · _Single_
  - 🔖 You are defining escalation criteria for ambiguous cases in an automated workflow.
  - ❓ Which set of criteria best supports consistent escalation?
  - ✅ **D)** A confidence score below a defined threshold, presence of high-impact decision categories, ambiguity flags raised by content classifiers, and the user's explicit request for review.

- [ ] **Q74** · _Single_
  - 🔖 After a prompt-template update, several previously passing test cases now produce unexpected outputs.
  - ❓ Which test type is specifically designed to detect this category of failure?
  - ✅ **C)** Regression tests scored against a stable reference set of known-good behavior.

- [ ] **Q75** · _Multi — pick 2_
  - 🔖 A Claude architect at a health services organization is defining evaluation metrics for a clinical-summary pipeline.
  - ❓ Which two metrics directly address these requirements?
  - ✅ **B)** Role-based access-control enforcement rate measured on a red-team dataset.
  - ✅ **D)** Per-query token cost measured against the defined cost ceiling.

- [ ] **Q76** · _Single_
  - 🔖 You are choosing the level of detail for an implementation guide.
  - ❓ Which guidance composition best serves them?
  - ✅ **A)** Component responsibilities, contracts between components, sequence diagrams of the dominant flows, configuration parameters with defaults, and operational runbooks.

- [ ] **Q77** · _Single_
  - 🔖 You are identifying the highest-impact optimization for a deployment whose token cost is dominated by a long, repeated system prompt and a large retrieved context per request.
  - ❓ Which optimization most directly targets the dominant cost driver?
  - ✅ **C)** Move the long, repeated system prompt into a cacheable prefix and trim retrieved context to the spans relevant to each query.

- [ ] **Q78** · _Single_
  - 🔖 You are defining transparency practices for a customer-facing assistant whose responses are materially shaped by AI.
  - ❓ Which transparency practice most directly supports responsible deployment?
  - ✅ **C)** Disclose AI involvement to end users in line with the organization's transparency policy and provide a documented path to reach a human when needed.

- [ ] **Q79** · _Multi — pick 2_
  - 🔖 An engineering organization is adopting Claude Code across 200 developers.
  - ❓ Which two Diligence-competency objections should you raise?
  - ✅ **A)** Removing review eliminates the verification mechanism required for AI-generated output across the workflow.
  - ✅ **E)** Line count is a poor proxy for the actual risk introduced by a code change.

- [ ] **Q80** · _Single_
  - 🔖 You are defining an SLA for a Claude-based assistant.
  - ❓ Which SLA definition is most operationally meaningful?
  - ✅ **B)** A measurable target with a defined metric, threshold, evaluation window, and consequence for breach—for example, 'p95 per-request latency under 800 ms over a 28-day window.'

- [ ] **Q81** · _Multi — pick 2_
  - 🔖 A Claude architect is designing a HIPAA-compliant pipeline that processes patient records.
  - ❓ Which two design decisions directly support HIPAA compliance requirements?
  - ✅ **C)** Enforcing role-based access controls so that PHI is retrievable only by authorized personnel.
  - ✅ **D)** Ensuring patient data is never included in training feedback loops sent to the model provider without a BAA in place.

- [ ] **Q82** · _Multi — pick 2_
  - 🔖 You are designing a human-in-the-loop validation workflow for a new Claude-based deployment and must complete the design steps before piloting the workflow with a representative subset of traffic.
  - ❓ Which two steps must be completed BEFORE piloting the workflow with a representative subset of traffic?
  - ✅ **A)** Define the sampling strategy and the escalation criteria at each oversight point in the pipeline.
  - ✅ **E)** Identify the decision points in the pipeline that require human oversight by impact and reversibility.

- [ ] **Q83** · _Multi — pick 2_
  - 🔖 You are compiling team-setup practices for a Claude Code rollout across an engineering organization.
  - ❓ Which two practices belong on the list?
  - ✅ **A)** Use project scope for team-shared Model Context Protocol (MCP) servers and permission rules under version control.
  - ✅ **B)** Apply managed configuration centrally for security-critical settings that must not be overridden by individual engineers.

- [ ] **Q84** · _Single_
  - 🔖 You are reviewing a customer-support agent's configuration.
  - ❓ Which categories should typically remain in the agent configuration?
  - ✅ **C)** Categories 1 and 2 only, because they map to defined tasks and the agent's regular hand-offs.

- [ ] **Q85** · _Single_
  - 🔖 You are documenting an architectural decision to support future audit and onboarding.
  - ❓ Which artifact is the strongest fit?
  - ✅ **C)** An Architecture Decision Record that states the context, the decision, the alternatives considered, the consequences, and the date and authors.

- [ ] **Q86** · _Single_
  - 🔖 During an architectural review, the security team identifies a risk that adversarial content injected into retrieved documents could manipulate the model's behavior.
  - ❓ Which mitigation most directly addresses this threat?
  - ✅ **A)** Treat all retrieved content as untrusted input and apply input classifiers with output validation.

- [ ] **Q87** · _Single_
  - 🔖 You are evaluating an evaluation set used to score a Claude-based hiring-support tool.
  - ❓ Which response is most appropriate?
  - ✅ **B)** Expand the evaluation set to cover the geographic regions and tenure bands the tool will serve, and rescore the system on the expanded set before broader release.

- [ ] **Q88** · _Single_
  - 🔖 You must present an architectural recommendation to deploy a Claude-based contract review assistant to a steering committee that includes the CFO, the general counsel, and the CIO.
  - ❓ How should you structure the recommendation document?
  - ✅ **D)** Lead with the architectural decision, then address each stakeholder's primary concerns directly.

- [ ] **Q89** · _Multi — pick 2_
  - 🔖 You are compiling a diagnostic toolkit for Claude Code operational issues.
  - ❓ Which two diagnostic actions belong in the toolkit?
  - ✅ **C)** Reproduce the issue with a minimal reproduction case that isolates one variable at a time.
  - ✅ **E)** List the configured Model Context Protocol (MCP) servers and inspect server status to identify connection failures.

- [ ] **Q90** · _Single_
  - 🔖 A Claude Architect is reviewing a post-deployment performance report for an AI-assisted legal-document summarization system.
  - ❓ Which analysis correctly attributes each observation to the appropriate business-value pillar?
  - ✅ **D)** Observation 1 indicates an efficiency gain; Observation 2 shows that productivity has not yet been realized; Observation 3 is a solution-cost issue; Observation 4 is an efficiency loss that partially offsets Observation 1.

- [ ] **Q91** · _Single_
  - 🔖 You are supporting an engineer whose newly added MCP server does not appear in their Claude Code session.
  - ❓ Which diagnostic step should be tried first?
  - ✅ **C)** Verify the MCP server is registered using the listing command, then reconnect the session if needed, since configuration changes typically require a restart to take effect.

- [ ] **Q92** · _Single_
  - 🔖 You are a solution architect designing a Claude-based assistant with access to 60 internal tools across multiple business domains.
  - ❓ Which design pattern best addresses this issue without sacrificing capability breadth?
  - ✅ **A)** Apply progressive tool discovery so a curated initial subset is exposed and additional tools are loaded on demand based on the task.

- [ ] **Q93** · _Multi — pick 2_
  - 🔖 The compliance team at a firm has approved a Claude Skill that generates client-facing investment summaries.
  - ❓ Which two guardrail responsibilities should remain at the application layer rather than the Skill?
  - ✅ **A)** Log every generated summary to the firm's compliance audit trail for retention.
  - ✅ **B)** Verify the requesting user is authorized to generate investment summaries at all.

- [ ] **Q94** · _Single_
  - 🔖 You are supporting an EU-based deployment with GDPR obligations.
  - ❓ Which combination of measures best supports the deployment's GDPR posture?
  - ✅ **A)** Enterprise-tier deployment with a signed Data Processing Addendum, defined data-retention configuration, redaction of personal data not needed for the task, and documented data-subject rights handling.

- [ ] **Q95** · _Multi — pick 2_
  - 🔖 You are reviewing instrumentation in a multi-agent system.
  - ❓ Which two findings constitute valid observability gaps in the instrumentation?
  - ✅ **D)** Model identity and version on each turn are not recorded with the turn artifacts.
  - ✅ **E)** Request-scoped correlation identifiers do not propagate across agent and tool calls.

- [ ] **Q96** · _Single_
  - 🔖 When communicating an architectural decision to a security and compliance reviewer, which content set is most aligned with that audience's primary concerns?
  - ❓ When communicating an architectural decision to a security and compliance reviewer, which content set is most aligned with that audience's primary concerns?
  - ✅ **C)** Threat model, control mappings, residual-risk acceptance criteria, and audit traceability.

- [ ] **Q97** · _Single_
  - 🔖 You are defining when to introduce a project subagent versus relying on Claude Code's general capabilities.
  - ❓ Which scenario most directly justifies a dedicated subagent?
  - ✅ **A)** The team has a recurring specialized task, such as database schema review, that requires a focused system prompt, narrow tool permissions, and a specific model selection across many sessions.

- [ ] **Q98** · _Single_
  - 🔖 You are identifying signals that a deployment should re-enter design rather than continue iterating in place.
  - ❓ Which signal most directly indicates the need for a new design cycle?
  - ✅ **D)** The system's current architecture cannot meet the new requirements without changes to component responsibilities or core contracts.

- [ ] **Q99** · _Multi — pick 2_
  - 🔖 You are rolling out monitoring for a Claude-based deployment and must complete the specification steps before instrumenting the deployment.
  - ❓ Which two steps must be completed BEFORE instrumenting the deployment to emit metrics and traces?
  - ✅ **A)** Define the metrics and the slices the deployment will monitor across normal and adversarial traffic.
  - ✅ **C)** Define the service-level objectives (SLOs) and the error budgets the deployment will be held to.

- [ ] **Q100** · _Multi — pick 2_
  - 🔖 You are integrating Claude Code into a team workflow and must complete the design and configuration steps before piloting the integrated workflow with a small group.
  - ❓ Which two steps must be completed BEFORE piloting the integrated workflow?
  - ✅ **B)** Identify the workflow steps where AI-assisted tooling adds value and where human authority must remain.
  - ✅ **E)** Configure the project-scope MCP servers, permissions, subagents, and persistent project context.

- [ ] **Q101** · _Single_
  - 🔖 You are preparing a HIPAA-eligible deployment for a healthcare customer.
  - ❓ Which configuration supports HIPAA compliance using Anthropic-offered tools?
  - ✅ **B)** Claude Enterprise with a signed Business Associate Agreement, Zero Data Retention enabled, and audit logging configured for compliance tracking.

- [ ] **Q102** · _Multi — pick 2_
  - 🔖 You are listing characteristics of strong architectural-decision communication.
  - ❓ Which two characteristics belong on the list?
  - ✅ **A)** Ownership and review cadence for revisiting the decision when conditions or assumptions change.
  - ✅ **D)** Alternatives considered along with the criteria that were used to evaluate each alternative.

- [ ] **Q103** · _Single_
  - 🔖 You are integrating Claude Code into a workflow that runs against a production database.
  - ❓ Which guardrail design most directly preserves safety on data-modifying operations?
  - ✅ **D)** Configure the database MCP server with a read-only credential by default, restrict the subagent's tool list to read-only operations, and require explicit human confirmation on any operation that would modify data.

- [ ] **Q104** · _Multi — pick 2_
  - 🔖 You are building an evaluation pipeline for a Claude-based deployment and must complete the specification steps before running the deployment against the dataset.
  - ❓ Which two steps must be completed BEFORE running the deployment against the evaluation dataset?
  - ✅ **B)** Curate and label the evaluation dataset to match the defined slices.
  - ✅ **D)** Define the metrics and slices the framework will report across representative, edge, and adversarial cases.

- [ ] **Q105** · _Multi — pick 2_
  - 🔖 You are rolling out a standardized Claude Code configuration to an engineering team and must complete the planning steps before piloting the configuration.
  - ❓ Which two steps must be completed BEFORE piloting the configuration with a small group of engineers?
  - ✅ **A)** Define the project-scope baseline covering Model Context Protocol (MCP) servers, permission rules, and subagents.
  - ✅ **D)** Identify the team workflows, security boundaries, and which decisions belong to managed configuration versus project scope.

- [ ] **Q106** · _Single_
  - 🔖 A healthcare organization is evaluating two Claude-powered AI architectures for a clinical documentation assistant.
  - ❓ Which evaluation approach correctly applies business value pillar analysis to this decision?
  - ✅ **C)** Eliminate Architecture X on SLA grounds, then evaluate Architecture Y against the efficiency and solution cost pillars by calculating annual cost difference and assessing whether the quality delta materially impacts clinical workflow productivity.

- [ ] **Q107** · _Single_
  - 🔖 You are explaining the precedence of Claude Code configuration scopes to the team.
  - ❓ Which precedence ordering, from highest to lowest, is correct?
  - ✅ **C)** Managed > command-line arguments > local > project > user

- [ ] **Q108** · _Multi — pick 2_
  - 🔖 A Claude architect is leading the discovery phase for a new AI-powered customer service solution.
  - ❓ Which two activities are characteristic of structured discovery and requirement gathering for a Claude-based deployment?
  - ✅ **A)** Facilitating stakeholder workshops to surface latency, accuracy, and compliance constraints before scoping begins.
  - ✅ **D)** Documenting explicit success criteria and failure thresholds that will gate production deployment.

- [ ] **Q109** · _Match_
  - 🔖 You are classifying token-management tactics by where each tactic applies in the request lifecycle: 'Input Preparation,' 'Prompt Construction,' or 'Output Handling.'
  - ❓ You are classifying token-management tactics by where each tactic applies in the request lifecycle: 'Input Preparation,' 'Prompt Construction,' or 'Output Handling.'
  - ✅ Persist the validated output for downstream consumption and audit → **Output Handling**
  - ✅ Order the prompt sections so cacheable content sits before per-request content → **Prompt Construction**
  - ✅ Summarize prior conversation history when full history is no longer needed → **Input Preparation**
  - ✅ Validate the model's structured output against the expected schema → **Output Handling**
  - ✅ Move stable repeated content into a cacheable prefix at the head of the prompt → **Prompt Construction**
  - ✅ Trim retrieved passages to spans relevant to the user's question → **Input Preparation**

- [ ] **Q110** · _Single_
  - 🔖 A customer support team has proposed delegating customer refund decisions to a Claude-driven workflow with no human review for refunds under 50 USD.
  - ❓ Which Delegation-competency principle should guide your response?
  - ✅ **B)** Delegation scope should reflect the type of risk involved, not the transaction size alone.

- [ ] **Q111** · _Single_
  - 🔖 You are identifying inefficiency in a Claude Code workflow where each engineer manually re-explains the project's conventions and architecture in every session.
  - ❓ Which adjustment most directly removes this inefficiency?
  - ✅ **B)** Capture the project's conventions and architecture in a project-scoped CLAUDE.md (or equivalent persistent project-context file) committed to the repository, so each session loads it automatically.

- [ ] **Q112** · _Multi — pick 2_
  - 🔖 The compliance team has authored a regulatory disclosure procedure that must be applied identically across customer service, sales, and onboarding workflows.
  - ❓ Which two design decisions should you include?
  - ✅ **A)** Package the procedure as a Claude Skill owned directly by the compliance team.
  - ✅ **E)** Reference the same Claude Skill from all three workflow integrations.

- [ ] **Q113** · _Multi — pick 2_
  - 🔖 You are compiling continuity practices that span the deployment lifecycle.
  - ❓ Which two practices belong on the list?
  - ✅ **B)** Carry the evaluation framework and reference set forward across iterations rather than rebuilding each time.
  - ✅ **D)** Capture lessons learned at the end of each phase and surface them as inputs to the next phase.
