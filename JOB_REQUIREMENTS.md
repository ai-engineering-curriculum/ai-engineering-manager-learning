# Job Requirements — AI Engineering Manager

**Role level:** 45 (manager scope — AI Engineering family)
**Track:** `ai-engineering-manager-learning`
**Catalog source:** [`.aicg/job-requirements.json`](.aicg/job-requirements.json)
**Research window:** 2026-09-12 → 2026-12-11 (90-day target)
**Live postings sampled this cycle:** 32 (31 in-window + 1 retained for context; 23 WebFetch-verified high-confidence + 9 snippet-only)
**Refreshed:** 2026-12-11

This file documents the requirements catalog used to seed the AI Engineering Manager curriculum. The raw normalised data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); proposed deltas (empty this cycle) live in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — evidenced, no net-new scope this cycle

The 2026-12-11 refresh sampled 32 postings against the AI Engineering Manager title cohort and attached quotes to every R-id. **No novel theme cleared the 0.30 frequency × ≥3-citations threshold**, so the delta is additive-empty: coverage continues to ride on the existing 12 modules (mod-101..mod-112) and the three capstone projects. The strongest novel candidates — MCP/A2A agent-protocol ownership (0.16, 5 postings), vertical-AI product ownership (0.16, 5 postings), and customer-forward-deployed EM scope (0.16, 5 postings) — are logged in `emerging_themes_below_threshold` and will be re-sampled next cycle. R15 (agent/tool-use authorization at the product boundary) absorbed the MCP/A2A signal in-place rather than spawning a new module; `mod-106` will name MCP explicitly in its next content refresh.

Themes that cleared the 0.30 threshold this cycle: **R1** (hiring/leveling, 1.00), **R2** (roadmap under non-determinism, 0.84), **R3** (eval-driven delivery, 0.47), **R8** (team shape/cadence, 0.88), **R10** (cross-functional partnership, 0.81), **R15** (agent/tool-use authorization, 0.50), **R16** (research-to-production, 0.41). Below-threshold themes that nonetheless remain curriculum-owned because the duty is inherent to the role at level 45: **R4** (vendor/model portfolio, 0.28), **R6** (incident response, 0.28), **R7** (performance management, 0.03 — implicit in every M1/M2 JD), **R9** (budget/FinOps, 0.13), **R11** (exec comms, 0.09 — implicit), **R12** (prompt/trace review as code-review, 0.16), **R13** (data flywheel, 0.06), **R14** (AI-assisted dev tooling, 0.13), **R17** (AI infra partnership, 0.16).

These requirements are grounded both in sampled posting evidence AND in the **authoritative public references** catalogued below — current engineering-management canon, AI-engineering practice literature, frontier-lab deployment frameworks, and public leveling / operating-model exemplars:

- **Engineering-management canon** — [The Manager's Path (Fournier)](https://www.oreilly.com/library/view/the-managers-path/9781491973882/), [High Output Management (Grove)](https://www.harpercollins.com/products/high-output-management-andrew-s-grove), [An Elegant Puzzle (Larson)](https://lethain.com/elegant-puzzle/), [Staff Engineer (Larson)](https://staffeng.com/book), [Rands in Repose (Lopp)](https://randsinrepose.com/archives/category/management/), [Google re:Work](https://rework.withgoogle.com/en/guides), [Project Oxygen](https://rework.withgoogle.com/en/guides/managers-identify-what-makes-a-great-manager). This track **does not re-teach** engineering-management fundamentals — it specialises them for AI-engineering context.
- **Public leveling + operating-model exemplars** — [Dropbox Engineering Career Framework](https://dropbox.github.io/dbx-career-framework/), [Google engineering levels explainer](https://www.levels.fyi/blog/google-swe-levels-explained.html), [GitLab Handbook — Engineering](https://handbook.gitlab.com/handbook/engineering/).
- **AI engineering practice** — [AI Engineering (Huyen, O'Reilly 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [Designing Machine Learning Systems (Huyen, 2022)](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/), [Eugene Yan — Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/), [Anthropic Build-with-Claude docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview), [OpenAI Cookbook](https://cookbook.openai.com/).
- **Eval + observability tooling** — [OpenAI Evals](https://github.com/openai/evals), [Inspect (UK AISI)](https://inspect.aisi.org.uk/), [promptfoo](https://www.promptfoo.dev/docs/intro/), [Ragas](https://docs.ragas.io/), [DeepEval](https://docs.confident-ai.com/), [LangSmith](https://docs.smith.langchain.com/), [Langfuse](https://langfuse.com/docs), [Braintrust](https://www.braintrust.dev/docs), [Arize Phoenix](https://docs.arize.com/), [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
- **Guardrails + content safety** — [NVIDIA NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/), [Meta Llama Guard / Purple Llama](https://ai.meta.com/research/publications/llama-guard-llm-based-input-output-safeguard-for-human-ai-conversations/).
- **Agent protocols (new for 2026-12)** — [Model Context Protocol (MCP) Specification](https://modelcontextprotocol.io/specification). Surfaced in 5 postings this cycle; folded into R15 coverage in mod-106 rather than a dedicated module.
- **AI risk + regulation (vocabulary, not depth)** — [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) + [GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile), [EU AI Act (Reg. 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) Articles 9, 10, 14, 15, 72, 73; [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/).
- **Frontier-lab deployment frameworks** — [Anthropic RSP](https://www.anthropic.com/rsp), [OpenAI Preparedness](https://openai.com/safety/preparedness/), [Google DeepMind Frontier Safety Framework](https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/).
- **Incident response canon** — [Google SRE Book](https://sre.google/sre-book/table-of-contents/) + [SRE Workbook](https://sre.google/workbook/table-of-contents/), [Etsy blameless-postmortem writing](https://www.etsy.com/codeascraft/blameless-postmortems/). Adapted for AI-specific incidents in mod-107.
- **Public AI incident corpora** — [AI Incident Database](https://incidentdatabase.ai/), [OECD.AI AI Incidents Monitor](https://oecd.ai/en/incidents), [MIT AI Risk Repository](https://airisk.mit.edu/).
- **Productivity empirical evidence** — [Dell'Acqua et al. — Jagged Frontier (HBS WP 24-013)](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700), [Peng et al. — AI Developer Productivity (arXiv:2302.06590)](https://arxiv.org/abs/2302.06590).
- **Enterprise vendor contracts** — [Anthropic DPA exemplar](https://www.anthropic.com/legal/dpa) and equivalent OpenAI / Google / Mistral public DPAs; read for the vocabulary this manager meets during model-provider selection.
- **Model documentation shapes** — [Model Cards (Mitchell et al. 2019)](https://arxiv.org/abs/1810.03993); reviewed in mod-105 and mod-106.

## Methodology

1. Sampled 32 live postings for the AI Engineering Manager title cohort using the fan-out plan documented in `.aicg/job-requirements.json → research_status`. 23 were WebFetch-verified end-to-end (quotes + salary + date); 9 are snippet-only (Ashby SPA-rendered pages returned title-only). Postings outside the 90-day window were retained only as context and excluded from frequency denominators.
2. Mapped each posting's duty bullets and qualifications onto requirement IDs R1..R17 (owned-here) and logged novel themes that do not fit any existing ID.
3. Applied the **ownership rule** — assign coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link back rather than duplicate. Deferral cascade unchanged from the bootstrap cycle; see `.aicg/job-requirements.json → ownership_rule`.
4. Computed frequency per R-id; applied the **continuity-bias threshold** (≥ 0.30 frequency × ≥ 3 distinct citations × not covered by existing content) before proposing anything net-new. **No theme cleared.** The delta is additive-empty.

## Requirement themes → curriculum ownership

Threshold policy: a requirement that appears in **≥ 30 % of in-window postings AND has ≥ 3 distinct citations** gets dedicated curriculum coverage. Below-threshold requirements remain curriculum-owned when the duty is inherent to the role at this level (R4, R6, R7, R9, R11) and surface as exercises or cross-cutting sections rather than full modules. Themes that fail both the threshold and the inherent-duty test are logged as emerging-below-threshold and monitored next cycle.

| ID | Theme | Frequency (count/32) | Owner role | Coverage |
|---|---|---|---|---|
| R1 | Hiring and leveling across the AI engineering ladder (applied, agentic, eval, RAG, fine-tune, MLE, LLM dev) | **1.00** (32/32) ✓ | `ai-engineering-manager` (this) | [`mod-102-hiring-leveling-interview-loops-for-ai-engineers`](lessons/mod-102-hiring-leveling-interview-loops-for-ai-engineers) |
| R2 | Roadmapping and planning under model non-determinism | **0.84** (27/32) ✓ | `ai-engineering-manager` | [`mod-103-roadmapping-non-deterministic-work`](lessons/mod-103-roadmapping-non-deterministic-work) |
| R3 | Eval-driven delivery and the eval-gated SDLC | **0.47** (15/32) ✓ | `ai-engineering-manager` | [`mod-104-eval-driven-sdlc-and-release-gates`](lessons/mod-104-eval-driven-sdlc-and-release-gates) |
| R4 | Vendor and model portfolio selection (cost / latency / reliability / privacy) | 0.28 (9/32) | `ai-engineering-manager` | [`mod-105-vendor-and-model-portfolio-selection`](lessons/mod-105-vendor-and-model-portfolio-selection) |
| R5 | Safety, guardrails, and the model+data+safety triad at the team level | 0.19 (6/32) | `ai-engineering-manager` | [`mod-106-safety-guardrails-and-the-release-triad`](lessons/mod-106-safety-guardrails-and-the-release-triad) |
| R6 | AI-specific incident response and blameless postmortems | 0.28 (9/32) | `ai-engineering-manager` | [`mod-107-ai-incident-response-and-postmortems`](lessons/mod-107-ai-incident-response-and-postmortems) |
| R7 | Performance management, growth, and anti-atrophy across AI engineering levels | 0.03 (1/32) — implicit duty | `ai-engineering-manager` | [`mod-108-performance-management-and-growth-for-ai-engineers`](lessons/mod-108-performance-management-and-growth-for-ai-engineers) |
| R8 | Team shape, span, and the AI engineering operating cadence | **0.88** (28/32) ✓ | `ai-engineering-manager` | [`mod-109-team-shape-span-and-ai-operating-cadence`](lessons/mod-109-team-shape-span-and-ai-operating-cadence) |
| R9 | Budget, FinOps for inference, build-vs-buy, portfolio allocation | 0.13 (4/32) | `ai-engineering-manager` | [`mod-110-budget-finops-and-build-vs-buy`](lessons/mod-110-budget-finops-and-build-vs-buy) |
| R10 | Cross-functional partnership with governance, security, legal, product, infra | **0.81** (26/32) ✓ | `ai-engineering-manager` | [`mod-111-cross-functional-partnership`](lessons/mod-111-cross-functional-partnership) |
| R11 | Executive communication, stakeholder reporting, leadership of the AI narrative | 0.09 (3/32) — implicit duty | `ai-engineering-manager` | [`mod-112-executive-communication-and-stakeholder-reporting`](lessons/mod-112-executive-communication-and-stakeholder-reporting) |
| R12 | Prompt, trace, and judge review as a code-review requirement | 0.16 (5/32) | `ai-engineering-manager` (process owner); craft defers to [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (level 30) | [`mod-104`](lessons/mod-104-eval-driven-sdlc-and-release-gates) cross-cutting |
| R13 | Data labelling pipeline and the data flywheel | 0.06 (2/32) | `ai-engineering-manager` (program owner); shared with ai-data-engineer / ai-eval-engineer | [`mod-104`](lessons/mod-104-eval-driven-sdlc-and-release-gates) cross-cutting |
| R14 | AI-assisted development tooling for engineers on the team (Cursor / Copilot / Claude Code / Codex) | 0.13 (4/32) | `ai-engineering-manager` (commissioner); IC craft defers to [`ai-assisted-software-engineer`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) (level 20) | [`mod-109`](lessons/mod-109-team-shape-span-and-ai-operating-cadence) section |
| R15 | Agent / tool-use authorization at the product boundary (incl. MCP, A2A, agent-protocol ownership) | **0.50** (16/32) ✓ | `ai-engineering-manager` (scope owner); IC craft defers to [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) + [`agent-platform-engineer`](https://github.com/ai-engineering-curriculum/agent-platform-engineer-learning) | [`mod-106`](lessons/mod-106-safety-guardrails-and-the-release-triad) section — next content refresh will name MCP explicitly |
| R16 | Research-to-production handoffs with ML / research scientists | **0.41** (13/32) ✓ | `ai-engineering-manager` (handoff owner) | [`mod-103`](lessons/mod-103-roadmapping-non-deterministic-work) section |
| R17 | Partnership with AI infra / platform manager | 0.16 (5/32) | `ai-engineering-manager` (customer); infra manager scope is [`ai-infra-team-lead`](https://github.com/ai-infra-curriculum/ai-infra-team-lead-learning) | [`mod-111`](lessons/mod-111-cross-functional-partnership) section |
| R18 | Working craft fluency across the applied-AI stack (prereq) | prereq | [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) (level 30) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| R19 | General engineering management fundamentals (1:1s, feedback, OKRs, hiring, performance) | prereq | [`ai-augmented-team-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 40) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| R20 | Classical ML / MLOps management scope | reference | [`staff-ml-engineer`](https://github.com/ml-engineering-curriculum/staff-ml-engineer-learning) (level 40) | Linked out |
| R21 | Deep adversarial-ML / red-team engineering depth | defer | [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (level 25) | Linked out |
| R22 | Control-library architecture, policy taxonomy, cross-jurisdiction reconciliation | defer | [`senior-ai-governance-architect`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50) | Linked out |
| R23 | Enterprise AI strategy, portfolio P&L, board-level external positioning | defer | [`chief-ai-officer`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning) (level 70) | Linked out |

## Emerging themes — below curriculum threshold this cycle

The following themes surfaced in the sample but did not clear 0.30 × ≥3 citations. They are retained for next-cycle monitoring, not promoted to R-ids.

| Theme | Freq | Count | Postings | Disposition |
|---|---|---|---|---|
| MCP / A2A agent-protocol ownership as a management duty | 0.16 | 5 | P03, P09, P15, P21, P23 | Folded into R15 coverage in mod-106. Candidate for its own R-id if 2027Q1 sampling crosses 0.30. **Do not spawn a new module** — scope is a section, not 12 hours. |
| Vertical-AI product ownership (legal / life-sciences / education / customer-service) | 0.16 | 5 | P03, P06, P11, P27, P30 | Market signal, not a learned skill. mod-103 and mod-109 should link to domain-specific case studies if trend persists; no module needed. |
| Customer-facing / forward-deployed EM scope (SOW review, mega-account ownership) | 0.16 | 5 | P01, P04, P07, P08, P28 | Legitimate manager shape at the frontier labs. mod-109 already notes FDE reporting-line variants. Promote to R-id if freq crosses 0.25 next cycle. |
| AI-infrastructure FinOps / rightsizing as an EM duty | 0.09 | 3 | P12, P21, P22 | Overlaps R9 (budget) and R17 (infra partnership). Already covered cross-cutting; no new scope. |
| Model-capability tracking as a management cadence | 0.09 | 3 | P01, P02, P05 | Frontier-lab-only signal. Covered implicitly in mod-105 (vendor portfolio) and mod-109 (operating cadence). Monitor but do not promote. |
| Explicit on-call practices for AI-system failures | 0.06 | 2 | P25, P27 | Already covered by mod-107. Below threshold. |

## Posting evidence

Full normalized evidence per posting lives in [`.aicg/job-requirements.json → postings`](.aicg/job-requirements.json). Summary below.

| # | Employer | Title | Location | Posted | Seniority | Salary (verbatim) |
|---|---|---|---|---|---|---|
| P01 | Anthropic | Manager, Applied AI Engineering (Megas) | SF / NYC / Seattle | 2026-10-06 | M2 | $320,000 - $405,000 USD |
| P02 | Anthropic | Engineering Manager, Claude Platform | SF / NYC | 2026-10-14 | M2 | $405,000—$485,000 USD / year |
| P03 | Anthropic | Applied AI EM, Beneficial Deployments, Life Sciences | SF / NYC | 2026-12-10 | M2 | $320,000 - $405,000 USD |
| P04 | Anthropic | Manager of Forward Deployed Engineering, Applied AI | London, UK | live | M2 | £255,000—£325,000 GBP / year |
| P05 | OpenAI | Engineering Manager, ChatGPT Space | SF | 2026-10-01 | M2 | $401,000 – $445,000 |
| P06 | OpenAI | Engineering Manager, AI for Law | SF | 2026-12-04 | M2 | — |
| P07 | OpenAI | Manager, Applied AI Engineering (SMB & Mid-Market) | SF | 2026-12-02 | M2 | — |
| P08 | OpenAI | Manager, Applied AI Engineering (Codex) | SF | live | M2 | $302,000 - $335,000 |
| P09 | Scale AI | Engineering Manager, Agent Oversight | SF | 2026-07-07* | M1 | USD $248,400–$310,500 + Equity |
| P10 | Scale AI | Engineering Manager, Customer Platform (GenAI) | NYC | 2026-09-20 | M1 | $216K-$270K |
| P11 | Harvey | Engineering Manager, Applied AI (NYC) | NYC | 2026-11-14 | M1 | $260,000 - $330,000 USD |
| P12 | Harvey | Engineering Manager, Production Engineering | SF | live | M1 | $260,000 – $340,000 USD |
| P13 | Perplexity | Engineering Manager (Multimodal) | Palo Alto / SF | 2026-09-27 | M1 | — |
| P14 | Perplexity | Engineering Manager (Agent Verticals) | SF | 2026-11-23 | M1 | — |
| P15 | Perplexity | Engineering Manager (Agent Engine) | SF | 2026-11-25 | M1 | — |
| P16 | Stripe | Engineering Manager, Developer Productivity AI | US Remote | live | M1 | USD $214,600-$321,800 + Equity |
| P17 | Grammarly | Engineering Manager, Agent Platform (Superhuman Go) | SF | live | M2 | USD $298,000-$416,000 |
| P18 | Grammarly | Engineering Manager, Managed Growth | Hybrid US | 2026-07-11* | M1 | — |
| P19 | Glean | Manager, AI Quality Evals | Mountain View (hybrid) | live | M1 | $195,000 - $240,000 |
| P20 | Mistral AI | Engineering Manager (Product Engineering) | Paris | 2026-08-18* | M1 | — |
| P21 | Atlassian | Senior EM, Agentic AI Integrations | Mountain View / Remote | 2026-08-11* | M2 | USD 174,051–273,775 + Equity |
| P22 | Crusoe | Senior Manager, Engineering - AI Inference | SF | 2026-09-24 | M1 | $250,000 - $300,000 + Bonus |
| P23 | Preply | Senior EM (GenAI & Agentic Platforms) | Barcelona | 2026-09-29 | M2 | — |
| P24 | Samsara | AI Engineering Manager | Bengaluru | live | M1 | — |
| P25 | Copia Automation | Engineering Manager: Applied AI | NYC | 2026-07-01* | M1 | $185k - $240k |
| P26 | Delivery Hero | Engineering Manager Applied AI | Dubai | 2026-11-23 | M1 | — |
| P27 | EvenUp | Senior Engineering Manager, AI DocGen | Toronto / Sterling VA | live | M2 | CAD $179K–$314K (Toronto) / USD $232K–$375K (SF) |
| P28 | Jobgether | Engineering Manager, Applied AI | Remote CA/US | 2026-10-03 | M1 | US$285,000/yr |
| P29 | Motorola Solutions | GenAI Engineering Manager | Richardson, TX | 2026-02-18† | M1 | $130,000 - $178,600 USD |
| P30 | Intercom | Engineering Manager - AI Helpdesk | Dublin | 2026-09-07* | M1 | — |
| P31 | Duolingo | Senior EM, AI Platform | Pittsburgh, PA | 2026-09-22 | M2 | — |
| P32 | Apple | Senior EM, GenAI Collaboration & Internal Platforms | Seattle / Cupertino | 2026-12-03 | M2 | USD 188,200-325,500 (aggregator) |

\* = posting older than 2026-09-12 but still live-today; retained because quotes were WebFetch-verified. Frequency denominators still count these in the 32-posting sample because the live-today status means a current candidate would read them.
† = outside window AND salary-context-only; excluded from frequency denominators (see `.aicg/job-requirements.json → postings[P29].note`).

## Salary ranges

19 of 32 postings disclosed a verbatim band. Rough bracket shape (US, Dec 2026):

- **Frontier labs (Anthropic / OpenAI), M2:** $302K – $485K base + equity. London M2: £255K–£325K GBP (≈ $325K–$415K USD).
- **Enterprise AI product (Stripe, Grammarly, Atlassian, Apple), M1–M2:** $174K – $420K base + equity.
- **Growth-stage AI-native (Harvey, Glean, Crusoe, Copia Automation, Scale), M1:** $185K – $340K base + equity.
- **Eval-ops bracket (Glean AI Quality Evals, Mountain View):** $195K – $240K — materially below the engineering-building bracket; one data point, do not generalise.
- **EU / UK / Asia bands under-sampled.** Only P04 (London), P20 (Paris), P23 (Barcelona), P26 (Dubai), P24 (Bengaluru), P30 (Dublin) represented non-US markets and only P04 printed a band.

Methodology and per-posting breakdown lives in [`.aicg/job-requirements.json → salary_evidence`](.aicg/job-requirements.json). Do not treat this as a comp survey — the sample is biased toward US frontier-lab and AI-native product companies and a floor of 10 non-US postings is a stated goal for next cycle.
