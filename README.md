# SymFSM — Cognitive Reasoning Architecture for LLM

<p align="center">
  <strong>From linear prompting to structured cognitive computation.</strong>
</p>

<p align="center">
  <a href="https://principium.pro/symfsm/">Official Product Website</a>
  ·
  <a href="https://github.com/likeslines-maker/SymFSM">SymFSM Graph & Automata Library</a>
</p>

---

## 1. Overview

**SymFSM** is a cognitive reasoning architecture designed to improve how Large Language Models approach complex problems.

Instead of relying exclusively on a model's internal, implicit reasoning process, SymFSM introduces an explicit computational structure around it: cognitive maps, finite-state representations, reachability analysis, structural repair, competing reasoning strategies, and experience accumulation.

The central idea is simple:

> Complex reasoning should not be treated only as text generation. It can also be represented, analyzed, controlled, and improved as a structured computational process.

A conventional LLM receives a prompt and generates an answer. SymFSM introduces an additional layer that organizes the reasoning process into a structured representation, analyzes its state, detects problematic paths, and helps the model select more effective reasoning strategies.

### Core workflow

```text
                  USER PROMPT
                       |
                       v
              COGNITIVE MAP
                       |
                       v
             REACHABILITY ANALYSIS
                       |
                       v
             STRUCTURAL REPAIR
                       |
                       v
              LLM GENERATION
                       |
                       v
                VERIFICATION
                       |
                       v
                   ANSWER
                       |
                       v
             EXPERIENCE ACCUMULATION
                       |
                       +------> Improved future reasoning
```

SymFSM is intended for tasks where a correct result depends not only on generating plausible text, but also on organizing intermediate reasoning, exploring alternatives, identifying structural problems, and evaluating candidate solutions.

**Official product:** https://principium.pro/symfsm/

---

## 2. Why structured cognitive reasoning matters

Modern language models demonstrate impressive capabilities in mathematics, science, programming, and complex problem solving. However, generating a convincing explanation and reliably reaching a correct conclusion are different challenges.

A model may:

- Follow a reasoning path that leads to a dead end.
- Make an incorrect assumption early in a solution.
- Repeat an ineffective strategy.
- Produce mutually inconsistent intermediate conclusions.
- Fail to explore an alternative approach.
- Reach a plausible answer without sufficient verification.

These problems become especially important when a task involves multiple dependent stages.

SymFSM addresses this class of problems by introducing an explicit structure for representing and managing reasoning.

### From text sequences to cognitive structures

| Conventional LLM workflow | SymFSM workflow |
|---|---|
| Prompt followed by generation | Prompt followed by cognitive structuring |
| Implicit reasoning trajectory | Explicit cognitive map |
| Mostly sequential exploration | Structured exploration of alternatives |
| Limited external path analysis | Reachability and state analysis |
| Regeneration after failure | Structural repair and alternative paths |
| One dominant reasoning trajectory | Competing reasoning strategies |
| Context-dependent repetition | Accumulation of successful cognitive experience |

SymFSM does not replace the language model. It provides an additional architecture for organizing and managing its reasoning process.

---

## 3. Core architecture

### 3.1 Cognitive Maps

A cognitive map represents a problem as a structured space of concepts, states, dependencies, and possible transitions.

Instead of treating a complex task as one uninterrupted generation, the system decomposes it into connected elements.

This makes it possible to reason about:

- Dependencies between intermediate conclusions.
- Alternative solution paths.
- Preconditions for reaching a particular state.
- Contradictions between different branches.
- Unreachable or ineffective parts of the reasoning structure.

The cognitive map serves as an explicit representation of the problem-solving process.

### 3.2 Reachability Analysis

Reachability analysis determines whether a target state can be reached from a given state through the available transitions.

In a reasoning system, this provides a way to analyze whether a proposed sequence of intermediate steps can lead to the intended result.

Reachability analysis is particularly useful for identifying:

- Dead ends.
- Disconnected reasoning branches.
- Missing transitions.
- Inaccessible target states.
- Alternative paths to a solution.

The important distinction is between a path that exists structurally and a conclusion that is logically justified. Reachability helps analyze the former; verification must address the latter.

### 3.3 Structural Repair

When a reasoning path becomes ineffective, the system can work with the structure of the cognitive map rather than simply asking the model to regenerate the same answer.

Structural repair can involve:

- Reconsidering a problematic transition.
- Reorganizing dependencies.
- Exploring another branch.
- Replacing an ineffective reasoning strategy.
- Revisiting an earlier state.

This creates a more systematic approach to handling reasoning failures.

### 3.4 Finite-State Reasoning

Finite-state models provide a formal way to represent systems through states and transitions.

This is useful for reasoning processes because it makes the structure of possible transitions explicit and allows established graph algorithms to be applied.

Finite-state representations can support:

- State exploration.
- Transition analysis.
- Cycle detection.
- Reachability.
- Strongly connected component analysis.
- Temporal and logical properties of transition systems.

SymFSM uses this computational foundation to support structured reasoning and graph-based analysis.

### 3.5 Recursive Reasoning

Some problems cannot be solved effectively in one pass.

They require repeated examination of intermediate results, refinement of assumptions, and reconsideration of previously explored paths.

Recursive reasoning allows the system to revisit relevant parts of the cognitive structure and continue exploration from an updated state.

### 3.6 Experience Accumulation

SymFSM v6.0 introduces competing thinking programs and self-evolution.

The system can:

1. Generate multiple candidate reasoning strategies.
2. Explore different reasoning trajectories.
3. Compare their effectiveness.
4. Select more successful approaches.
5. Preserve successful cognitive paths.
6. Increase the utility of cognitive operations that have proved effective.
7. Memorize reusable reasoning recipes.

This creates a mechanism for accumulating experience across problem-solving attempts.

---

## 4. SymFSM v6.0 — Competing Thinking Programs and Self-Evolution

The v6.0 architecture introduces a more advanced approach to reasoning management.

Rather than relying on one fixed strategy, SymFSM can organize several competing thinking programs.

Each program represents a possible approach to solving the problem.

The system can compare the resulting trajectories and select more effective strategies.

### Conceptual process

```text
                 COMPLEX PROBLEM
                        |
                        v
                COGNITIVE MAP
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Strategy A    Strategy B    Strategy C
          |             |             |
          v             v             v
       Path A         Path B         Path C
          |             |             |
          +-------------+-------------+
                        |
                        v
                COMPARATIVE ANALYSIS
                        |
                        v
                STRATEGY SELECTION
                        |
                        v
                 RESULT EVALUATION
                        |
                        v
                EXPERIENCE STORAGE
                        |
                        v
               REUSABLE COGNITIVE
                    RECIPES
```

The objective is not merely to generate more reasoning.

It is to improve the selection, organization, and reuse of reasoning strategies.

---

## 5. GPQA Benchmark Results

SymFSM has been evaluated on the **GPQA Main benchmark**, a challenging scientific question-answering benchmark covering biology, physics, and chemistry.

GPQA consists of 448 multiple-choice questions designed by domain experts.

The benchmark was introduced in the research paper:

**GPQA: A Graduate-Level Google-Proof Q&A Benchmark**

The benchmark is intended to test scientific reasoning at a level where even knowledgeable non-specialists find the questions difficult.

### SymFSM results

The following results show the performance progression across SymFSM versions.

| Configuration | Correct Answers | Accuracy | Improvement |
|---|---:|---:|---:|
| Standard LLM | 282 / 448 | 62.95% | Baseline |
| SymFSM v1.0 — Verification of Reasoning | 314 / 448 | 70.09% | +7.14 pp |
| SymFSM v3.0 — Invention of Solutions | 333 / 448 | 74.33% | +11.38 pp |
| SymFSM v4.0 — Dynamic Graph Rewriting | 336 / 448 | 75.00% | +12.05 pp |
| SymFSM v5.0 — Cognitive Computation Management | 340 / 448 | 75.89% | +12.94 pp |
| **SymFSM v6.0 — Competing Thinking Programs & Self-Evolution** | **349 / 448** | **77.90%** | **+14.95 pp** |

### Main observations

**1. Improvement over the baseline**

The standard LLM configuration achieved 62.95%.

SymFSM v6.0 achieved 77.90%.

This corresponds to an absolute improvement of **14.95 percentage points**.

**2. Progress across architectural generations**

The results show a progression from reasoning verification to solution invention, dynamic graph rewriting, cognitive computation management, and competing thinking programs.

**3. v6.0 performance**

SymFSM v6.0 achieved 349 correct answers out of 448.

The improvement over the v1.0 configuration was **7.81 percentage points**.

### Accuracy comparison

```text
Standard LLM     62.95%  █████████████████████████
SymFSM v1.0      70.09%  ████████████████████████████
SymFSM v3.0      74.33%  ██████████████████████████████
SymFSM v4.0      75.00%  ██████████████████████████████
SymFSM v5.0      75.89%  ██████████████████████████████
SymFSM v6.0      77.90%  ███████████████████████████████
```

*The chart represents the accuracy values in the table.*

### Benchmark context

The original GPQA research reports that domain experts with PhDs achieved approximately 65% accuracy, increasing to 74% when questions later identified as flawed were excluded.

Skilled non-expert validators achieved approximately 34%, despite having access to the web and spending substantial time on the questions.

These figures illustrate the difficulty of the benchmark.

**Important:** GPQA results should always be interpreted in the context of the evaluation protocol, model configuration, sampling settings, and experimental conditions. Results from different experiments are not automatically equivalent merely because they use the same benchmark.

### GPQA reference

- [GPQA — Original research paper, COLM 2024](https://openreview.net/pdf?id=Ti67584b98)
- [Official SymFSM product page and benchmark results](https://principium.pro/symfsm/)

---

## 6. Scientific and Research Context

SymFSM belongs to a broader research direction concerned with making language-model reasoning more structured, deliberate, and controllable.

Several influential research approaches explore related ideas.

They provide useful scientific context for understanding the design principles behind SymFSM.

### 6.1 Chain-of-Thought Prompting

Chain-of-Thought prompting demonstrated that explicitly generating intermediate reasoning steps can improve performance on complex reasoning tasks.

It established an important principle: intermediate steps can matter, not just the final answer.

SymFSM extends this general direction by introducing an explicit computational structure for managing reasoning paths.

Reference:

- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)

### 6.2 Tree of Thoughts

Tree of Thoughts explores reasoning as a search process over multiple candidate thoughts.

Instead of following one linear sequence, the model can generate alternatives, evaluate them, and explore promising branches.

This is closely related to the idea of competing reasoning trajectories.

SymFSM introduces additional graph-oriented mechanisms for representing and analyzing the structure of these trajectories.

Reference:

- [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://papers.nips.cc/paper/2023/hash/271db9922b8d1f4dd7aaef84ed5ac703-Abstract-Conference.html)

### 6.3 Graph of Thoughts

Graph of Thoughts generalizes tree-based reasoning by allowing thoughts to be represented as a graph.

This enables more flexible dependencies and combinations between intermediate reasoning units.

The graph perspective is especially relevant to SymFSM because cognitive maps can represent relationships that are not naturally expressed as a simple sequence.

Reference:

- [Graph of Thoughts: Solving Elaborate Problems with Large Language Models](https://arxiv.org/abs/2308.09687)

### 6.4 ReAct

ReAct combines reasoning and action.

It demonstrates how language models can alternate between reasoning steps and interactions with an external environment.

This is relevant to architectures that treat reasoning as an active process rather than only a static text-generation task.

Reference:

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

### 6.5 Self-Refine

Self-Refine explores iterative improvement in which a model generates an initial output, evaluates it, and refines it.

This is related to the broader idea of using feedback to improve candidate solutions.

SymFSM approaches the problem from a structural perspective: it can work with the organization of reasoning paths, not only with the generated text.

Reference:

- [Self-Refine: Iterative Refinement with Self-Feedback](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html)

### 6.6 Formal Methods and Model Checking

Formal methods provide mathematical techniques for describing and analyzing systems.

Model checking studies whether a transition system satisfies specified logical properties.

These ideas are particularly relevant to SymFSM's finite-state and graph-based foundation.

Graph reachability, strongly connected components, and temporal logic are established areas of computer science rather than language-model-specific inventions.

SymFSM uses this family of computational ideas as part of its graph and automata infrastructure.

---

## 7. SymFSM Graph and Automata Library

For graph algorithms, finite automata, and cognitive-map structures, SymFSM uses a separate library with the same name:

**[SymFSM — GitHub Repository](https://github.com/likeslines-maker/SymFSM)**

This library is a .NET 8 implementation focused on high-performance graph and automata operations.

It provides the computational foundation for working with structured state spaces.

### Main capabilities

| Capability | Description |
|---|---|
| Functional graphs | Efficient traversal and analysis of deterministic transition systems |
| Binary lifting | Fast navigation across large numbers of transitions |
| Reachability | Determine whether states can be reached |
| Reverse reachability | Identify states that can reach a target |
| Strongly Connected Components | Identify mutually reachable groups of states |
| Graph condensation | Build a condensed graph of strongly connected components |
| MultiTargetIndex | Efficient queries against multiple target states |
| CTL model checking | Evaluate Computation Tree Logic properties |

### Performance-oriented design

The library uses algorithmic techniques such as binary lifting and graph preprocessing.

Examples of complexity characteristics include:

| Operation | Complexity |
|---|---|
| Single transition step | O(1) |
| Binary-lifting jump | O(log N) |
| Strongly Connected Components | O(V + E) |
| Reverse reachability preprocessing | O(V + E) |
| Reverse reachability lookup after preprocessing | O(1) |
| CTL set calculation | O(V + E) per operator |

Here:

- `V` is the number of vertices or states.
- `E` is the number of graph edges.
- `N` is the number of states in the relevant functional graph.

Binary lifting is particularly useful when a system needs to advance through a deterministic transition structure by a very large number of steps.

The repository demonstrates this approach for extremely large jump counts.

### Relationship between the product and the library

The product and the library serve different purposes:

**SymFSM Product**

- Cognitive reasoning architecture.
- LLM orchestration.
- Cognitive maps.
- Reasoning strategy management.
- Structural analysis and repair.
- Experience accumulation.

**SymFSM Library**

- Finite automata.
- Transition graphs.
- Graph algorithms.
- Reachability.
- Strongly connected components.
- Model checking.

The library provides graph and automata functionality; the product uses structured cognitive computation to organize and manage LLM reasoning.

Repository:

https://github.com/likeslines-maker/SymFSM

---

## 8. Applications

SymFSM is designed for tasks in which a problem has multiple dependencies, competing solution paths, and a need for systematic evaluation.

### Research and Scientific Discovery

- Exploring competing hypotheses.
- Organizing research directions.
- Identifying gaps in a chain of reasoning.
- Comparing possible explanations.
- Structuring complex investigations.

### Engineering and System Design

- Architecture exploration.
- Dependency analysis.
- Design-space exploration.
- Evaluation of alternative technical solutions.
- Complex engineering planning.

### Business Strategy

- Strategic scenario analysis.
- Multi-stage decision planning.
- Evaluation of alternative business models.
- Identification of dependencies and constraints.
- Structured risk analysis.

### Security Analysis

- Complex attack-path analysis.
- Dependency and state-space exploration.
- Investigation of alternative scenarios.
- Structured analysis of system behavior.

### Product Development

- Product architecture.
- Feature dependency mapping.
- Technical roadmap planning.
- Evaluation of implementation alternatives.
- Complex project decomposition.

### Decision Support

- Multi-criteria reasoning.
- Comparison of competing strategies.
- Exploration of consequences.
- Identification of missing assumptions.
- Structured decision analysis.

---

## 9. API

SymFSM provides an HTTP API for submitting tasks and retrieving results.

### Base URL

```text
http://ip:8088
```

### Submit a task

**POST** `/submit`

Request:

```json
{
  "prompt": "Analyze the problem and propose a solution."
}
```

Response:

```json
{
  "id": "task_id",
  "status": "queued"
}
```

### Retrieve a result

**GET** `/result?id=task_id`

Response:

```json
{
  "id": "task_id",
  "status": "done",
  "result": "Generated result..."
}
```

### Task statuses

| Status | Meaning |
|---|---|
| `queued` | Task accepted and waiting for execution |
| `running` | Task is being processed |
| `done` | Task completed successfully |
| `error` | Task failed |

### C# example

See:

```text
examples/Program.cs
```

### Python example

See:

```text
examples/example.py
```

---

## 10. Product

The SymFSM product provides a user-facing environment for working with the cognitive reasoning architecture.

The application is designed for Windows.

### Getting started

1. Visit the official product website.
2. Download the application.
3. Extract the archive.
4. Run `SymFSM.Studio.exe`.
5. Enter your API key.
6. Select a supported model.
7. Start a conversation.

### BYOK model

SymFSM supports Bring Your Own Key (BYOK).

Users provide their own API key and pay the AI provider directly for model usage.

The product website provides information about the free trial and subscription.

**Official website:**

https://principium.pro/symfsm/

---

## 11. Design Principles

SymFSM is built around several principles.

### Explicit Structure

Reasoning should be represented in a form that can be inspected and analyzed.

### Reachability Before Commitment

A candidate solution path should be examined for structural viability before relying on its conclusion.

### Multiple Strategies

Complex problems benefit from exploring and comparing alternative approaches.

### Structural Repair

When a reasoning path fails, the system should be able to reconsider its structure rather than merely repeat the same generation process.

### Verification

A plausible answer is not necessarily a correct answer. Candidate results should be evaluated.

### Experience Accumulation

Successful reasoning strategies should become reusable experience.

### Separation of Search and Proof

Exploring a path through a graph is not equivalent to proving a mathematical statement.

Graph algorithms can establish structural properties of a representation. Logical and mathematical claims require appropriate verification.

---

## 12. Limitations and Technical Considerations

SymFSM combines language-model capabilities with explicit graph and automata operations.

These components have different responsibilities.

- The language model generates and interprets semantic content.
- The cognitive architecture organizes reasoning processes.
- Graph algorithms analyze structural relationships.
- Verification evaluates whether candidate conclusions are justified.

A structurally reachable state is not automatically a true conclusion.

Likewise, a generated explanation is not automatically a proof.

This distinction is essential in scientific, mathematical, engineering, and security applications.

The SymFSM graph library also has practical implementation constraints associated with memory, state identifiers, and the representation of graph metadata. These constraints should be considered when designing very large state spaces.

---

## 13. References

The following publications provide research context for the ideas of structured reasoning, graph-based exploration, iterative refinement, and scientific evaluation.

1. **GPQA: A Graduate-Level Google-Proof Q&A Benchmark**  
   https://openreview.net/pdf?id=Ti67584b98

2. **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models**  
   https://arxiv.org/abs/2201.11903

3. **Tree of Thoughts: Deliberate Problem Solving with Large Language Models**  
   https://papers.nips.cc/paper/2023/hash/271db9922b8d1f4dd7aaef84ed5ac703-Abstract-Conference.html

4. **Graph of Thoughts: Solving Elaborate Problems with Large Language Models**  
   https://arxiv.org/abs/2308.09687

5. **ReAct: Synergizing Reasoning and Acting in Language Models**  
   https://arxiv.org/abs/2210.03629

6. **Self-Refine: Iterative Refinement with Self-Feedback**  
   https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html

7. **SymFSM Graph and Automata Library**  
   https://github.com/likeslines-maker/SymFSM

8. **SymFSM Official Product Website**  
   https://principium.pro/symfsm/

---

## 14. License and Copyright

**SymFSM Product**

Research Prototype.

Copyright © SymFSM.

**SymFSM Graph and Automata Library**

The library is distributed under the license specified in its GitHub repository.

See:

https://github.com/likeslines-maker/SymFSM

The product license and the library license are separate.

---

## 15. Links

| Resource | Link |
|---|---|
| Official SymFSM Product | https://principium.pro/symfsm/ |
| SymFSM Graph & Automata Library | https://github.com/likeslines-maker/SymFSM |
| GPQA Research | https://openreview.net/pdf?id=Ti67584b98 |

---

<p align="center">
  <strong>SymFSM</strong><br/>
  <em>Structured cognitive computation for complex reasoning.</em>
</p>
