# Intelligent Attack Path Discovery and TTP Execution

An explainable, state-aware framework for discovering feasible attack paths between components inside a single, in-scope virtual machine and mapping meaningful transitions to MITRE ATT&CK tactics and techniques.

> **Project status:** Initial planning. The architecture and modules below describe the proposed design. Implementation and evaluation results will be documented as they are completed.

## 1. Problem Statement

Traditional attack-path analysis often focuses on movement between hosts across a network. This project investigates attack-path discovery at a finer level: **within one virtual machine**. Applications, services, software packages, libraries, users, permissions, credentials, configurations, and vulnerabilities can form relationships that enable chained security risks.

The goal is to identify and rank feasible sequences of component-level transitions from an initial state to a defined test objective. Each proposed step should be explainable, supported by evidence, and checked against its prerequisites before it is treated as feasible.

## 2. Objectives

- Discover relevant components and security relationships inside an authorized VM.
- Identify vulnerabilities, weak configurations, permission relationships, and lab credential exposure that may enable transitions.
- Build a component-level knowledge graph representing the VM's security state.
- Discover candidate paths using graph reasoning and an intelligent planning or ranking method.
- Map meaningful transitions to relevant MITRE ATT&CK tactics and techniques.
- Validate prerequisites and track state changes as the investigation progresses.
- Explain each path with evidence, assumptions, prerequisites, expected outcomes, and defensive breakpoints.
- Evaluate the approach on controlled scenarios, including VM configurations not used during development.

## 3. Scope

The initial scope is a **single, isolated, authorized virtual machine**. The framework focuses on relationships among:

- Applications, services, packages, libraries, and dependencies
- Users, groups, service accounts, and privileges
- Files, resources, and access permissions
- Credentials intentionally seeded for lab testing
- Vulnerabilities and insecure configurations
- MITRE ATT&CK techniques and non-production test objectives

A path step does not need to be CVE-based. Access-control weaknesses, exposed test credentials, insecure service configurations, and native capabilities may also create transitions.

## 4. Proposed Orchestration Architecture

A central orchestrator coordinates independent workers and maintains a shared investigation state.

```mermaid
flowchart TB
    A[Analyst / Authorized VM] --> O[Central Orchestrator]
    subgraph Control_Plane[Control Plane]
      O --> S[Scope and Safety Controller]
      O <--> W[Workflow State Store]
    end
    subgraph Discovery[Discovery Workers]
      O --> D1[VM Component Discovery]
      O --> D2[Vulnerability and Configuration Analysis]
      D1 --> N[Evidence Normalization]
      D2 --> N
    end
    subgraph Reasoning[Intelligence and Planning]
      N --> G[Component Knowledge Graph]
      G --> P[Attack Path Planner]
      P <--> AI[AI-based Path Analysis / Ranking]
      P --> V[Prerequisite and State Validator]
      V --> T[MITRE ATT&CK Mapper]
    end
    subgraph Validation[Controlled Validation]
      T --> AP[Execution Approval and Allow-list]
      AP --> X[Isolated Validation Worker]
      X --> R[Result Observer]
      R --> W
      W --> O
    end
    subgraph Outputs[Results]
      T --> OUT[Path Visualization and Risk Report]
      R --> OUT
      OUT --> FIX[Defensive Recommendations]
    end
```

### Main modules

| Module | Responsibility |
|---|---|
| Central Orchestrator | Coordinates workers, controls execution order, and manages the investigation lifecycle. |
| Scope and Safety Controller | Enforces the authorized VM boundary and approved-action policy. |
| VM Component Discovery | Collects component and configuration facts from the VM. |
| Vulnerability and Configuration Analysis | Correlates discovered software and settings with known weaknesses. |
| Evidence Normalization | Converts worker output into a consistent, traceable format. |
| Component Knowledge Graph | Stores components, relationships, evidence, and security context. |
| Attack Path Planner | Generates candidate paths through the component graph. |
| AI-based Path Analysis / Ranking | Helps prioritize candidate transitions or paths; the learning method remains to be finalized. |
| Prerequisite and State Validator | Rejects transitions whose required conditions are not established in the current state. |
| MITRE ATT&CK Mapper | Associates meaningful transitions with relevant tactics and techniques. |
| Isolated Validation Worker | Runs only explicitly approved validation actions in the lab. |
| Result Observer | Records outcomes and updates the investigation state. |
| Reporting | Presents ordered paths, evidence, uncertainty, risk, and defensive breakpoints. |

## 5. Proposed Workflow

1. Select the authorized VM and verify scope and isolation.
2. Discover installed software, services, users, groups, permissions, files, and relevant configuration.
3. Identify known vulnerabilities and potentially risky configurations.
4. Normalize discovery results while preserving evidence provenance.
5. Construct or update the component knowledge graph.
6. Generate candidate component-level paths from the current state to the test objective.
7. Use the selected intelligent method to analyze or rank candidate paths.
8. Check each transition's prerequisites against the current state.
9. Map meaningful transitions to MITRE ATT&CK tactics and techniques.
10. Where explicitly approved, validate selected actions in the isolated lab and record the result.
11. Update the state and re-plan when new evidence or validation results change what is reachable.
12. Produce an explainable attack-path report and defensive recommendations.

## 6. Component Knowledge Graph

### Node types

- **Software:** applications, services, packages, and libraries.
- **Identity:** users, groups, and service accounts.
- **Resource:** files, directories, credentials, and other relevant assets.
- **Vulnerability:** known CVEs and identified weaknesses.
- **Technique:** relevant MITRE ATT&CK techniques.
- **Objective:** a defined, non-production test goal.

### Example relationship types

| Relationship | Meaning |
|---|---|
| `RUNS_AS` | A service or application runs under an identity. |
| `DEPENDS_ON` | A component depends on another component. |
| `CAN_READ` / `CAN_WRITE` | An identity or component has read or write permission. |
| `CAN_EXECUTE` | An identity or component can execute a resource or action. |
| `EXPOSES` | A component exposes an interface or resource. |
| `VULNERABLE_TO` | A component is associated with a vulnerability. |
| `ENABLES_TTP` | A condition may enable a mapped ATT&CK technique. |
| `REQUIRES` | A transition requires a particular condition. |
| `PRODUCES` | A transition produces a state change or new access. |
| `ESCALATES_TO` | A validated transition changes the privilege level. |

Each relationship should retain its evidence source and confidence. A graph relationship alone does not prove that an action is exploitable or that a transition has succeeded.

## 7. State-Aware Path Discovery

The planner must reason about the VM's changing state rather than treating the graph as a static list of possible actions. The investigation state may track:

- Discovered components and relationships
- Current identity and privilege level
- Established access and reachability
- Known lab credentials and their evidence source
- Satisfied and unsatisfied prerequisites
- Techniques considered or validated
- Observed successes, failures, and resulting state changes
- Whether the test objective has been reached

A transition should be marked **feasible** only when its required conditions are supported by evidence and satisfied in the current state. Predicted, unverified, and validated transitions must remain distinguishable in reports.

## 8. Intelligent Method: Proposed Direction

The intelligent component is not finalized. Candidate approaches include:

- **Graph-search baseline:** BFS, Dijkstra, or A* to provide a transparent baseline for path discovery.
- **Reinforcement learning:** learn planning policies from controlled, simulated component graphs and state transitions.
- **Graph neural network:** learn representations of component nodes and relationships to estimate transition or path relevance.
- **Hybrid approach:** combine a knowledge graph and deterministic prerequisite validation with a learned path-ranking or planning component.

The model should be trained and evaluated using simulated or generated lab scenarios before it is used to analyze a real lab VM. Its performance should be tested on held-out VM configurations. An ATT&CK mapping or model prediction must not be presented as proof of exploitability.

## 9. Evaluation Plan

Evaluation will use controlled scenarios with known expected paths and outcomes.

| Area | Measurement |
|---|---|
| Path correctness | Proportion of proposed paths that satisfy the scenario's ground-truth prerequisites. |
| Transition validity | Frequency of invalid or unsupported transitions proposed by the planner. |
| Path discovery | Whether expected paths are found, including top-k path coverage. |
| TTP mapping | Relevance and correctness of tactic/technique mappings, reviewed against evidence. |
| State tracking | Whether observed outcomes correctly update reachability and prerequisites. |
| Generalization | Performance on a held-out VM or component configuration. |
| Efficiency | Planning time and resource use as graph size increases. |
| Explainability | Whether each transition includes a mechanism, evidence, prerequisites, and defensive breakpoint. |

A graph-search baseline will be retained so the contribution of the intelligent method can be measured rather than assumed.

## 10. Safety and Boundaries

All discovery and validation activities must remain within explicitly authorized, isolated lab VMs.

- Use host-only or internal virtual networking where practical.
- Take disposable VM snapshots before validation.
- Use seeded, non-production credentials and test assets only.
- Keep outbound connectivity blocked or monitored.
- Apply an explicit allow-list and approval gate before any validation action.
- Do not scan or test public, corporate, third-party, or otherwise out-of-scope systems.
- Do not create persistence outside the disposable lab environment.
- Record actions and results, and restore the VM to a clean snapshot when required.

This is an attack-path analysis and controlled-validation framework, not an autonomous tool for operating against external systems.

## 11. Planned Repository Structure

```text
.
├── README.md
├── docs/
│   ├── architecture/
│   ├── workflow/
│   ├── graph-schema/
│   └── evaluation/
├── discovery/
├── analysis/
├── knowledge_graph/
├── planner/
├── ttp_mapping/
├── validation/
├── reporting/
├── simulator/
├── tests/
└── requirements.txt
```

This is a proposed structure. Directories will be added as their corresponding modules are implemented.

## 12. References

- Honeywell Aerospace — *Intelligent Attack Path Discovery and TTP Execution* (project problem statement).
- Cody et al. — *Discovering Exfiltration Paths Using Reinforcement Learning with Attack Graphs* (2022), [arXiv:2201.12416](https://arxiv.org/abs/2201.12416).
- *Automatic Generation of Industrial Internet Attack Graphs with Graph Neural Networks and Bayesian Models* (2025), [DOI: 10.1016/j.comnet.2025.111736](https://doi.org/10.1016/j.comnet.2025.111736).
- *An Intelligent Model for Automated Attack Path Discovery and Exploitation in Modern Networks* (AAPDEM, 2025), [DOI: 10.1109/ACCESS.2025.3607976](https://doi.org/10.1109/ACCESS.2025.3607976).
- Microsoft, [CyberBattleSim](https://github.com/microsoft/CyberBattleSim) — research simulation platform for experimenting with automated agents.
- [MITRE ATT&CK](https://attack.mitre.org/) — tactics, techniques, and related knowledge base.
- [AutoPentest-DRL](https://github.com/crond-jaist/AutoPentest-DRL) — attack-graph and reinforcement-learning research implementation; its logical/simulated mode is the relevant reference for early study.

## Current Status

- [x] Project topic selected.
- [x] Initial orchestration architecture and workflow outlined.
- [x] Initial component graph model defined.
- [ ] Finalize the intelligent method and learning objective.
- [ ] Define the graph schema and evidence format.
- [ ] Build the component discovery and normalization pipeline.
- [ ] Implement the graph-search baseline and prerequisite validator.
- [ ] Build the simulator and training scenarios.
- [ ] Implement ATT&CK mapping and path reporting.
- [ ] Evaluate on controlled and held-out VM scenarios.
