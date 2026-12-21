# Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration

<div align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="http://makeapullrequest.com"><img src="https://img.shields.io/badge/PRs-welcome-green.svg" alt="PRs welcome"></a>
  <a href="https://arxiv.org/abs/2612.11426"><img src="https://img.shields.io/badge/Paper-arXiv%3A2612.11426-b31b1b?logo=arxiv&style=flat-square" alt="arXiv:2612.11426"></a>
  <a href="https://github.com/DEEP-JLU/Awesome-Multi-Agent-Collaboration"><img src="https://img.shields.io/github/stars/DEEP-JLU/Awesome-Multi-Agent-Collaboration?style=flat" alt="GitHub stars"></a>
</div>

A curated collection of papers, benchmarks, datasets, and applications on **multi-agent collaboration and collaborative intelligence**. This repository will be continuously updated. The collection follows the survey's progression from **Collaborative Organization**, through **Runtime Coordination**, to **System Evolution**, and further covers trustworthy collaboration, evaluation, and real-world applications.

🤗 **Contributions are welcome.** If you find a missing paper or a relevant new resource, please open an issue or submit a pull request.

**📃 Please [cite our paper](#citation)** if you find this survey or repository helpful.

---

## News

- **[2026-12]** We release *[Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426)* on arXiv.

## Overview

Large Language Model (LLM)-based agents face persistent limitations on complex, long-horizon tasks, including bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-level capability to solve complex tasks via specialized roles, parallel exploration, and cross-verification. However, achieving effective collaboration requires careful organizational design and runtime coordination to mitigate communication overhead, state inconsistency, and cascading error propagation.

<div align="center">
  <img width="100%" src="images/overview.png" alt="Overview of collaborative intelligence across organization, runtime coordination, and system evolution">
  <p><em>Collaborative intelligence across organization, execution, evolution, challenges, evaluation, and applications.</em></p>
</div>

## Table of Contents

- [Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](#towards-collaborative-intelligence-a-roadmap-of-multi-agent-collaboration)
  - [News](#news)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Related Survey Papers](#related-survey-papers)
  - [Research Papers](#research-papers)
    - [Organizing Multi-Agent Collaboration: Architectures, Patterns, and Interaction Modes](#organizing-multi-agent-collaboration-architectures-patterns-and-interaction-modes)
      - [System Architecture](#system-architecture)
        - [Centralized Architecture](#centralized-architecture)
        - [Decentralized Architecture](#decentralized-architecture)
        - [Hierarchical Architecture](#hierarchical-architecture)
        - [Shared-Blackboard](#shared-blackboard)
        - [Hybrid Architecture](#hybrid-architecture)
      - [Collaborative Pattern](#collaborative-pattern)
        - [Collective Reasoning](#collective-reasoning)
          - [Independent Voting](#independent-voting)
          - [Debate and Revision](#debate-and-revision)
          - [Evidence Pooling](#evidence-pooling)
        - [Decomposed Task Solving](#decomposed-task-solving)
          - [Dependency Modeling](#dependency-modeling)
          - [Task Routing](#task-routing)
          - [Task Execution](#task-execution)
      - [Interaction Mode](#interaction-mode)
        - [Cooperation](#cooperation)
        - [Competition](#competition)
        - [Coopetition](#coopetition)
    - [From Organization to Execution: Runtime Coordination in Multi-Agent Systems](#from-organization-to-execution-runtime-coordination-in-multi-agent-systems)
      - [Collaborative Organization Selection](#collaborative-organization-selection)
        - [Architecture Selection](#architecture-selection)
        - [Collaborative Pattern Selection](#collaborative-pattern-selection)
        - [Interaction Mode Selection](#interaction-mode-selection)
      - [Communication](#communication)
        - [Information Representation](#information-representation)
        - [Communication Protocols](#communication-protocols)
      - [State Management](#state-management)
        - [Monitoring State](#monitoring-state)
        - [Error Diagnosis](#error-diagnosis)
        - [Failure Recovery](#failure-recovery)
    - [From Execution to Evolution: Feedback-Driven Improvement in Multi-Agent Systems](#from-execution-to-evolution-feedback-driven-improvement-in-multi-agent-systems)
      - [Evolution of Individual Agents](#evolution-of-individual-agents)
        - [Model Parameters](#model-parameters)
        - [Agent Harness](#agent-harness)
      - [Evolution of Collaborative System](#evolution-of-collaborative-system)
        - [Role Evolution](#role-evolution)
        - [Interaction Mode Evolution](#interaction-mode-evolution)
        - [Architecture Evolution](#architecture-evolution)
        - [Agent Scaling](#agent-scaling)
      - [Evolution of Improvement Policy](#evolution-of-improvement-policy)
  - [Benchmarks, Datasets, and Evaluation](#benchmarks-datasets-and-evaluation)
    - [Traditional Multi-Agent Systems](#traditional-multi-agent-systems)
    - [Multi-Agent Collaboration](#multi-agent-collaboration)
    - [Multi-Agent Communication](#multi-agent-communication)
    - [Multi-Agent Evolution](#multi-agent-evolution)
  - [Applications of Multi-Agent Collaboration](#applications-of-multi-agent-collaboration)
    - [Software Engineering and IT Operations](#software-engineering-and-it-operations)
    - [Scientific Discovery and Laboratory Automation](#scientific-discovery-and-laboratory-automation)
    - [Healthcare and Clinical Support](#healthcare-and-clinical-support)
    - [Enterprise Workflows and Digital Organizations](#enterprise-workflows-and-digital-organizations)
    - [General-Purpose Digital Agents and Personal Automation](#general-purpose-digital-agents-and-personal-automation)
    - [Social and Economic Simulation](#social-and-economic-simulation)
  - [Citation](#citation)
  - [Acknowledgments](#acknowledgments)

## Related Survey Papers

- (arXiv 2025) Multi-Agent Collaboration Mechanisms: A Survey of LLMs [[Paper]](https://arxiv.org/abs/2501.06322)
- (arXiv 2026) Graph Engineering in the Era of LLM Agents: From Individual Intelligence to System Intelligence [[Paper]](https://arxiv.org/abs/2608.21156)
- (IJCAI 2024) Large Language Model Based Multi-Agents: A Survey of Progress and Challenges [[Paper]](https://www.ijcai.org/proceedings/2024/890)
- (Frontiers of Computer Science 2024) A Survey on Large Language Model Based Autonomous Agents [[Paper]](https://arxiv.org/abs/2308.11432)
- (Science China Information Sciences 2025) The Rise and Potential of Large Language Model Based Agents: A Survey [[Paper]](https://link.springer.com/article/10.1007/s11432-024-4222-0)
- (Vicinagearth 2024) A Survey on LLM-Based Multi-Agent Systems: Workflow, Infrastructure, and Challenges [[Paper]](https://link.springer.com/article/10.1007/s44336-024-00009-2)
- (Frontiers of Computer Science 2026) Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2502.14321)
- (arXiv 2026) Beyond Individual Intelligence: Surveying Collaboration, Failure Attribution, and Self-Evolution in LLM-Based Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2605.14892)
- (Frontiers of Computer Science 2027) LLM-Enabled Multi-Agent Social Interaction, Collaboration and Competition: A Survey [[Paper]](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51881-8)

## Research Papers

<div align="center">
  <img width="100%" src="images/preliminaries.png" alt="Survey diagram for Preliminaries: Individual, Multi-Agent, and Collaborative Intelligence">
</div>

### Organizing Multi-Agent Collaboration: Architectures, Patterns, and Interaction Modes

<div align="center">
  <img width="100%" src="images/organizing-collaboration.png" alt="Taxonomy of multi-agent system architectures, collaborative patterns, and interaction modes">
  <p><em>Collaborative organization through architectures, patterns, and interaction modes.</em></p>
</div>

#### System Architecture

##### Centralized Architecture

- (GitHub 2026) **LangGraph** — LangGraph: Low-Level Orchestration for Stateful Agents [[Code]](https://github.com/langchain-ai/langgraph)
- (COLM 2024) **AutoGen** — AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation [[Paper]](https://proceedings.colm.cc/paper_files/paper/2024/hash/e01519b47118e2f51aa643151350c905-Abstract-Conference.html)
- (Microsoft Research 2024) **Magentic-One** — Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks [[Paper]](https://www.microsoft.com/en-us/research/publication/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/)
- (OpenAI Engineering 2026) **Symphony** — An Open-Source Spec for Codex Orchestration [[Paper]](https://openai.com/index/open-source-codex-orchestration-symphony/)
- (Anthropic 2025) **Multi-Agent Research System** — How We Built Our Multi-Agent Research System [[Paper]](https://www.anthropic.com/research/multi-agent-research-system)
- (ICLR 2026) **CoAct-1** — CoAct-1: Computer-Using Multi-Agent System with Coding Actions [[Paper]](https://arxiv.org/abs/2508.03923)
- (ICML 2026) **AOrchestra** — AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration [[Paper]](https://proceedings.mlr.press/v306/ruan26e.html)
- (ICML 2025) **AutoML-Agent** — AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML [[Paper]](https://proceedings.mlr.press/v267/trirat25a.html)

##### Decentralized Architecture

- (AAAI 2026) **DAWN** — DAWN: Distributed LLM Multi-Agent Workflow Synthesis [[Paper]](https://doi.org/10.1609/aaai.v40i31.39812)
- (arXiv 2025) **SOAN** — Self-Organizing Agent Network for LLM-Based Workflow Automation [[Paper]](https://arxiv.org/abs/2508.13732)
- (arXiv 2026) **Self-Organizing Agents** — Drop the Hierarchy and Roles: How Self-Organizing LLM Agents Outperform Designed Structures [[Paper]](https://arxiv.org/abs/2603.28990)
- (arXiv 2026) **RCM** — A Responsibility-Centered Coordination Mechanism for Decentralized Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2610.21243)
- (ICLR 2025) **MacNet** — Scaling Large Language Model-Based Multi-Agent Collaboration [[Paper]](https://arxiv.org/abs/2406.07155)
- (GitHub 2024) **Swarm** — Swarm: Educational Framework Exploring Ergonomic, Lightweight Multi-Agent Orchestration [[Code]](https://github.com/openai/swarm)
- (NeurIPS 2025) **AgentNet** — AgentNet: Decentralized Evolutionary Coordination for LLM-Based Multi-Agent Systems [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9a379c1b05793d1c42dc832269834515-Abstract-Conference.html)
- (arXiv 2026) **MeshHeal** — MeshHeal: Two-Timescale Self-Healing for Gray Failures in Decentralized LLM Agent Networks [[Paper]](https://arxiv.org/abs/2609.29015)

##### Hierarchical Architecture

- (ICML 2026) **Multi²** — Multi²: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments [[Paper]](https://proceedings.mlr.press/v306/park26h.html)
- (GitHub 2026) **DeepSeek Super-Agent** — Towards a More Autonomous Agent System [[Code]](https://github.com/deepseek-ai/dsh-superagent-prototype)
- (ACL Findings 2025) **MegaAgent** — MegaAgent: A Large-Scale Autonomous LLM-Based Multi-Agent System without Predefined SOPs [[Paper]](https://doi.org/10.18653/v1/2025.findings-acl.259)
- (arXiv 2026) **Think Big, Search Small** — Think Big, Search Small: Where Capacity Matters in Hierarchical Search Agents? [[Paper]](https://arxiv.org/abs/2607.07548)
- (ACL 2025) **Beyond Frameworks** — Beyond Frameworks: Unpacking Collaboration Strategies in Multi-Agent Systems [[Paper]](https://doi.org/10.18653/v1/2025.acl-long.1037)

##### Shared-Blackboard

- (NeurIPS 2026) **Multi-Agent Blackboard** — LLM-Based Multi-Agent Blackboard System for Information Discovery in Data Science [[Paper]](https://neurips.cc/virtual/2026/poster/151426)
- (arXiv 2025) **Blackboard Conflict Resolution** — Exploring Advanced LLM Multi-Agent Systems Based on Blackboard Architecture [[Paper]](https://arxiv.org/abs/2507.01701)
- (arXiv 2026) **PatchBoard** — PatchBoard: Schema-Grounded State Mutation for Reliable and Auditable LLM Multi-Agent Collaboration [[Paper]](https://arxiv.org/abs/2605.29313)
- (NeurIPS 2026) **AgentRoom** — AgentRoom: Concurrent Multi-Agent Coding in a CRDT-Backed Shared Workspace [[Paper]](https://neurips.cc/virtual/2026/poster/148882)
- (EMNLP 2026) **DCA** — Dynamic Context Allocation for Concurrent Multi-Agent LLMs [[Paper]](https://doi.org/10.18653/2026.emnlp-main.1785)
- (IAIT 2026) **Deterministic Blackboard Pipelines** — Deterministic Blackboard Pipelines with Specialized LLM Knowledge Sources [[Paper]](https://doi.org/10.5281/zenodo.19068474)

##### Hybrid Architecture

- (Nature Machine Intelligence 2026) **Capable Models Outgrow Collaboration** — Capable Language Models Can Outgrow the Benefits of Collaboration [[Paper]](https://www.nature.com/articles/s42256-026-01268-y)
- (ICLR 2024) **MetaGPT** — MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework [[Paper]](https://openreview.net/forum?id=VtmBAGCN7o)
- (arXiv 2026) **Degrees of Freedom** — Degrees of Freedom in Multi-Agent Coordination: Between Centralized and Decentralized Regimes [[Paper]](https://arxiv.org/abs/2610.17751)
- (EMNLP 2025) **SwarmAgentic** — SwarmAgentic: Towards Fully Automated Agentic System Generation via Swarm Intelligence [[Paper]](https://aclanthology.org/2025.emnlp-main.93/)
- (arXiv 2026) **WebSwarm** — WebSwarm: Recursive Multi-Agent Orchestration for Deep-and-Wide Web Search [[Paper]](https://arxiv.org/abs/2607.08662)
- (NeurIPS 2025) **Heterogeneous Swarms** — Heterogeneous Swarms: Jointly Optimizing Model Roles and Weights for Multi-LLM Systems [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a645fda7a838e3cf96ee2bfd0421ca74-Abstract-Conference.html)
- (Claude Code Docs 2026) **Agent Teams** — Orchestrate Teams of Claude Code Sessions [[Docs]](https://code.claude.com/docs/en/agent-teams#investigate-with-competing-hypotheses)

#### Collaborative Pattern

##### Collective Reasoning

- (ACL Findings 2025) **CortexDebate** — CortexDebate: Debating Sparsely and Equally for Multi-Agent Debate [[Paper]](https://doi.org/10.18653/v1/2025.findings-acl.495)
- (ICLR 2024) **ChatEval** — ChatEval: Towards Better LLM-Based Evaluators through Multi-Agent Debate [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25cc3adf8c85f7c70989cb8a97a691a7-Abstract-Conference.html)
- (arXiv 2025) **Debate Only When Necessary** — Debate Only When Necessary: Adaptive Multi-Agent Collaboration for Efficient LLM Reasoning [[Paper]](https://arxiv.org/abs/2504.05047)
- (NeurIPS 2025) **Adaptive Stability Detection** — Multi-Agent Debate for LLM Judges with Adaptive Stability Detection [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/42475c537936b2394b5015e871765056-Abstract-Conference.html)
- (ACL Findings 2026) **Diversity Collapse** — Diversity Collapse in Multi-Agent LLM Systems: Structural Coupling and Collective Failure in Open-Ended Idea Generation [[Paper]](https://aclanthology.org/2026.findings-acl.13/)

###### Independent Voting

- (TMLR 2024) **More Agents Is All You Need** — More Agents Is All You Need [[Paper]](https://openreview.net/forum?id=bgzUSZ8aeg)

###### Debate and Revision

- (EMNLP Findings 2024) **Sparse Multi-Agent Debate** — Improving Multi-Agent Debate with Sparse Communication Topology [[Paper]](https://aclanthology.org/2024.findings-emnlp.427/)
- (NeurIPS 2025) **Debate or Vote** — Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models? [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)
- (ICLR 2024) **AgentVerse** — AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/578e65cdee35d00c708d4c64bce32971-Abstract-Conference.html)
- (ACL 2024) **MachineSoM** — Exploring Collaboration Mechanisms for LLM Agents: A Social Psychology View [[Paper]](https://aclanthology.org/2024.acl-long.782/)

###### Evidence Pooling

- (ICML 2026) **HiddenBench** — Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs [[Paper]](https://proceedings.mlr.press/v306/li26ej.html)
- (ICLR 2025) **Mixture-of-Agents** — Mixture-of-Agents Enhances Large Language Model Capabilities [[Paper]](https://arxiv.org/abs/2406.04692)

##### Decomposed Task Solving

- (ICLR 2025) **Agent-Oriented Planning** — Agent-Oriented Planning in Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2410.02189)
- (Neural Networks 2025) **TDAG** — TDAG: A Multi-Agent Framework Based on Dynamic Task Decomposition and Agent Generation [[Paper]](https://doi.org/10.1016/j.neunet.2025.107200)
- (NeurIPS 2024) **Chain of Agents** — Chain of Agents: Large Language Models Collaborating on Long-Context Tasks [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ee71a4b14ec26710b39ee6be113d7750-Abstract-Conference.html)

###### Dependency Modeling

- (ACL Findings 2024) **VillagerAgent** — VillagerAgent: A Graph-Based Multi-Agent Framework for Coordinating Complex Task Dependencies in Minecraft [[Paper]](https://aclanthology.org/2024.findings-acl.964/)
- (ICML 2024) **GPTSwarm** — GPTSwarm: Language Agents as Optimizable Graphs [[Paper]](https://proceedings.mlr.press/v235/zhuge24a.html)
- (arXiv 2024) **AutoFlow** — AutoFlow: Automated Workflow Generation for Large Language Model Agents [[Paper]](https://arxiv.org/abs/2407.12821)
- (ICLR 2025) **AFlow** — AFlow: Automating Agentic Workflow Generation [[Paper]](https://openreview.net/forum?id=z5uVAKwmjf)
- (AAAI 2026) **A²Flow** — A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators [[Paper]](https://ojs.aaai.org/index.php/AAAI/article/view/40240)
- (arXiv 2025) **EvoFlow** — EvoFlow: Evolving Diverse Agentic Workflows on the Fly [[Paper]](https://arxiv.org/abs/2502.07373)
- (ICLR 2025) **Flow** — Flow: Modularized Agentic Workflow Automation [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ba84da6921f3040b74ee163aa7451f53-Abstract-Conference.html)
- (NeurIPS 2026) **LATTE** — Improving the Efficiency of Language Agent Teams with Adaptive Task Graphs [[Paper]](https://neurips.cc/virtual/2026/poster/149121)
- (NeurIPS 2025) **DyFlow** — DyFlow: Dynamic Workflow Framework for Agentic Reasoning [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fe9910d2b03324faeb5371a9658277bb-Abstract-Conference.html)
- (EMNLP Findings 2025) **DeMAC** — DeMAC: Enhancing Multi-Agent Coordination with Dynamic DAG and Manager-Player Feedback [[Paper]](https://aclanthology.org/2025.findings-emnlp.757/)

###### Task Routing

- (AAAI 2026) **S-DAG** — S-DAG: A Subject-Based Directed Acyclic Graph for Multi-Agent Heterogeneous Reasoning [[Paper]](https://arxiv.org/abs/2511.06727)
- (arXiv 2025) **Tool-to-Agent Retrieval** — Tool-to-Agent Retrieval: Bridging Tools and Agents for Scalable LLM Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2511.01854)
- (arXiv 2026) **Capability Retrieval** — Adapting Embedding Models for Agent Capability Retrieval [[Paper]](https://arxiv.org/abs/2607.17347)
- (NeurIPS 2026) **SkillOrchestra** — SkillOrchestra: Learning to Route Agents via Skill Transfer [[Paper]](https://neurips.cc/virtual/2026/poster/155493)
- (arXiv 2024) **Captain Agent** — Adaptive In-Conversation Team Building for Language Model Agents [[Paper]](https://arxiv.org/abs/2405.19425)
- (arXiv 2026) **Uno-Orchestra** — Uno-Orchestra: Parsimonious Agent Routing via Selective Delegation [[Paper]](https://arxiv.org/abs/2605.05007)
- (AAAI 2026) **CD3T** — Conditional Diffusion Model for Multi-Agent Dynamic Task Decomposition [[Paper]](https://doi.org/10.1609/aaai.v40i34.40158)

###### Task Execution

- (AAMAS 2026) **LEGOMem** — LEGOMem: Modular Procedural Memory for Multi-Agent LLM Systems for Workflow Automation [[Paper]](https://doi.org/10.65109/VLUA1303)
- (EMNLP 2026) **SIGMA** — SIGMA: Skill-Incidence Graphs for Compositional Multi-Agent Design [[Paper]](https://arxiv.org/abs/2606.19758)
- (ICAPS 2025) **DynTaskMAS** — DynTaskMAS: A Dynamic Task Graph-Driven Framework for Asynchronous and Parallel LLM-Based Multi-Agent Systems [[Paper]](https://doi.org/10.1609/icaps.v35i1.36130)
- (arXiv 2026) **CoAgent** — CoAgent: Concurrency Control for Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2606.15376)
- (arXiv 2025) **QualityFlow** — QualityFlow: An Agentic Workflow for Program Synthesis Controlled by LLM Quality Checks [[Paper]](https://arxiv.org/abs/2501.17167)
- (ICLR 2026) **STARK** — STARK: Strategic Team of Agents for Refining Kernels [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/229608737599da1f292d4cf5a18c99f0-Abstract-Conference.html)
- (arXiv 2026) **Liquid Interfaces** — Liquid Interfaces: A Dynamic Ontology [[Paper]](https://arxiv.org/abs/2601.21993)

#### Interaction Mode

##### Cooperation

- (AAAI 2024) **ProAgent** — ProAgent: Building Proactive Cooperative Agents with Large Language Models [[Paper]](https://doi.org/10.1609/aaai.v38i16.29710)
- (ICLR 2025) **Hypothetical Minds** — Hypothetical Minds: Scaffolding Theory of Mind for Multi-Agent Tasks with Large Language Models [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/12f483f624b378f9f3058d8ecd3c7ff5-Abstract-Conference.html)
- (AAAI 2026) **Adaptive Theory of Mind** — Adaptive Theory of Mind for LLM-Based Multi-Agent Coordination [[Paper]](https://doi.org/10.1609/aaai.v40i35.40204)
- (AAMAS 2026) **Foresighted Cooperators** — Towards Foresighted AI Cooperators with LLM-Driven Decision-Time Planning [[Paper]](https://doi.org/10.65109/xalp4331)
- (ICML 2026) **More Capable, Less Cooperative?** — When LLMs Fail at Zero-Cost Collaboration [[Paper]](https://proceedings.mlr.press/v306/yadav26a.html)
- (ICLR 2024) **Cooperative Embodied Agents** — Building Cooperative Embodied Agents Modularly with Large Language Models [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/54b8b4e0b4ba4aad112e84f32e3b5dbb-Abstract-Conference.html)
- (CVPR 2026) **DRAMA** — DRAMA: Next-Gen Dynamic Orchestration for Resilient Multi-Agent Ecosystems in Flux [[Paper]](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_DRAMA_Next-Gen_Dynamic_Orchestration_for_Resilient_Multi-Agent_Ecosystems_in_Flux_CVPR_2026_paper.html)
- (arXiv 2026) **Semantic Consensus** — Semantic Consensus: Process-Aware [[Paper]](https://arxiv.org/abs/2604.16339)
- (NeurIPS 2023) **CAMEL** — CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society [[Paper]](https://proceedings.neurips.cc/paper/2023/hash/a3621ee907def47c1b952ade25c67698-Abstract-Conference.html)
- (EMNLP 2025) **Collab-Overcooked** — Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents [[Paper]](https://aclanthology.org/2025.emnlp-main.249/)

##### Competition

- (ICML 2026) **SALE** — Scaling Small Agents through Strategy Auctions [[Paper]](https://proceedings.mlr.press/v306/alazraki26a.html)
- (ICML 2024) **CompeteAI** — CompeteAI: Understanding the Competition Dynamics in Large Language Model-Based Agents [[Paper]](https://proceedings.mlr.press/v235/zhao24q.html)
- (ICML 2024) **Persuasive Debate** — Debating with More Persuasive LLMs Leads to More Truthful Answers [[Paper]](https://proceedings.mlr.press/v235/khan24a.html)
- (Scientific Reports 2026) **Persuasion-Driven Collaboration Failure** — When Collaboration Fails: Persuasion-Driven Adversarial Influence in Multi-Agent Large Language Model Debate [[Paper]](https://www.nature.com/articles/s41598-026-42705-7)
- (ACL 2026) **When Identity Skews Debate** — When Identity Skews Debate: Anonymization for Bias-Reduced Multi-Agent Reasoning [[Paper]](https://doi.org/10.18653/v1/2026.acl-long.650)

##### Coopetition

- (ICML 2024) **NegotiationArena** — How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis [[Paper]](https://proceedings.mlr.press/v235/bianchi24a.html)
- (NeurIPS 2024) **LLM-Stakeholders Negotiation** — Cooperation, Competition, and Maliciousness: LLM-Stakeholders Interactive Negotiation [[Paper]](https://doi.org/10.52202/079017-2658)
- (PNAS 2026) **AI Negotiation Competition** — Advancing AI Negotiations: A Large-Scale Autonomous Negotiation Competition [[Paper]](https://doi.org/10.1073/pnas.2521774123)
- (ACL Findings 2026) **ProMediate** — ProMediate: A Simulation Testbed for Evaluating Proactive Mediation in Multi-Party Negotiation [[Paper]](https://doi.org/10.18653/v1/2026.findings-acl.1479)
- (2026) **AGNN** — Adaptive Goal Negotiation Network [[Paper]](https://doi.org/10.1109/CCGE67142.2026.11581522)
- (arXiv 2026) **Coalition Pricing** — Dynamic Coalition Formation and Communication Pricing in Skill-Based Agentic AI Systems [[Paper]](https://arxiv.org/abs/2608.07532)
- (Expert Systems with Applications 2026) **Consensus-Based Negotiation** — From Consensus Theory to LLM Agents: Practical Consensus-Building for Multi-Issue Negotiation [[Paper]](https://doi.org/10.1016/j.eswa.2026.132250)
- (NeurIPS 2025) **Concordia** — Evaluating Generalization Capabilities of LLM-Based Agents in Mixed-Motive Scenarios Using Concordia [[Paper]](https://papers.nips.cc/paper_files/paper/2025/hash/d0251bbbc0288f241b878775ba1735dc-Abstract-Datasets_and_Benchmarks_Track.html)
- (NeurIPS 2024) **GovSim** — Cooperate or Collapse: Emergence of Sustainable Cooperation in a Society of LLM Agents [[Paper]](https://doi.org/10.52202/079017-3548)
- (EMNLP 2026) **Cooperate to Compete** — Cooperate to Compete: Strategic Coordination in Multi-Agent Conquest [[Paper]](https://doi.org/10.18653/2026.emnlp-main.609)
- (ICML 2026) **ALIGN** — Talk, Judge, Cooperate: Gossip-Driven Indirect Reciprocity in Self-Interested LLM Agents [[Paper]](https://proceedings.mlr.press/v306/zhu26ac.html)


### From Organization to Execution: Runtime Coordination in Multi-Agent Systems

<div align="center">
  <img width="100%" src="images/runtime-coordination.png" alt="Survey diagram for From Organization to Execution: Runtime Coordination in Multi-Agent Systems">
</div>

#### Collaborative Organization Selection


##### Architecture Selection

- (Nature Machine Intelligence 2026) **Capable Models Outgrow Collaboration** — Capable Language Models Can Outgrow the Benefits of Collaboration [[Paper]](https://www.nature.com/articles/s42256-026-01268-y)
- (arXiv 2026) **Degrees of Freedom in Multi-Agent Coordination** — Degrees of Freedom in Multi-Agent Coordination: Between Centralized and Decentralized Regimes [[Paper]](https://arxiv.org/abs/2610.17751v1)
- (NeurIPS 2025) **AgentNet** — AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9a379c1b05793d1c42dc832269834515-Abstract-Conference.html)
- (Claude Code Docs 2026) **Claude Code Agent Teams** — Orchestrate Teams of Claude Code Sessions [[Paper]](https://code.claude.com/docs/en/agent-teams#investigate-with-competing-hypotheses)
- (GitHub 2026) **DeepSeek Super-Agent** — Deepseek-Ai/Dsh-Superagent-Prototype: Towards a More Autonomous Agent System [[Code]](https://github.com/deepseek-ai/dsh-superagent-prototype)
- (arXiv 2026) **Think Big, Search Small** — Think Big, Search Small: Where Capacity Matters in Hierarchical Search Agents? [[Paper]](https://arxiv.org/abs/2607.07548)
- (IAIT 2026) **Deterministic Blackboard Pipelines** — Deterministic Blackboard Pipelines with Specialized LLM Knowledge Sources: A Generalizable Architecture for Intelligent Multi-Stage Reasoning [[Paper]](https://doi.org/10.5281/zenodo.19068474)

##### Collaborative Pattern Selection

- (ACL 2024) **Lost in the middle** — Lost in the middle: How language models use long contexts [[Paper]](https://doi.org/10.1162/tacl_a_00638)
- (npj Health Systems 2026) **Clinical-Scale Orchestration** — Orchestrated Multi Agents Sustain Accuracy under Clinical-Scale Workloads Compared to a Single Agent [[Paper]](https://doi.org/10.1038/s44401-026-00077-0)
- (ICLR 2024) **Large Language Models Cannot Self-Correct Reasoning Yet** — Large Language Models Cannot Self-Correct Reasoning Yet [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html)
- (NeurIPS 2025) **Debate or Vote** — Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models? [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)
- (ICML 2025) **Revisiting Multi-Agent Debate** — Revisiting Multi-Agent Debate as Test-Time Scaling: A Systematic Study of Conditional Effectiveness [[Paper]](https://arxiv.org/abs/2505.22960)
- (ACL Findings 2026) **Diversity Collapse in Multi-Agent LLM Systems** — Diversity Collapse in Multi-Agent LLM Systems: Structural Coupling and Collective Failure in Open-Ended Idea Generation [[Paper]](https://aclanthology.org/2026.findings-acl.13/)
- (arXiv 2025) **Debate only when necessary** — Debate only when necessary: Adaptive multiagent collaboration for efficient LLM reasoning [[Paper]](https://arxiv.org/abs/2504.05047)

##### Interaction Mode Selection

- (ICML 2026) **More Capable, Less Cooperative?** — More Capable, Less Cooperative? When LLMs Fail at Zero-Cost Collaboration [[Paper]](https://proceedings.mlr.press/v306/yadav26a.html)
- (Agentic Engineering Workshop 2026) **LLM-X** — LLM-X: A Scalable Negotiation-Oriented Exchange for Communication Among Personal LLM Agents [[Paper]](https://doi.org/10.1145/3786167.3788429)
- (Expert Systems with Applications 2026) **From Consensus Theory to LLM Agents** — From Consensus Theory to LLM Agents: Practical Consensus-Building for Multi-Issue Negotiation [[Paper]](https://doi.org/10.1016/j.eswa.2026.132250)
- (arXiv 2026) **When Should Agent Trust Be Conditional? Characterizing and** — When Should Agent Trust Be Conditional? Characterizing and Attacking Skill-Conditional Reputation in Agent Swarms [[Paper]](https://arxiv.org/abs/2606.14200)
- (ICML 2026) **Scaling Small Agents through Strategy Auctions** — Scaling Small Agents through Strategy Auctions [[Paper]](https://proceedings.mlr.press/v306/alazraki26a.html)
- (NeurIPS 2024) **Cooperate or collapse** — Cooperate or collapse: Emergence of sustainable cooperation in a society of LLM agents [[Paper]](https://doi.org/10.52202/079017-3548)

#### Communication


##### Information Representation

- (arXiv 2025) **Communicating Plans, Not Percepts** — Communicating Plans, Not Percepts: Scalable Multi-Agent Coordination with Embodied World Models [[Paper]](https://arxiv.org/abs/2508.02912)
- (ICLR 2026) **Efficient Multi-Agent Communication** — Learning efficient and interpretable multi-agent communication [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/31c2731c649192db52a29e34f253326f-Abstract-Conference.html)
- (ICML 2026) **When LLMs Develop Languages** — When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning [[Paper]](https://proceedings.mlr.press/v306/pei26a.html)
- (ICLR 2024) **Let models speak ciphers** — Let models speak ciphers: Multiagent debate through embeddings [[Paper]](https://arxiv.org/abs/2310.06272)
- (ICML 2025) **Communicating Activations** — Communicating Activations Between Language Model Agents [[Paper]](https://proceedings.mlr.press/v267/ramesh25a.html)
- (EMNLP 2025) **Augmenting multi-agent communication with state delta trajectory** — Augmenting multi-agent communication with state delta trajectory [[Paper]](https://doi.org/10.18653/v1/2025.emnlp-main.518)
- (arXiv 2025) **Mixture of thoughts** — Mixture of thoughts: Learning to aggregate what experts think, not just what they say [[Paper]](https://arxiv.org/abs/2509.21164)
- (NeurIPS 2025) **Thought communication in multiagent collaboration** — Thought communication in multiagent collaboration [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b2b502c3629beadda06311386d2c6f73-Abstract-Conference.html)
- (ACL 2026) **Latent-Space Communication** — Enabling agents to communicate entirely in latent space [[Paper]](https://doi.org/10.18653/v1/2026.acl-long.1248)
- (ICML 2026) **Agent Primitives** — Agent Primitives: Reusable Latent Building Blocks for Multi-Agent Systems [[Paper]](https://proceedings.mlr.press/v306/jin26c.html)
- (arXiv 2026) **SkillMem** — SkillMem: Compact External Skill Memory for Latent Multi-Agent Reasoning [[Paper]](https://arxiv.org/abs/2610.37935)
- (ICLR 2026) **Cache-to-cache** — Cache-to-cache: Direct semantic communication between large language models [[Paper]](https://arxiv.org/abs/2510.03215)
- (ICMSCI 2026) **Q-kvcomm** — Q-kvcomm: Efficient multi-agent communication via adaptive kv cache compression [[Paper]](https://doi.org/10.1109/icmsci67830.2026.11469367)

##### Communication Protocols

- (COLM 2024) **AutoGen** — AutoGen: Enabling next-Gen LLM Applications via Multi-Agent Conversation [[Paper]](https://proceedings.colm.cc/paper_files/paper/2024/hash/e01519b47118e2f51aa643151350c905-Abstract-Conference.html)
- (ICLR 2024) **MetaGPT** — MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework [[Paper]](https://openreview.net/forum?id=VtmBAGCN7o)
- (ACL 2024) **ChatDev** — ChatDev: Communicative Agents for Software Development [[Paper]](https://aclanthology.org/2024.acl-long.810/)
- (ICLR 2025) **Internet of agents** — Internet of agents: Weaving a web of heterogeneous agents for collaborative intelligence [[Paper]](https://arxiv.org/abs/2407.07061)
- (ICLR 2024) **AgentVerse** — AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/578e65cdee35d00c708d4c64bce32971-Abstract-Conference.html)
- (EMNLP Findings 2024) **Sparse Communication Topology** — Improving Multi-Agent Debate with Sparse Communication Topology [[Paper]](https://aclanthology.org/2024.findings-emnlp.427/)
- (Google Developers Blog 2025) **A2A** — Announcing the Agent2Agent Protocol (A2A) [[Paper]](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
- (Anthropic 2024) **MCP** — Introducing the Model Context Protocol [[Paper]](https://modelcontextprotocol.io)
- (ICML 2026) **ProtocolBench** — ProtocolBench: Which LLM MultiAgent Protocol to Choose? [[Paper]](https://proceedings.mlr.press/v306/du26l.html)
- (NeurIPS 2025) **LLM Agent Communication Protocol (LACP) Requires Urgent Standardization** — LLM Agent Communication Protocol (LACP) Requires Urgent Standardization: A Telecom-Inspired Protocol Is Necessary [[Paper]](https://openreview.net/forum?id=LpwE9cSLkS)
- (arXiv 2026) **Beyond Message Passing** — Beyond Message Passing: A Semantic View of Agent Communication Protocols [[Paper]](https://arxiv.org/abs/2604.02369)
- (arXiv 2026) **The Inbox as a Coordination Primitive for LLM Agent Societies** — The Inbox as a Coordination Primitive for LLM Agent Societies [[Paper]](https://arxiv.org/abs/2610.36264)
- (Colrows Blog 2026) **Multiplayer AI Fails Because You Treat It Like a Prompt Problem** — Multiplayer AI Fails Because You Treat It Like a Prompt Problem [[Paper]](https://colrows.com/blogs/multiplayer-ai-coordination-problem/)

#### State Management


##### Monitoring State

- (EMNLP 2026) **Beyond Semantic Organization** — Beyond Semantic Organization: Memory as Execution State Management for Long-Horizon Agents [[Paper]](https://aclanthology.org/2026.emnlp-main.828/)
- (arXiv 2026) **Multi-agent Collaboration with State Management** — Multi-agent Collaboration with State Management [[Paper]](https://neurips.cc/virtual/2026/poster/151127)
- (arXiv 2026) **PatchOptic for Shared-State LLM Workflows with Projected Views** — PatchOptic for Shared-State LLM Workflows with Projected Views and Verified Structured Updates [[Paper]](https://arxiv.org/abs/2607.05483)
- (Microsoft Research 2024) **Magentic-one** — Magentic-one: A generalist multi-agent system for solving complex tasks [[Paper]](https://www.microsoft.com/en-us/research/publication/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/)
- (VLDB 2025) **SagaLLM** — SagaLLM: Context Management, Validation, and Transaction Guarantees for Multi-Agent LLM Planning [[Paper]](https://doi.org/10.14778/3750601.3750611)
- (COLM 2025) **AIOS** — AIOS: LLM Agent Operating System [[Paper]](https://proceedings.colm.cc/paper_files/paper/2025/hash/fb575ab4d882a4c734641155a5f30911-Abstract-Conference.html)
- (arXiv 2025) **Alas** — Alas: Transactional and dynamic multi-agent LLM planning [[Paper]](https://arxiv.org/abs/2511.03094)
- (arXiv 2026) **Atomix** — Atomix: Timely, transactional tool use for reliable agentic workflows [[Paper]](https://openreview.net/forum?id=UeRbEpSVUz)
- (arXiv 2026) **Verified Detection and Prevention of Concurrency Anomalies in** — Verified Detection and Prevention of Concurrency Anomalies in Multi-Agent Large Language Model Systems [[Paper]](https://arxiv.org/abs/2606.17182)
- (arXiv 2025) **AgentGit** — AgentGit: A version control framework for reliable and scalable LLM-powered multi-agent systems [[Paper]](https://arxiv.org/abs/2511.00628)
- (arXiv 2026) **Shepherd** — Shepherd: Enabling Programmable Meta-Agents via Reversible Agentic Execution Traces [[Paper]](https://neurips.cc/virtual/2026/poster/153027)
- (arXiv 2026) **Right Answers, Wrong States** — Right Answers, Wrong States: Hidden Information Failures in Multi-Agent Collaboration [[Paper]](https://arxiv.org/abs/2610.01244)

##### Error Diagnosis

- (NeurIPS 2025) **Why Do Multi-Agent LLM Systems Fail?** — Why Do Multi-Agent LLM Systems Fail? [[Paper]](https://doi.org/10.52202/085713-4082)
- (ICML 2025) **Which Agent Causes Task Failures and When? On** — Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems [[Paper]](https://proceedings.mlr.press/v267/zhang25cq.html)
- (ICLR 2026) **Agentracer** — Agentracer: Who is inducing failure in the LLM agentic systems? [[Paper]](https://arxiv.org/abs/2509.03312)
- (arXiv 2026) **Rethinking Failure Attribution in Multi-Agent Systems** — Rethinking Failure Attribution in Multi-Agent Systems: A Multi-Perspective Benchmark and Evaluation [[Paper]](https://arxiv.org/abs/2603.25001)
- (ICLR 2026) **Goal-aware identification and rectification of misinformation in multi-agent** — Goal-aware identification and rectification of misinformation in multi-agent systems [[Paper]](https://arxiv.org/abs/2506.00509)
- (arXiv 2026) **When Errors Become Narratives** — When Errors Become Narratives: A Longitudinal Taxonomy of Silent Failures in a Production LLM Agent Runtime [[Paper]](https://arxiv.org/abs/2606.14589)
- (arXiv 2026) **Failure-Transparent Agents** — Failure-Transparent Agents: Benchmarking Post-Failure Reporting in Tool-Using Language Models [[Paper]](https://arxiv.org/abs/2609.35732)
- (ICLR 2026) **Aegis** — Aegis: Automated error generation and attribution for multi-agent systems [[Paper]](https://arxiv.org/abs/2509.14295)
- (ICLR 2026) **Dover** — Dover: Intervention-driven auto debugging for LLM multi-agent systems [[Paper]](https://arxiv.org/abs/2512.06749)
- (ACL Findings 2026) **Towards self-improving error diagnosis in multi-agent systems** — Towards self-improving error diagnosis in multi-agent systems [[Paper]](https://doi.org/10.18653/v1/2026.findings-acl.98)
- (ICML 2026) **CORRECT** — CORRECT: COndensed eRror RECognition via knowledge Transfer in multi-agent systems [[Paper]](https://proceedings.mlr.press/v306/yu26x.html)
- (arXiv 2026) **CausalFlow** — CausalFlow: Causal Attribution and Counterfactual Repair for LLM Agent Failures [[Paper]](https://arxiv.org/abs/2605.25338)
- (arXiv 2026) **Conformal agent error attribution** — Conformal agent error attribution [[Paper]](https://neurips.cc/virtual/2026/poster/150722)
- (arXiv 2026) **Semantic Cooperative Games for Contribution Attribution in LLM-Based** — Semantic Cooperative Games for Contribution Attribution in LLM-Based Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2607.18255)
- (AAAI 2026) **HiveMind** — HiveMind: Contribution-Guided Online Prompt Optimization of LLM Multi-Agent Systems [[Paper]](https://ojs.aaai.org/index.php/AAAI/article/download/40222/44183)
- (ACL 2026) **PROTEA** — PROTEA: Offline Evaluation and Iterative Refinement for Multi-Agent LLM Workflows [[Paper]](https://arxiv.org/abs/2605.18032)
- (arXiv 2026) **Unifying Temporal and Structural Credit Assignment in LLM-Based** — Unifying Temporal and Structural Credit Assignment in LLM-Based Multi-Agent Prompt Optimization [[Paper]](https://arxiv.org/abs/2605.30227)
- (ACL Findings 2026) **Learning to Evolve** — Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization [[Paper]](https://aclanthology.org/2026.findings-acl.1534/)

##### Failure Recovery

- (arXiv 2025) **Where LLM agents fail and how they can learn from failures** — Where LLM agents fail and how they can learn from failures [[Paper]](https://arxiv.org/abs/2509.25370)
- (ACL 2025) **Table-critic** — Table-critic: A multi-agent framework for collaborative criticism and refinement in table reasoning [[Paper]](https://doi.org/10.18653/v1/2025.acl-long.853)
- (ACL Findings 2026) **FAMA** — FAMA: Failure-Aware Meta-Agentic Framework for Open-Source LLMs in Interactive Tool Use Environments [[Paper]](https://arxiv.org/abs/2604.25135)
- (ICML 2025) **SyncMind** — SyncMind: Measuring Agent Out-of-Sync Recovery in Collaborative Software Engineering [[Paper]](https://proceedings.mlr.press/v267/guo25l.html)
- (ICML 2025) **On the Resilience of LLM-Based Multi-Agent Collaboration with** — On the Resilience of LLM-Based Multi-Agent Collaboration with Faulty Agents [[Paper]](https://proceedings.mlr.press/v267/huang25ay.html)


### From Execution to Evolution: Feedback-Driven Improvement in Multi-Agent Systems

<div align="center">
  <img width="100%" src="images/system-evolution.png" alt="Survey diagram for From Execution to Evolution: Feedback-Driven Improvement in Multi-Agent Systems">
</div>

- (NeurIPS 2025) **Debate or Vote** — Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models? [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)
- (ICLR 2026) **Multi-Agent Relevance Assessment** — Completing Missing Annotation: Multi-Agent Debate for Accurate and Scalable Relevance Assessment for IR Benchmarks [[Paper]](https://arxiv.org/abs/2602.06526)
- (ACL Findings 2026) **Learning to Evolve** — Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization [[Paper]](https://aclanthology.org/2026.findings-acl.1534/)
- (arXiv 2026) **Trace as State** — The Trace Is the State: Exact Credit Assignment for LLM Agent Teams [[Paper]](https://arxiv.org/abs/2603.06859)
- (arXiv 2026) **MANTA** — MANTA: Multi-Agent Network Topology Adaptation for Self-Evolving Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2607.28527)
- (ACL 2025) **AgentDropout** — AgentDropout: Dynamic Agent Elimination for Token-Efficient and High-Performance LLM-Based Multi-Agent Collaboration [[Paper]](https://doi.org/10.18653/v1/2025.acl-long.1170)
- (arXiv 2026) **RQGM** — The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators [[Paper]](https://arxiv.org/abs/2606.26294)

#### Evolution of Individual Agents

- (arXiv 2026) **What Improves, Who Drives It** — What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement [[Paper]](https://arxiv.org/abs/2611.37168)
- (ICLR 2026) **Stronger-MAS** — Stronger-MAS: Multi-agent reinforcement learning for collaborative LLMs [[Paper]](https://arxiv.org/abs/2510.11062)
- (arXiv 2026) **MultiEvoSkill** — MultiEvoSkill: Structure-Aware Multi-Agent Skill Evolution for Generalizable Skill Artifacts [[Paper]](https://arxiv.org/abs/2610.34260)
- (ICLR 2024) **Large Language Models as Tool Makers** — Large Language Models as Tool Makers [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/ed91353f700d113e5d848c7e04a858b0-Abstract-Conference.html)
- (arXiv 2026) **Multi-Agent Transactive Memory** — Multi-Agent Transactive Memory [[Paper]](https://openreview.net/forum?id=MGdf0CuwuR)

##### Model Parameters

- (arXiv 2025) **MARFT** — MARFT: Multi-Agent Reinforcement Fine-Tuning [[Paper]](https://arxiv.org/abs/2504.16129)
- (AAAI 2026) **MAGRPO** — LLM Collaboration with Multi-Agent Reinforcement Learning [[Paper]](https://doi.org/10.1609/aaai.v40i38.40487)
- (ICML 2026) **Decentralized LLM Collaboration** — Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic [[Paper]](https://proceedings.mlr.press/v306/liu26k.html)
- (ICML 2025) **Multi-Agent Reflection** — Reinforce LLM Reasoning through Multi-Agent Reflection [[Paper]](https://arxiv.org/abs/2506.08379)
- (NeurIPS 2025) **ReMA** — ReMA: Learning to Meta-Think for LLMs with Multi-Agent Reinforcement Learning [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b83514e453ff03741a5fb3e5e49f709b-Abstract-Conference.html)
- (ICML 2026) **Multi²** — Multi²: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments [[Paper]](https://proceedings.mlr.press/v306/park26h.html)
- (ICML 2026) **JADE** — JADE: Bridging the Strategic-Operational Gap in Dynamic Agentic RAG [[Paper]](https://arxiv.org/abs/2601.21916)
- (ICLR 2026) **Cache-to-cache** — Cache-to-cache: Direct semantic communication between large language models [[Paper]](https://arxiv.org/abs/2510.03215)
- (ICML 2026) **Latent Collaboration in Multi-Agent Systems** — Latent Collaboration in Multi-Agent Systems [[Paper]](https://proceedings.mlr.press/v306/zou26k.html)

##### Agent Harness

- (arXiv 2026) **SKIMIX** — SKIMIX: Multi-Agent Harness-Time Scaling with Skill Mixture for Dynamic Harness Engineering [[Paper]](https://arxiv.org/abs/2607.27994)
- (NeurIPS 2025) **G-Memory** — G-Memory: Tracing Hierarchical Memory for Multi-Agent Systems [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/136a45cd9b841bf785625709a19c6508-Abstract-Conference.html)
- (EMNLP Findings 2026) **RCR-Router** — RCR-Router: Role-Conditioned Context Routing for Resource-Efficient Multi-Agent LLM Systems [[Paper]](https://aclanthology.org/2026.findings-emnlp.425/)
- (arXiv 2026) **HarnessNet** — HarnessNet: Feedback-Driven Hierarchical Joint Harness Evolution for Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2610.15221)
- (ICML 2026) **ACON** — ACON: Optimizing Context Compression for Long-horizon LLM Agents [[Paper]](https://proceedings.mlr.press/v306/kang26b.html)
- (COLM 2026) **EvoSkill** — EvoSkill: Automated Skill Discovery for Multi-Agent Systems [[Paper]](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html)
- (arXiv 2026) **SkillMAS** — SkillMAS: Skill Co-Evolution with LLM-based Multi-Agent System [[Paper]](https://arxiv.org/abs/2605.09341)
- (arXiv 2025) **SkillWeaver** — SkillWeaver: Web Agents Can Self-Improve by Discovering and Honing Skills [[Paper]](https://arxiv.org/abs/2504.07079)
- (arXiv 2026) **Agentic Harness Engineering** — Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses [[Paper]](https://arxiv.org/abs/2604.25850)

#### Evolution of Collaborative System

- (COLM 2026) **Agent Q-Mix** — Agent Q-Mix: Selecting the Right Action for LLM Multi-Agent Systems through Reinforcement Learning [[Paper]](https://proceedings.colm.cc/paper_files/paper/2026/file/6b7eb3627ebe478f4d5233aaff46d480-Paper-Conference.pdf)
- (arXiv 2026) **TOCOMAS** — Topological Coherence for Self-Evolving Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2609.37953)
- (ICLR 2025) **Self-Evolving Multi-Agent Collaboration Networks for Software Development** — Self-Evolving Multi-Agent Collaboration Networks for Software Development [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/39af4f2f9399122a14ccf95e2d2e7122-Abstract-Conference.html)
- (ICML 2026) **MAS-Orchestra** — MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning through Holistic Orchestration and Controlled Benchmarks [[Paper]](https://proceedings.mlr.press/v306/ke26c.html)

##### Role Evolution

- (EMNLP 2025) **AnyMAC** — AnyMAC: Cascading Flexible Multi-Agent Collaboration via Next-Agent Prediction [[Paper]](https://doi.org/10.18653/v1/2025.emnlp-main.584)
- (ACL 2025) **Masrouter** — Masrouter: Learning to route LLMs for multi-agent systems [[Paper]](https://aclanthology.org/2025.acl-long.757/)
- (EMNLP Findings 2026) **Roles with Rails** — Roles with Rails: Contract-Preserving Role Evolution in Multi-Agent Structured Reasoning [[Paper]](https://aclanthology.org/2026.findings-emnlp.290/)
- (NeurIPS 2025) **AgentNet** — AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9a379c1b05793d1c42dc832269834515-Abstract-Conference.html)

##### Interaction Mode Evolution

- (EMNLP 2026) **Cooperate to compete** — Cooperate to compete: Strategic coordination in multi-agent conquest [[Paper]](https://doi.org/10.18653/2026.emnlp-main.609)
- (arXiv 2024) **Algorithmic Collusion by Large Language Models** — Algorithmic Collusion by Large Language Models [[Paper]](https://arxiv.org/abs/2404.00806)
- (AAMAS Workshop 2026) **LLM Agents Learn Effective Partner Selection for Mutual** — LLM Agents Learn Effective Partner Selection for Mutual Cooperation in Social Dilemmas [[Paper]](https://openreview.net/pdf?id=Q2zS4ZHjJ0)
- (arXiv 2023) **Improving Language Model Negotiation with Self-Play and In-Context** — Improving Language Model Negotiation with Self-Play and In-Context Learning from AI Feedback [[Paper]](https://arxiv.org/abs/2305.10142)
- (NeurIPS 2024) **Efficacy of Language Model Self-Play in Non-Zero-Sum Games** — Efficacy of Language Model Self-Play in Non-Zero-Sum Games [[Paper]](https://arxiv.org/abs/2406.18872)
- (Science Advances 2025) **Emergent Social Conventions and Collective Bias in LLM Populations** — Emergent Social Conventions and Collective Bias in LLM Populations [[Paper]](https://doi.org/10.1126/sciadv.adu9368)
- (AAMAS 2025) **Cultural Evolution of Cooperation among LLM Agents** — Cultural Evolution of Cooperation among LLM Agents: Extended Abstract [[Paper]](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p2771.pdf)

##### Architecture Evolution

- (arXiv 2026) **EvoTeam** - Evoteam: Multi-agent
collaboration via evolving teams [[Paper]](https://arxiv.org/abs/2610.39813)
- (EMNLP 2025) **Understanding the information propagation effects of communication topologies** — Understanding the information propagation effects of communication topologies in LLM-based multi-agent systems [[Paper]](https://doi.org/10.18653/v1/2025.emnlp-main.623)
- (ICLR 2025) **Cut the Crap** — Cut the Crap: An Economical Communication Pipeline for LLM-Based Multi-Agent Systems [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html)
- (ICML 2024) **GPTSwarm** — GPTSwarm: Language Agents as Optimizable Graphs [[Paper]](https://proceedings.mlr.press/v235/zhuge24a.html)
- (ICML 2025) **G-Designer** — G-Designer: Architecting Multi-Agent Communication Topologies via Graph Neural Networks [[Paper]](https://proceedings.mlr.press/v267/zhang25cu.html)
- (ICML 2025) **MaAS** — Multi-Agent Architecture Search via Agentic Supernet [[Paper]](https://proceedings.mlr.press/v267/zhang25bi.html)
- (ICML 2026) **RADAR** — RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation [[Paper]](https://proceedings.mlr.press/v306/zhang26ji.html)
- (arXiv 2026) **Dytopo** — Dytopo: Dynamic topology routing for multi-agent reasoning via semantic matching [[Paper]](https://arxiv.org/abs/2602.06039)
- (arXiv 2026) **TacoMAS** — TacoMAS: Test-Time Co-Evolution of Topology and Capability in LLM-based Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2605.09539)
- (EMNLP 2025) **Amas** — Amas: Adaptively determining communication topology for LLM-based multi-agent system [[Paper]](https://doi.org/10.18653/v1/2025.emnlp-industry.144)
- (arXiv 2026) **Goagent** — Goagent: Group-of-agents communication topology generation for LLM-based multi-agent systems [[Paper]](https://arxiv.org/abs/2603.19677)
- (arXiv 2026) **QueenBee** — QueenBee: A Recursively Self-Improving Harness for Communication Topology Design in LLM-Based Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2606.27492)
- (ECAI 2025) **Adaptive graph pruning for multi-agent communication** — Adaptive graph pruning for multi-agent communication [[Paper]](https://doi.org/10.3233/faia251326)
- (arXiv 2026) **SkillGraph** — SkillGraph: Self-Evolving Multi-Agent Collaboration with Multimodal Graph Topology [[Paper]](https://arxiv.org/abs/2604.17503)
- (AAAI 2026) **Assemble your crew** — Assemble your crew: Automatic multi-agent communication topology design via autoregressive graph generation [[Paper]](https://doi.org/10.1609/aaai.v40i28.39481)
- (ICLR 2026) **Graph-of-agents** — Graph-of-agents: A graph-based framework for multi-agent LLM collaboration [[Paper]](https://arxiv.org/abs/2604.17148)
- (ICLR 2026) **Stochastic Self-Organization** — Stochastic Self-Organization in Multi-Agent Systems [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/43833a8a514392cb19ca09b52cf4b5b7-Abstract-Conference.html)

##### Agent Scaling

- (TMLR 2024) **More Agents Is All You Need** — More Agents Is All You Need [[Paper]](https://openreview.net/forum?id=bgzUSZ8aeg)
- (ICML 2026) **Multi-Agent Teams Hold Experts Back** — Multi-Agent Teams Hold Experts Back [[Paper]](https://proceedings.mlr.press/v306/pappu26a.html)
- (arXiv 2026) **Scaling Teams or Scaling Time?** — Scaling Teams or Scaling Time? Memory Enabled Lifelong Learning in LLM Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2604.03295)
- (ACL 2025) **Evoagent** — Evoagent: Towards automatic multi-agent generation via evolutionary algorithms [[Paper]](https://doi.org/10.18653/v1/2025.naacl-long.315)
- (COLM 2024) **A Dynamic LLM-Powered Agent Network for Task-Oriented Agent** — A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration [[Paper]](https://proceedings.colm.cc/paper_files/paper/2024/hash/20c66fe874a5271f3275fb1b58448b23-Abstract-Conference.html)
- (arXiv 2026) **MeshHeal** — MeshHeal: Two-Timescale Self-Healing for Gray Failures in Decentralized LLM Agent Networks [[Paper]](https://arxiv.org/abs/2609.29015)
- (arXiv 2026) **CollabFlow** — CollabFlow: Recursive Self-Improvement of Agent Collaboration [[Paper]](https://arxiv.org/abs/2609.38662)

#### Evolution of Improvement Policy

- (ICLR 2025) **ADAS** — Automated Design of Agentic Systems [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/36b7acf6f6010652b3f2a433774a66fe-Abstract-Conference.html)
- (ICML 2024) **Promptbreeder** — Promptbreeder: Self-Referential Self-Improvement via Prompt Evolution [[Paper]](https://proceedings.mlr.press/v235/fernando24a.html)
- (ICLR 2026) **DGM** — Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents [[Paper]](https://arxiv.org/abs/2505.22954)
- (arXiv 2026) **Hyperagents** — Hyperagents [[Paper]](https://neurips.cc/virtual/2026/poster/153670)
- (ICLR 2026) **HGM** — Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/821d20219c2f14850af1b5220f0ed13f-Abstract-Conference.html)
- (EMNLP Findings 2026) **Skill-MAS** — Skill-MAS: Evolving Meta-Skill for Automatic Multi-Agent Systems [[Paper]](https://aclanthology.org/2026.findings-emnlp.1582/)
- (arXiv 2026) **Recursive Self-Improvement in AI** — Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops [[Paper]](https://arxiv.org/abs/2607.07663)


## Benchmarks, Datasets, and Evaluation

### Traditional Multi-Agent Systems

- (AAAI 2026) **FinRpt** — FinRpt: Dataset, Evaluation System and LLM-Based Multi-Agent Framework for Equity Research Report Generation [[Code]](https://github.com/jinsong8/FinRpt)
- (ACL 2026) **JurisCQAD** — From Query to Counsel: Structured Reasoning with a Multi-Agent Framework and Dataset for Legal Consultation [[Paper]](https://arxiv.org/abs/2604.10470v1)
- (ICLR 2026) **EduVisBench** — From EduVisBench to EduVisAgent: A Benchmark and Multi-Agent Framework for Reasoning-Driven Pedagogical Visualization [[Code]](https://github.com/aiming-lab/EduVisBench)
- (ACL Findings 2026) **HACHIMI-1M** — HACHIMI: Scalable and Controllable Student Persona Generation via Orchestrated Agents [[Data]](https://huggingface.co/datasets/sii-research/HACHIMI-1M)
- (ACL Findings 2026) **RoadMap** — RoadMapper: A Multi-Agent System for Roadmap Generation of Solving Complex Research Problems [[Code]](https://github.com/BUPT-Reasoning-Lab/RoadMapper)
- (NeurIPS 2025) **MedAgentBoard** — MedAgentBoard: Benchmarking Multi-Agent Collaboration with Conventional Methods for Diverse Medical Tasks [[Code]](https://github.com/yhzhu99/MedAgentBoard)
- (arXiv 2025) **MASLegalBench** — MASLegalBench: Benchmarking Multi-Agent Systems in Deductive Legal Reasoning [[Code]](https://github.com/HKUST-KnowComp/MASLegalBench)
- (ICLR 2026) **UIS-QA** — UIS-Digger: Towards Comprehensive Research Agent Systems for Real-world Unindexed Information Seeking [[Data]](https://huggingface.co/datasets/UIS-Digger/UIS-QA)
- (AAAI 2026) **RESTOREx** — Mama-Memeia! Multi-Aspect Multi-Agent Collaboration for Depressive Symptoms Identification in Memes [[Paper]](https://arxiv.org/abs/2512.25015v1)
- (arXiv 2026) **AgentHop** — AgentHop: A Diagnostic Benchmark for Agentic Multi-Hop Scientific Question Answering [[Data]](https://huggingface.co/datasets/nlpai-lab/agenthop)
- (arXiv 2026) **CHI-Bench** — CHI-Bench: Can AI Agents Automate End-to-End, Long-Horizon, Policy-Rich Healthcare Workflows? [[Code]](https://github.com/actava-ai/chi-bench)
- (ACL Findings 2026) **Finch** — FINCH: Benchmarking Finance & Accounting across Spreadsheet-Centric Enterprise Workflows [[Data]](https://huggingface.co/datasets/FinWorkBench/Finch)
- (ACL 2026) **ReproduceBench** — AutoReproduce: Automatic AI Experiment Reproduction with Paper Lineage [[Data]](https://huggingface.co/datasets/ai9stars/ReproduceBench)

### Multi-Agent Collaboration

- (arXiv 2026) **MAC-Bench** — MAC-Bench: Benchmarking Multi-Agent Collaboration via Interconnected Tasks [[Paper]](https://arxiv.org/abs/2611.01728)
- (ICML 2026) **MASBench** — MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning through Holistic Orchestration and Controlled Benchmarks [[Data]](https://huggingface.co/datasets/Salesforce/MASBench)
- (arXiv 2026) **OpenDGO** — OpenDGO: Benchmarking Multi-Agent Organizations Across Diverse Application Domains [[Paper]](https://arxiv.org/abs/2610.17143)
- (arXiv 2026) **TeamBench** — TeamBench: Evaluating Agent Coordination under Enforced Role Separation [[Data]](https://huggingface.co/datasets/ybkim95/teambench)
- (ACL 2025) **MultiAgentBench** — MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents [[Code]](https://github.com/MultiagentBench/MARBLE)
- (arXiv 2026) **DPBench** — DPBench: Structural Determinants of Multi-Agent LLM Coordination Under Simultaneous Resource Contention [[Code]](https://github.com/najmulhasan-code/dpbench)
- (COLM 2026) **AgentWorld** — AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs [[Code]](https://github.com/openagents-org/agentworld)
- (EMNLP 2025) **Collab-Overcooked** — Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents [[Code]](https://github.com/KaiSheng-Zheng/Collab-Overcooked)
- (arXiv 2026) **ALEM** — Benchmarking Open-Ended Multi-Agent Coordination in Language Agents [[Code]](https://github.com/alem-world/alem-env)
- (ICML 2026) **ICRL4AHT** — Benchmarking the Limits of In-Context Reinforcement Learning for Ad-Hoc Teamwork [[Code]](https://github.com/AHT-Hub/ICRL4AHT)
- (arXiv 2026) **AgentCollabBench** — AgentCollabBench: Diagnosing When Good Agents Make Bad Collaborators [[Data]](https://huggingface.co/datasets/AgentCollabBench/AgentCollabBench)
- (ICLR 2026) **ManBench** — When Agents "Misremember" Collectively: Exploring the Mandela Effect in LLM-based Multi-Agent Systems [[Code]](https://github.com/bluedream02/Mandela-Effect)
- (arXiv 2026) **MP-Bench** — Rethinking Failure Attribution in Multi-Agent Systems: A Multi-Perspective Benchmark and Evaluation [[Code]](https://github.com/yeonjun-in/MP-Bench)
- (arXiv 2026) **PerspectiveGap** — PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting [[Paper]](https://arxiv.org/abs/2606.08878)

### Multi-Agent Communication

- (arXiv 2026) **OpenMAS-GCom** — OpenMAS-GCom: A Diagnostic Benchmark for Graph-Enhanced Multi-Agent Systems [[Paper]](https://arxiv.org/abs/2609.21527v1)
- (ICML 2026) **ProtocolBench** — ProtocolBench: Which LLM MultiAgent Protocol to Choose? [[Code]](https://github.com/ulab-uiuc/AgentProtocols)
- (ICML 2026) **HiddenBench** — Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs [[Data]](https://huggingface.co/datasets/YuxuanLi1225/HiddenBench)
- (ACL 2026) **SILO-Bench** — SILO-Bench: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems [[Code]](https://github.com/jwyjohn/acl26-silo-bench)
- (arXiv 2026) **SANZARU** — SANZARU: Benchmarking Protocol Formation under Epistemic and Communication Asymmetry [[Code]](https://github.com/markli404/sanzaru-benchmark)

### Multi-Agent Evolution

- (arXiv 2026) **MAS-PromptBench** — MAS-PromptBench: When Does Prompt Optimization Improve Multi-Agent LLM Systems? [[Code]](https://github.com/juyangbai/MAS-PromptBench)
- (arXiv 2026) **EvoHarnessBench** — EvoHarnessBench: Can Your Agents Keep Pace with an Evolving Harness? [[Data]](https://huggingface.co/collections/ZixuanKe/evoharnessbench)
- (EMNLP Findings 2026) **EvoAgentBench** — EvoAgentBench: Benchmarking Agent Self-Evolution via Ability Transfer [[Paper]](https://arxiv.org/abs/2607.05202)
- (arXiv 2026) **SEA-Eval** — SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment [[Paper]](https://arxiv.org/abs/2604.08988)
- (arXiv 2026) **AgentStream** — AgentStream: How Well Do Self-Evolving LLM Agents Perform Under Streaming Tasks? [[Paper]](https://arxiv.org/abs/2608.00155)


## Applications of Multi-Agent Collaboration

### Software Engineering and IT Operations

- (ACL 2025) **DocAgent** — DocAgent: A Multi-Agent System for Automated Code Documentation Generation [[Paper]](https://arxiv.org/abs/2504.08725)
- (ICML 2025) **AutoML-Agent** — AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML [[Paper]](https://proceedings.mlr.press/v267/trirat25a.html)
- (ICLR 2026) **CoAct-1** — CoAct-1: Computer-Using Multi-Agent System with Coding Actions [[Paper]](https://arxiv.org/abs/2508.03923)
- (AAAI 2026) **IMBIA/Adv-IMBIA** — Shadows in the Code: Exploring the Risks and Defenses of LLM-based Multi-Agent Software Development Systems [[Paper]](https://doi.org/10.1609/aaai.v40i44.41134)

### Scientific Discovery and Laboratory Automation

- (ICLR 2026) **CellAgent** — CellAgent: LLM-Driven Multi-Agent Framework for Natural Language-Based Single-Cell Analysis [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7c482acecdd1b3386a3a11acc536a22a-Abstract-Conference.html)
- (ICLR 2026) **MAC-AMP** — MAC-AMP: A Closed-Loop Multi-Agent Collaboration System for Multi-Objective Antimicrobial Peptide Design [[Paper]](https://openreview.net/pdf?id=iW1zfncsbc)
- (ICLR 2026) **ChemMAS** — From What to Why: A Multi-Agent System for Evidence-Based Chemical Reaction Condition Reasoning [[Paper]](https://arxiv.org/abs/2509.23768)
- (ACL 2026) **AutoReproduce** — AutoReproduce: Automatic AI Experiment Reproduction with Paper Lineage [[Paper]](https://aclanthology.org/2026.acl-long.1001/)
- (ICLR 2026) **AI4S low-code platform** — AI-for-Science Low-code Platform with Bayesian Adversarial Multi-Agent Framework [[Paper]](https://openreview.net/pdf?id=Cug26Y0RlT)
- (arXiv 2026) **Agon** — Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy [[Paper]](https://arxiv.org/abs/2606.24177)
- (arXiv 2026) **AutoNumerics** — AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing [[Paper]](https://arxiv.org/abs/2602.17607)
- (arXiv 2026) **AutoSR** — AutoSR: Automatic Symbolic Regression by Searching Research States [[Paper]](https://arxiv.org/abs/2608.16876)

### Healthcare and Clinical Support

- (AAAI 2026) **LungNoduleAgent** — LungNoduleAgent: A Collaborative Multi-Agent System for Precision Diagnosis of Lung Nodules [[Paper]](https://doi.org/10.1609/aaai.v40i35.40225)
- (AAAI 2026) **MedLA** — MedLA: A Logic-Driven Multi-Agent Framework for Complex Medical Reasoning with Large Language Models [[Paper]](https://doi.org/10.1609/aaai.v40i2.37052)
- (ICLR 2026) **MMedAgent-RL** — MMedAgent-RL: Optimizing Multi-Agent Collaboration for Multimodal Medical Reasoning [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/83e25d16305255ae61e2cfb34639e177-Abstract-Conference.html)
- (ICML 2026) **HetMedAgent** — Why Specialist Models Still Matter: A Heterogeneous Multi-Agent Paradigm for Medical Artificial Intelligence [[Paper]](https://proceedings.mlr.press/v306/wang26cb.html)

### Enterprise Workflows and Digital Organizations

- (AAAI 2026) **FinRpt** — FinRpt: Dataset, Evaluation System and LLM-Based Multi-Agent Framework for Equity Research Report Generation [[Paper]](https://ojs.aaai.org/index.php/AAAI/article/view/37014)
- (arXiv 2025) **Parallel adaptive framework** — Parallelism Meets Adaptiveness: Scalable Documents Understanding in Multi-Agent LLM Systems [[Paper]](https://openreview.net/forum?id=363T05eYLh)
- (arXiv 2025) **Thucy** — Thucy: An LLM-based Multi-Agent System for Claim Verification across Relational Databases [[Paper]](https://openreview.net/forum?id=d6Cyd8fzBj)
- (ACL Findings 2026) **MATA** — MATA: Multi-Agent Framework for Reliable and Flexible Table Question Answering [[Paper]](https://arxiv.org/abs/2602.09642)
- (ACL 2026) **SpreadsheetAgent** — Towards Robust Real-World Spreadsheet Understanding with Multi-Agent Multi-Format Reasoning [[Paper]](https://doi.org/10.18653/v1/2026.acl-long.86)

### General-Purpose Digital Agents and Personal Automation

- (arXiv 2024) **Magentic-One** — Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks [[Paper]](https://arxiv.org/abs/2411.04468)
- (AAAI 2026) **EcoAgent** — EcoAgent: An Efficient Device-Cloud Collaborative Multi-Agent Framework for Mobile Automation [[Paper]](https://doi.org/10.1609/aaai.v40i35.40230)
- (ICLR 2026) **UIS-Digger** — UIS-Digger: Towards Comprehensive Research Agent Systems for Real-world Unindexed Information Seeking [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/file/440a34859a9ba4cc59d415aa435f5568-Paper-Conference.pdf)
- (ICLR 2026) **ATLAS** — ATLAS: Constraints-Aware Multi-Agent Collaboration for Real-World Travel Planning [[Paper]](https://arxiv.org/abs/2509.25586)

### Social and Economic Simulation

- (UIST 2023) **Generative Agents** — Generative Agents: Interactive Simulacra of Human Behavior [[Paper]](https://doi.org/10.1145/3586183.3606763)
- (ICML 2025) **ResearchTown** — ResearchTown: Simulator of Human Research Community [[Paper]](https://proceedings.mlr.press/v267/yu25i.html)
- (ICML 2026) **EduMirror** — EduMirror: Modeling Educational Social Dynamics with Value-driven Multi-agent Simulation [[Paper]](https://proceedings.mlr.press/v306/lin26aq.html)
- (ICML 2024) **NegotiationArena** — How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis [[Paper]](https://proceedings.mlr.press/v235/bianchi24a.html)
- (arXiv 2024) **Market-collusion simulation** — Strategic Collusion of LLM Agents: Market Division in Multi-Commodity Competitions [[Paper]](https://arxiv.org/abs/2410.00031)

## Citation

If you find this repository useful, please cite the accompanying survey:

```bibtex
@misc{fu2026collaborativeintelligenceroadmapmultiagent,
      title={Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration},
      author={Yuanyu Fu and Ruicheng Ma and Yuyuan Feng and Nanqing Wang and Chenyang Wang and Changrui Zhang and Haoyu Dou and Yilin Xiao and Juan Chen and Jiapu Wang and Cunquan Qu and Qi Wang and Xin Wang and Xiao Huang and Qinggang Zhang and Yi Chang},
      year={2026},
      eprint={2612.11426},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2612.11426},
}
```

## Acknowledgments

This list is maintained by the authors and community contributors. We thank the authors of all referenced works and resources.
