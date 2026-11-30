# Research agenda and open collaboration roadmap
Version 1.0 — 30 November 2026

Route11 AI Labs is the non-profit-oriented applied AI research and engineering arm of Route11 Consulting, a German-based company. Founder: Abhishek Shrivastava (AI Research). The lab invites open collaboration from computer scientists, AI scientists, researchers, engineers and developers. No registered charitable status or secured funding is claimed.

## CausalLab (proposed)
| Topic | Research question | Engineering output / evaluation |
|---|---|---|
| CAI-01 | Can LLMs generalize causal inference to unseen graphs and renamed variables? | Synthetic benchmark; compare LLM-only, symbolic-only and hybrid methods; accuracy and abstention |
| CAI-02 | Can LLM priors improve statistical discovery without adding spurious edges? | Discovery adapters; structural Hamming distance and edge precision/recall |
| CAI-03 | Can counterfactual answers remain consistent across interventions? | SCM simulator; counterfactual error against known ground truth |
| CAI-04 | Can systems detect non-identifiability and hidden confounding? | Stress-test library; false certainty and interval coverage |
| CAI-05 | Do explicit causal models improve planning under distribution shift? | Synthetic agent testbed; regret and intervention success |
| CAI-06 | Can symbolic causal graphs constrain neural reasoning? | Graph reasoning interface; validity and generalization |

Prior work: [PyWhy/DoWhy](https://www.pywhy.org/dowhy/main/user_guide/intro.html), [Corr2Cause](https://mlanthology.org/iclr/2024/jin2024iclr-large/), [CausalBench+](https://causalbench.org/), [LLM causal discovery survey](https://ijcai.org/proceedings/2025/1186). Reuse compatible software and compare against existing benchmarks. Novelty is a hypothesis requiring literature review.

## VerifyLab (proposed)
| Topic | Research question | Engineering output / evaluation |
|---|---|---|
| VAI-01 | Can generated reasoning be checked by an independent proof kernel? | Lean adapter; proof acceptance and cost |
| VAI-02 | Can output properties be checked consistently across models? | Typed specification and Z3 checker interface; false acceptance/rejection |
| VAI-03 | Can generated specifications faithfully capture human requirements? | Specification mutation and ambiguity tests |
| VAI-04 | Can bounded agent traces satisfy temporal invariants? | Synthetic trace checker; violation detection and runtime |
| VAI-05 | How do neural verification methods scale under comparable bounds? | Adapter to existing neural verifiers; certified coverage, timeouts |
| VAI-06 | Can evidence-bearing outputs support reliable abstention? | Verified/rejected/unknown interface; coverage and risk curves |

Prior work: [Lean community](https://lean-lang.org/community/), [miniF2F-Dafny](https://proceedings.mlr.press/v306/baksys26a.html), [alpha-beta-CROWN](https://github.com/Verified-Intelligence/alpha-beta-CROWN). A proof establishes only a specified property under explicit assumptions; testing is not proof.

## First 90 days (proposed)
Days 1–30: literature maps, baseline reproduction, interfaces, synthetic datasets, public contributor tasks.
Days 31–60: minimal CPU-first Python frameworks, tests, documentation, comparative experiments.
Days 61–90: reproducible release candidates, independent review, technical reports and eligible grant proposals.
No industry-specific use cases, customer data or deployment at this stage. No results or novelty claims until supported.

## Funding and contributor support
Route11 Consulting intends to help promising collaborations identify grants, partnerships and sponsorship, prepare eligible proposals and administer funding where appropriate. Compensation, compute and research support depend on awarded funds, eligibility, written agreements and funder rules. No funding, employment or authorship is guaranteed. Disclose conflicts and agree on IP, attribution and budgets before funded work. Existing open-source rights remain intact.

## Community
Start with public GitHub issues, research proposals, collaboration requests and voluntary technical sessions. Invite relevant open-source maintainers, paper authors, early-career researchers and engineers with a concrete task, not generic recruitment. Seek permission before promoting in external communities. Potential channels: [CLeaR](https://www.cclear.cc/), [PyWhy](https://www.pywhy.org/), [Lean](https://lean-lang.org/community/), [EURAXESS](https://euraxess.ec.europa.eu/partnering). No affiliation or endorsement implied.

## Funding leads to assess
[Horizon Europe Cluster 4](https://research-and-innovation.ec.europa.eu/funding/funding-opportunities/funding-programmes-and-open-calls/horizon-europe/cluster-4-digital-industry-and-space_en), [ZIM cooperation projects](https://www.zim.de/ZIM/Redaktion/DE/Dossiers/kooperationsprojekte.html), [NGI calls](https://ngi.eu/opencalls). Check each call's scope, applicant legal status, consortium, deadlines and eligible costs. Current NLnet calls may restrict AI-related proposals; do not assume eligibility.
