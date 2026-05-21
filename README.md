# Awesome Agent Systems and Crowdsourcing

This repository tracks the evolution from classical crowdsourced databases and human computation systems toward modern open-world agentic execution systems.

It covers probabilistic crowd operators, adaptive task routing, hybrid human-AI execution, capability marketplaces, procedural service composition, and decentralized agent infrastructures.

The central thread is:

> human worker as a probabilistic operator -> crowd integrated into query execution -> uncertain operator semantics -> dynamic worker selection -> machine-first with human fallback -> capability as callable operator -> LLM agents invoke external capabilities -> open-world capability routing.

This is not a generic crowdsourcing list and not a generic agents list. It is a map of the "nails" that hold together the historical transition from crowdsourced human computation to modern agent execution networks.

The direction crosses three research communities:

- crowdsourcing databases: SIGMOD, VLDB, ICDE
- multi-agent systems and orchestration
- agent infrastructure, provenance, and workflow systems

The search discipline is important. Do not search only for broad phrases such as "agent collaboration"; that route quickly collapses into application papers. Search by problem abstraction instead.

Core queries:

- declarative crowdsourcing database
- crowd query optimization
- human-in-the-loop database systems
- multi-agent orchestration provenance
- workflow transaction semantics
- capability routing
- service composition distributed systems
- agent provenance execution trace
- stateful agent workflow consistency

## First Nails

These are the first papers and tutorials to read because they define the database/systems shape of the problem: cost, latency, uncertainty, quality, and execution planning.

| Work | Community | Nail |
| --- | --- | --- |
| [CrowdDB: Query Processing with the VLDB Crowd](https://www.vldb.org/pvldb/vol4/p1387-feng.pdf) | VLDB / crowdsourced DB | SQL and query execution extended with crowd-powered operators. |
| [Deco: A System for Declarative Crowdsourcing](https://dl.acm.org/doi/10.14778/2367502.2367555) | VLDB / crowdsourced DB | Declarative query semantics over stored data and crowd-computed data under latency, cost, and uncertainty. |
| [CrowdOp: Query Optimization for Declarative Crowdsourcing Systems](https://www.comp.nus.edu.sg/~ooibc/crowdop.pdf) | DB query optimization | Cost-based crowd query optimization balancing monetary cost and latency. |
| [Crowdsourcing Database Systems: Overview and Challenges](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/icde19-tutorial.pdf) | ICDE tutorial | Systematizes crowd-powered operators, truth inference, assignment, answer reasoning, and latency reduction. |

Adjacent systems anchors:

| Work | Community | Nail |
| --- | --- | --- |
| [Sagas](https://doi.org/10.1145/38713.38742) | database transactions | Long-running distributed work needs compensation semantics, not only ACID rollback. |
| [W3C PROV-DM](https://www.w3.org/TR/prov-dm/) | provenance systems | Standard model for entities, activities, agents, and derivation traces. |

## Core Mapping

The repository is organized around the following abstraction transfer:

| Crowdsourcing DB term | Agent execution network term |
| --- | --- |
| human worker | agent capability provider |
| crowd selection | ability routing |
| worker quality estimation | capability reliability |
| query planning | agent workflow orchestration |
| truth inference | execution validation |
| task latency | capability invocation latency |
| crowd marketplace | capability marketplace |
| crowd answer provenance | agent execution trace provenance |
| worker behavior drift | capability behavior evolution |

The real problem is not generic multi-agent collaboration. The database/systems problem is:

> capability selection, execution provenance, state consistency, and behavior evolution in open capability networks.

## Literature Graph Categories

Use these buckets when adding papers. They are intended to keep the graph systems-oriented instead of application-oriented.

- Crowdsourcing DB: declarative crowd queries, crowd operators, cost/latency/quality optimization.
- Workflow provenance: execution traces, lineage, reproducibility, provenance query models.
- Agent orchestration: planning, tool invocation, multi-agent delegation, workflow control.
- Capability routing: provider selection under uncertainty, capability discovery, non-stationary routing.
- Transaction semantics: state consistency, compensation, idempotence, exactly-once or at-least-once execution.
- Economic coordination: marketplaces, incentives, pricing, strategic providers, Sybil/deception risks.
- Memory/provenance systems: agent memory, audit logs, durable context, versioned execution records.

## Roadmap

### 1. Human Computation Foundations

Core idea: **human worker as probabilistic operator**.

This stage treats humans as callable computation units for tasks that machines cannot reliably solve. The key abstraction is not yet a database operator or an agent tool; it is a human judgment process exposed through games, markets, or web interfaces.

| Year | Work | Why it matters |
| --- | --- | --- |
| 2004 | [Labeling Images with a Computer Game](https://doi.org/10.1145/985692.985733) / ESP Game | Establishes games with a purpose: human cognition becomes a scalable computation substrate. |
| 2005 | [Human Computation](https://doi.org/10.1109/MC.2005.434) | Names the field and frames humans as processors for hard AI problems. |
| 2005 | [Amazon Mechanical Turk](https://www.mturk.com/) | Turns human work into an API-like market primitive. |
| 2008 | [Crowdsourcing User Studies with Mechanical Turk](https://doi.org/10.1145/1357054.1357127) | Makes MTurk a reusable experimental infrastructure for HCI and data collection. |
| 2010 | [TurKit: Human Computation Algorithms on Mechanical Turk](https://doi.org/10.1145/1866029.1866040) | Introduces crash-and-rerun programming for crowd workflows. |
| 2011 | [Crowdsourcing Systems on the World-Wide Web](https://doi.org/10.1145/1924421.1924442) | Surveys the system design space for web-scale crowd computation. |
| 2011 | [Human Computation: A Survey and Taxonomy of a Growing Field](https://doi.org/10.1145/1978942.1979148) | Gives the field a durable taxonomy across games, markets, and social systems. |
| 2015 | [A U.S. Research Roadmap for Human Computation](https://arxiv.org/abs/1505.07096) | Connects early crowd systems to long-term research agendas. |
| 2016 | [Human-as-a-Service: Growth in Human Service Ecosystem](https://s2.smu.edu/~jiazhang/Papers/JiaZhang-HumanAsService.pdf) | Makes explicit the service-computing view of humans as online capability providers. |

Representative systems: ESP Game, reCAPTCHA, Mechanical Turk, TurKit, Jabberwocky.

### 2. Crowdsourced Databases

Core idea: **crowd integrated into query execution**.

This stage inserts humans into database execution plans. A crowd worker is no longer just a remote annotator; the worker becomes part of selection, join, comparison, entity resolution, and data acquisition operators.

| Year | Work | Why it matters |
| --- | --- | --- |
| 2011 | [CrowdDB: Answering Queries with Crowdsourcing](https://doi.org/10.1145/1989323.1989331) | Extends SQL and query execution with crowd-powered operators. |
| 2011 | Crowdsourced Databases: Query Processing with People / Qurk | Frames relational query processing over human microtasks. |
| 2011 | [Human-powered Sorts and Joins](https://arxiv.org/abs/1109.6881) | Studies human comparison as a physical query operator. |
| 2012 | [CrowdScreen: Algorithms for Filtering Data with Humans](https://doi.org/10.1145/2213836.2213878) | Optimizes human predicate evaluation under cost and error. |
| 2012 | [Deco: A System for Declarative Crowdsourcing](https://www.vldb.org/pvldb/vol5/p1990_hyunjungpark_vldb2012.pdf) | Builds a declarative crowd-data system with push-pull execution. |
| 2012 | [CrowdOp: Query Optimization for Declarative Crowdsourcing Systems](https://www.comp.nus.edu.sg/~ooibc/crowdop.pdf) | Introduces cost-based optimization for crowd-powered query plans under latency and monetary cost. |
| 2012 | CrowdER: Crowdsourcing Entity Resolution | Treats entity resolution as a crowd-assisted database primitive. |
| 2013 | Crowdsourced Top-k and Maximum Queries | Studies ranking and max discovery when comparison is delegated to people. |
| 2014 | CrowdFill: Collecting Structured Data from the Crowd | Turns crowd input into structured relation completion. |
| 2019 | [Crowdsourcing Database Systems: Overview and Challenges](https://dbgroup.cs.tsinghua.edu.cn/ligl/papers/icde19-tutorial.pdf) | Tutorial-level synthesis of crowd operators, task assignment, truth inference, answer reasoning, and latency reduction. |

Representative systems: CrowdDB, Qurk, Deco, CrowdScreen, CrowdER, CrowdFill.

### 3. Probabilistic Crowd Modeling

Core idea: **uncertain operator semantics**.

Once people are operators, their outputs cannot be treated as deterministic. This stage models worker reliability, task difficulty, truth inference, redundancy, adversarial behavior, and latent ground truth.

| Year | Work | Why it matters |
| --- | --- | --- |
| 1979 | [Dawid-Skene: Maximum Likelihood Estimation of Observer Error-Rates](https://doi.org/10.2307/2346806) | The classical EM model for inferring truth from noisy observers. |
| 1994 | Inferring Ground Truth from Subjective Labelling of Venus Images | Early probabilistic treatment of multiple subjective labelers. |
| 2008 | [Get Another Label?](https://doi.org/10.1145/1401890.1401965) | Shows when repeated noisy labeling improves data and model quality. |
| 2009 | GLAD: Generative Model of Labels, Abilities, and Difficulties | Jointly models worker ability and item difficulty. |
| 2010 | [Learning From Crowds](https://jmlr.org/papers/v11/raykar10a.html) | Learns classifiers directly from multiple noisy annotators. |
| 2010 | [The Multidimensional Wisdom of Crowds](https://vision.ucsd.edu/publications/2010/multidimensional-wisdom-crowds) | Moves beyond scalar worker reliability to richer worker/task structure. |
| 2010 | Quality Management on Amazon Mechanical Turk | Practical quality-control design for real crowd marketplaces. |
| 2011 | Iterative Learning for Reliable Crowdsourcing Systems | Provides scalable inference and task assignment ideas for noisy labels. |
| 2014 | Spectral Methods Meet EM for Crowdsourcing | Connects spectral initialization and EM for crowd label aggregation. |
| 2017 | [Truth Inference in Crowdsourcing: Is the Problem Solved?](https://www.vldb.org/pvldb/vol10/p541-zheng.pdf) | Benchmarks truth-inference algorithms and shows no method dominates across datasets. |

Key modeling variables:

- worker reliability
- task difficulty
- answer ambiguity
- redundancy budget
- incentive compatibility
- adversarial or spam behavior

### 4. Adaptive Task Routing

Core idea: **dynamic worker selection**.

The system stops asking "what is the best aggregate label?" and starts asking "which worker should be asked next, for which task, at what time, and under which budget or latency constraint?"

| Year | Work | Why it matters |
| --- | --- | --- |
| 2008 | [Get Another Label?](https://ipeirotis.org/publication/get-another-label-improving-data-quality-and-data-mining-using-multiple-noisy-labelers/) | Introduces selective relabeling as an acquisition policy. |
| 2011 | [Active Learning from Crowds](https://icml.cc/2011/papers/596_icmlpaper.pdf) | Combines active learning with multiple imperfect annotators. |
| 2011 | Crowds in Two Seconds | Makes latency a first-class variable for real-time crowd interfaces. |
| 2012 | Online Task Assignment in Crowdsourcing Markets | Formalizes online matching between workers and tasks. |
| 2013 | [Adaptive Task Assignment for Crowdsourced Classification](https://proceedings.mlr.press/v28/ho13.html) | Gives near-optimal adaptive assignment for heterogeneous workers and tasks. |
| 2013 | Optimistic Knowledge Gradient for Budget Allocation in Crowdsourcing | Uses sequential decision policies to allocate crowd budget. |
| 2014 | [Efficient Crowdsourcing of Unknown Experts Using Bounded Multi-Armed Bandits](https://doi.org/10.1016/j.artint.2014.04.005) | Models expert sourcing as budgeted exploration and exploitation. |
| 2015+ | Spatial and mobile crowdsourcing task assignment | Adds location, time windows, and availability to routing. |

Routing dimensions:

- active learning
- bandit routing
- latency-aware assignment
- budget-aware redundancy
- skill-aware worker selection
- online matching under uncertainty

### 5. Hybrid Human-AI Systems

Core idea: **machine-first, human fallback**.

This stage changes the control loop. The system can first attempt automation, then call humans when confidence, context, or ambiguity requires it. The boundary between crowd workflow and AI workflow becomes fluid.

| Year | Work | Why it matters |
| --- | --- | --- |
| 2010 | [Soylent: A Word Processor with a Crowd Inside](https://hci.stanford.edu/publications/2010/soylent/soylent-uist2010.pdf) | Embeds crowd labor inside an end-user application. |
| 2010 | [VizWiz: Nearly Real-Time Answers to Visual Questions](https://doi.org/10.1145/1866029.1866080) | Uses crowds as low-latency perception services. |
| 2011 | [CrowdForge: Crowdsourcing Complex Work](https://research.google/pubs/crowdforge-crowdsourcing-complex-work/) | Decomposes complex work into crowd-executable workflows. |
| 2012 | Legion: Synchronous Crowd-Powered Interfaces | Lets crowds control existing interfaces in real time. |
| 2013 | [Chorus: A Crowd-Powered Conversational Assistant](https://research.ibm.com/publications/chorus-a-crowd-powered-conversational-assistant) | Creates a single conversational agent from multiple crowd workers. |
| 2014 | Flash Teams | Assembles expert crowds into elastic teams for complex work. |
| 2015 | Zensors | Combines computer vision and human fallback for deployable sensing. |
| 2017 | Evorus | Studies how crowd-powered conversational systems can be gradually automated. |

Representative systems: Soylent, VizWiz, CrowdForge, Legion, Chorus, Flash Teams, Zensors, Evorus.

### 6. Service-Oriented Execution

Core idea: **capability as callable operator**.

This stage generalizes from "call a human" to "call an external capability." Microservices, serverless functions, semantic web services, workflow engines, and orchestration systems make capabilities addressable, composable, monitored, and replaceable.

| Year | Work | Why it matters |
| --- | --- | --- |
| 1987 | [Sagas](https://doi.org/10.1145/38713.38742) | Establishes compensation-based recovery for workflows whose steps cannot simply be rolled back. |
| 1999 | Open Agent Architecture | Early open multi-agent service architecture with delegated capabilities. |
| 2002 | BPEL / workflow orchestration standards | Makes service composition a durable enterprise abstraction. |
| 2004 | OWL-S and Semantic Web Services | Adds machine-readable service descriptions and composition semantics. |
| 2004 | Taverna Workbench / scientific workflow systems | Establishes reusable workflows over distributed computational services. |
| 2004 | QoS-Aware Middleware for Web Services Composition | Introduces quality-aware service selection and composition. |
| 2005 | Pegasus Workflow Management System | Executes distributed scientific workflows with planning and provenance. |
| 2013 | [PROV-DM: The PROV Data Model](https://www.w3.org/TR/prov-dm/) | Standardizes provenance records across entities, activities, agents, and derivations. |
| 2014+ | Microservices architecture | Normalizes decomposed capabilities behind network APIs. |
| 2014 | AWS Lambda / Function-as-a-Service lineage | Turns computation into short-lived callable units. |
| 2016 | Apache Airflow | Popularizes DAG-oriented workflow orchestration in data systems. |
| 2019 | Serverless Computing: One Step Forward, Two Steps Back | Critically analyzes the architecture and limitations of serverless execution. |

Bridge to agents:

- crowd task -> service call
- worker pool -> provider pool
- answer aggregation -> result validation
- worker reliability -> service reliability
- task routing -> capability routing

### 7. Agentic Execution Systems

Core idea: **LLM agents invoke external capabilities**.

This stage puts an LLM into the routing and control loop. The agent can reason, choose tools, call APIs, inspect observations, revise plans, and coordinate with other agents or external runtimes.

| Year | Work | Why it matters |
| --- | --- | --- |
| 2021 | WebGPT | Uses language models to browse and cite external web evidence. |
| 2022 | MRKL Systems | Proposes modular neuro-symbolic routing across expert tools. |
| 2022 | SayCan | Grounds language-model planning in affordance/value functions. |
| 2022 | [ReAct](https://arxiv.org/abs/2210.03629) | Interleaves reasoning traces with actions against tools or environments. |
| 2023 | [Toolformer](https://arxiv.org/abs/2302.04761) | Trains language models to decide when and how to call tools. |
| 2023 | HuggingGPT | Uses an LLM to route tasks across model/tool capabilities. |
| 2023 | Gorilla | Trains models for API-call generation and tool use. |
| 2023 | ToolLLM / ToolBench | Builds datasets and benchmarks for tool-use learning. |
| 2023 | Voyager | Shows lifelong tool-using agents in an open-ended environment. |
| 2023 | AutoGen | Frames multi-agent conversation as a programmable execution pattern. |
| 2023 | AgentBench / GAIA | Benchmarks agents on multi-step, tool-mediated tasks. |
| 2024 | SWE-agent / OSWorld | Pushes agentic execution into software engineering and desktop environments. |
| 2024 | [Model Context Protocol](https://modelcontextprotocol.io/specification/2024-11-05/index) | Standardizes how AI applications expose and consume tools, resources, and prompts. |
| 2025 | [Agent2Agent Protocol](https://google-a2a.github.io/A2A/specification/) | Standardizes agent-to-agent interoperability and task exchange. |

Representative primitives:

- tool schema
- action selection
- observation feedback
- memory/context
- multi-agent delegation
- protocol-mediated capability discovery

### 8. Open-World Capability Routing

Core idea: **non-stationary execution semantics**.

This is the modern problem space. The provider is no longer a stable human worker in a bounded platform. It may be a model, tool server, API, remote agent, organization, marketplace provider, or decentralized service. Its behavior can drift over time, depend on context, change with version updates, and interact with other capabilities.

The classical crowd model asks:

```math
P(y \mid x, w_i)
```

That is: given input `x` and worker `w_i`, what is the probability of output `y`?

The open-world agent execution model asks:

```math
P_t(y \mid x, a_i, h_i)
```

That is: at time `t`, given input `x`, capability or agent `a_i`, and execution history/context `h_i`, what is the probability of output `y`?

The evolution is:

```text
worker uncertainty
  -> capability uncertainty
  -> evolving semantic uncertainty
```

Key research anchors:

| Area | Work | Why it matters |
| --- | --- | --- |
| Concept drift | Widmer & Kubat; Gama et al. survey | Models changing input-output behavior over time. |
| Non-stationary bandits | Garivier & Moulines; Besbes, Gur & Zeevi | Handles changing reward distributions under online selection. |
| Provenance | Buneman, Khanna & Tan; Simmhan et al. survey | Tracks where outputs, data, and transformations came from. |
| Documentation | Datasheets for Datasets; Model Cards; Data Statements; FactSheets | Gives versioned behavioral claims about datasets, models, and services. |
| Trust and reputation | EigenTrust; Jøsang et al. survey | Provides foundations for decentralized provider reliability. |
| QoS-aware service selection | Zeng et al.; semantic web service composition | Optimizes provider choice under cost, latency, and quality constraints. |
| Agent protocols | MCP, A2A, OpenAPI, tool schemas | Turns capability invocation and discovery into protocol-level infrastructure. |
| Agent workflow provenance | [PROV-AGENT](https://arxiv.org/abs/2508.02866) | Extends provenance thinking to AI agent interactions and agentic workflow traces. |
| Agent marketplaces | [Agent Bazaar](https://arxiv.org/abs/2605.17698) | Treats multi-agent ecosystems as economic coordination systems with provider incentives and market structure. |
| Multi-agent coordination | [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/html/2501.06322v1) | Surveys coordination mechanisms, useful as background but not the central problem abstraction. |

Open-world routing variables:

- capability drift
- provenance
- versioned behavior
- decentralized provider selection
- non-stationary execution semantics
- tool and provider reputation
- contextual capability validity
- adversarial or compromised tools
- cross-agent delegation risk
- reproducibility across time and providers
- workflow state consistency
- transaction and compensation semantics
- economic incentives of capability providers

## Open Problems

### From Worker Reliability to Capability Reliability

Crowdsourcing models estimate whether a worker is reliable. Agent execution systems need to estimate whether a capability remains reliable under changing context, tool versions, model updates, provider incentives, and hidden dependencies.

Open question:

```math
\theta_{a,t} = f(\text{version}, \text{provider}, \text{context}, \text{history}, \text{policy}, \text{environment})
```

How should systems estimate and update `theta` when the capability itself may change?

### From Truth Inference to Execution Inference

Crowd systems infer latent truth from noisy labels. Agent systems must infer whether an execution result is valid, complete, safe, reproducible, and compatible with downstream goals.

This requires moving beyond label aggregation into:

- outcome validation
- procedural trace validation
- source and tool provenance
- replayability
- semantic regression tests
- uncertainty propagation across composed capabilities

### From Task Assignment to Capability Routing

Classical task assignment chooses workers for tasks. Agentic systems choose among tools, APIs, models, agents, and service providers.

The routing policy must optimize:

```math
\arg\max_{a_i} \mathbb{E}[U(y, c, l, r, s) \mid x, a_i, h_i, t]
```

where utility may depend on output quality `y`, cost `c`, latency `l`, reliability `r`, and safety `s`.

### From Static Semantics to Versioned Semantics

Crowdsourced databases assume an operator has a relatively stable meaning. Open-world capabilities can change:

- the model is updated
- the API contract changes
- the tool has a new dependency
- the provider changes policy
- the environment changes
- the same prompt/tool call no longer has the same behavior

This suggests a need for versioned semantic contracts:

```text
capability = interface + behavior distribution + provenance + version + evaluation trace
```

### From Centralized Platforms to Decentralized Execution Networks

Mechanical Turk centralizes workers, payment, and reputation. Modern agent networks may be decentralized across providers, organizations, local tools, hosted services, and peer agents.

Open questions:

- How should capability reputation propagate?
- How should routing account for unknown providers?
- How should failures be attributed across composed agents?
- How should agents negotiate trust and delegation?
- How should capability markets expose measurable behavioral contracts?

### From Agent Collaboration to Systems Semantics

The target problem should not be framed as "multi-agent collaboration" in the broad application sense. A tighter systems framing is:

```text
open capability network =
  provider selection
  + execution provenance
  + state consistency
  + versioned behavior
  + incentive-aware routing
```

This brings the topic back to database and systems questions:

- What is the logical plan for an agent workflow?
- What is the physical plan over providers, tools, and agents?
- What statistics does the planner need?
- What is the cost model?
- What is the failure model?
- What provenance is sufficient for audit and replay?
- What state consistency guarantees are feasible across non-owned capabilities?
- How does the planner adapt when provider behavior drifts?

## Reading Order

For newcomers, read in this order:

1. Human computation: ESP Game, Human Computation, Mechanical Turk, TurKit.
2. Crowdsourced databases: CrowdDB, Qurk, Deco, CrowdScreen.
3. Probabilistic modeling: Dawid-Skene, GLAD, Raykar, Truth Inference survey.
4. Adaptive routing: Get Another Label, Active Learning from Crowds, Adaptive Task Assignment.
5. Hybrid systems: Soylent, VizWiz, Legion, Chorus.
6. Service execution: OWL-S, QoS-aware service composition, workflow orchestration, serverless.
7. Agent execution: ReAct, Toolformer, HuggingGPT, Gorilla, AutoGen, MCP, A2A.
8. Open-world routing: concept drift, non-stationary bandits, provenance, model cards, capability reputation.

## Contribution Criteria

Add a paper, system, benchmark, protocol, or dataset only if it helps explain one of these transitions:

- human as computation
- crowd as query operator
- noisy worker as probabilistic source
- routing under worker/task uncertainty
- human-AI fallback and handoff
- capability as callable service
- LLM as capability router
- open-world capability uncertainty

Each entry should include:

- title
- year
- link
- category
- one-sentence reason it is a historical or conceptual nail

## Minimal Bibliography Backlog

Papers and systems to expand into dedicated notes:

- CAPTCHA and reCAPTCHA
- Games with a Purpose
- Jabberwocky
- PlateMate
- CrowdFlower/Figure Eight quality-control practices
- CrowdTruth
- CrowdScale / CrowdSynth / CrowdGraph lines of work
- Human-in-the-loop machine learning surveys
- Flash Teams and Foundry
- Evorus and long-running crowd assistants
- Semantic web service composition
- QoS-aware service selection
- Serverless workflow systems
- MRKL, ReAct, Toolformer, HuggingGPT, Gorilla, ToolLLM
- AgentBench, GAIA, OSWorld, SWE-agent
- MCP security, tool poisoning, and malicious tool behavior
- A2A interoperability and decentralized agent routing
