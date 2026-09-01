# Cobra_Tutor: End-to-End Multi-Signal Dynamic Adaptive Tutoring Engine

Cobra_Tutor is an intelligent, end-to-end adaptive tutoring system designed to actively regulate and personalize a student's learning roadmap. Unlike standard passive conversational AI study bots or generic chatbot wrappers, Cobra_Tutor operates as a full pedagogical framework. It dynamically evaluates, navigates, and adapts the learning graph based on **Multi-signal Graph Knowledge Tracing (MGKT)**—a hybrid architecture combining Graph Attention Networks (GAT) and Bayesian Knowledge Tracing (BKT) driven by multi-signal cognitive evaluation derived from **Bloom’s Taxonomy**.

---


## 🏗️ Core Engine & MGKT Architecture

The core driver of Cobra_Tutor is **MGKT (Multi-signal Graph Knowledge Tracing)**. Generic knowledge tracing models evaluate student ability as a unidimensional probability based purely on correctness metrics. MGKT decouples **Node Mastery** (has the student learned this specific topic?) from **Node Readiness** (is the student cognitively prepared to start this topic?), using a combination of a manual topological skill graph and empirical behavioral updates.

                 +-----------------------------------+
                 |      LangGraph Orchestrator       |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |      Current Student State       |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |   GAT Readiness Evaluation        |
                 |  (Prerequisite Mastery Vector)   |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |   Agentic Component Execution     |
                 |  [ Understand | Apply | Reason ]  |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |     Weighted Signal Output        |
                 |   (25% Und | 40% App | 35% Reas)  |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |   BKT Node Mastery Update         |
                 |   (Pass Threshold >= 85%)         |
                 +-----------------+-----------------+
                                   |
           +-----------------------+-----------------------+
           |                                               |
 [Mastery < 85%]                                   [Mastery >= 85%]
           |                                               |
           v                                               v
+-----------------------+                       +-----------------------+
|  Re-route / Reinforce |                       |  GAT Next-Best Node   |
|  Prerequisite Path    |                       |  Readiness >= 65%     |
+-----------------------+                       +-----------------------+




### 1. Bayesian Knowledge Tracing (BKT) — Node Mastery Engine
BKT manages state estimation for individual nodes. Rather than taking a raw pass/fail score, BKT continuously updates the hidden state probability $P(L_t)$—the likelihood that the student understands the target concept at time step $t$.

* **Passing Criterion:** A node is considered officially mastered **only when $P(L_t) \ge 0.85$ (85% mastery)**.
* **Update Mechanism:** BKT takes the aggregated, non-biased performance emission from the three agentic components (Understand, Apply, Reason) to compute transition and slip probabilities, preventing sudden noise or lucky guesses from falsely marking a concept as complete.

### 2. Graph Attention Networks (GAT) — Node Readiness & Non-Linear Traversal
While BKT operates strictly inside a single node, the GAT operates across the global Graph Dependency structure (stored in Neo4j). It calculates **Node Readiness ($R_n$)** dynamically:

* **Prerequisite Mapping Without Node Mutation:** GAT reads the current BKT node mastery values of all prerequisite parent nodes to compute whether a student is ready to tackle a child node. **GAT never updates node mastery directly**; it acts exclusively as an attention-driven graph navigator.
* **Next-Best Node Selection Criteria:** Upon passing a node ($\ge 85\%$), GAT scans downstream candidate nodes. It selects the next starting node based on two strict conditions:
  1. **Readiness Score $\ge 65\%$** (the student possesses sufficient prerequisite knowledge).
  2. **Low Current Mastery** (prioritizes unlearned or weak concepts over already familiar ones).
* **Non-Linear Rerouting Loop:** If a student fails to hit 85% mastery on node $X$, the engine does not trap them in an infinite retry loop on the same material. GAT steps in, evaluates neighboring nodes with high readiness, and routes the student through parallel or prerequisite paths to build peripheral knowledge before returning to node $X$.
* <img width="1320" height="641" alt="Screenshot 2026-04-16 105217" src="https://github.com/user-attachments/assets/ac821201-f15b-4f91-a315-0e155d7bbca0" />


### 3. Probability-Based Simulation Training
Real-world behavioral datasets detailing precise multi-signal interactions across custom prerequisite Directed Acyclic Graphs (DAGs) are virtually non-existent. To solve this, MGKT was trained using **probability-based synthetic student simulations**:
* Synthetic agents were modeled with varied learning archetypes (e.g., fast implementers with weak theory, deep reasoners with syntax issues, struggling learners).
* This simulation optimized the GAT attention weights and edge connections, teaching the engine how to chart dynamic, non-linear trajectories across the DAG prior to live deployment.

---

## 🧠 Cognitive Signal Engine (Bloom’s Taxonomy Framework)

Single-metric evaluations are flawed: a student might memorize quiz answers to max out comprehension scores without knowing how to write code, or guess their way through code execution without understanding why it works. Cobra_Tutor eliminates signal-biased evaluation by breaking every concept down into three distinct agentic modalities mapped to **Bloom's Taxonomy**.

| Understand (Weight: 25%) | Apply (Weight: 40%) | Reason (Weight: 35%) |
| :--- | :--- | :--- |
| • RAG-assisted curriculum<br>• Context quizzes & comprehension checks | • Interactive AI coding workspace<br>• Trial count<br>• Agent assistance penalty metric | • Debugging bugged code<br>• Natural language reasoning evaluation<br>• Root-cause diagnosis |

To update BKT, emissions from these three components are combined into a weighted composite score:

$$
\text{Composite Score} = (0.25 \times \text{Understand}) + (0.40 \times \text{Apply}) + (0.35 \times \text{Reason})
$$

### 1. Understand Component (Weight: 25%)
* **Focus:** Ground-level comprehension, structural mental models, and terminology.
* **Architecture:** Uses a **DuckDuckGo API-powered RAG pipeline** to dynamically pull live context and synthesize a tailored curriculum for the active topic.
* **Evaluation:** Generates contextual comprehension checks and targeted quizzes to establish baseline recall. The 25% weight cap explicitly prevents students from "overdoing" reading/quizzes to master a node without practical output.
* <img width="1919" height="907" alt="Screenshot 2026-01-27 232559" src="https://github.com/user-attachments/assets/ef1ef0ea-8e14-4207-9dba-e0fc03e531c6" />


### 2. Apply Component (Weight: 40%)
* **Focus:** Practical implementation, synthesis, and cross-application coding.
* **Architecture:** An interactive coding workspace supported by an AI assistant agent.
* **Evaluation Metrics:** Evaluates operational fluency based on behavioral markers rather than binary execution success:
  * **Number of Trials:** How many execution/compilation attempts were needed to pass test cases.
  * **Assistance Penalty:** Tracks how frequently the student requested agent intervention or code hints, scaling the performance score down as hint reliance increases.
  * <img width="1900" height="899" alt="Screenshot 2026-01-27 233839" src="https://github.com/user-attachments/assets/a2e9b41d-5393-4963-94bb-fb7ab175be5b" />


### 3. Reason Component (Weight: 35%)
* **Focus:** Deep structural evaluation, analytical thinking, and root-cause diagnosis.
* **Architecture:** Presents the student with deliberately bugged code, logical anti-patterns, or subtle race conditions related to the topic.
* **Evaluation:** The student cannot simply edit the syntax; they must explain *why* the bug occurs and justify their fix in natural language. The agent evaluates the literal reasoning provided, verifying that the student understands the underlying mechanics rather than relying on trial-and-error fixing
* <img width="1915" height="921" alt="Screenshot 2026-01-08 180840" src="https://github.com/user-attachments/assets/aa8226e3-e05b-4b6b-adb3-26c30837a784" />


---

## 🛠️ Orchestration & Teaching Subsystems

### Agentic Orchestrator (LangGraph)
* Serves as the central state machine connecting all agents and databases.
* It checks the active student state, triggers the GAT to select the optimal node, directs the student to the required agentic component (Understand $\rightarrow$ Apply $\rightarrow$ Reason), gathers performance analytics, passes weighted scores to BKT, and relies on a reasoning agent to evaluate the overall system state before initiating the next workflow transition.
* <img width="749" height="760" alt="Screenshot 2026-01-28 191236" src="https://github.com/user-attachments/assets/f12762d4-7187-4156-a14e-aba9aa8e0466" />


### Interactive Visualization Engine
* Abstract logic requires intuitive visual models. For complex algorithmic topics (such as Bubble Sort, Tree Traversals, or Pointer Shifts), Cobra_Tutor includes a standalone visualization component.
* It generates dynamic HTML pages that interactively step through algorithmic problem-solving processes, allowing students to visualize logic step-by-step during the **Understand** phase before touching code.
* <img width="1122" height="875" alt="Screenshot 2025-10-31 225805" src="https://github.com/user-attachments/assets/d9f6f925-c67b-4fd8-9795-9dfac2c4bae9" />


---

## 💾 Database Architecture & Data Routing

Cobra_Tutor leverages a polyglot persistence design where each database is chosen strictly for its architectural fit, avoiding bottlenecking a single engine with mixed operations.

| Neo4j (Graph DB) | PostgreSQL (RDBMS) | MongoDB (Document) |
| :--- | :--- | :--- |
| • Prerequisite DAG<br>• MGKT progress<br>• Adaptive paths | • User accounts<br>• Transactional state logs | • User context histories<br>• RAG cache & dynamic curriculum blobs |

* **Neo4j (Graph Database):** Stores the concept dependency topology, prerequisite relationships, and active student path progress. Handles fast graph traversals required by the GAT.
* **PostgreSQL (Relational Database):** Handles ACID-compliant storage for core user identity, system authentication, structured state logs, and system metrics.
* **MongoDB (Document Store):** Stores heavy, unstructured context data, conversation logs, generated curriculum blobs, and cached DuckDuckGo RAG search results.

> **Performance Impact:** Moving heavy unstructured user context and RAG documents out of the graph database and into MongoDB reduced Neo4j graph traversal overhead by **18%** while significantly lowering total runtime memory consumption.

---

## 💻 Tech Stack

* **Backend Framework:** Django (Python-based AI ecosystem integration, security controls, REST API).
* **Frontend UI:** React.js (Component-driven layout, state updates for real-time evaluation feedback).
* **Agentic Orchestration:** LangGraph, LangChain.
* **AI Knowledge Tracing & ML:** PyTorch, PyKT (Knowledge Tracing library), Graph Attention Networks (GAT), Custom BKT Engine.
* **LLM & Search Integration:** Groq API (High-speed inference), DuckDuckGo Search API (RAG retrieval).
* **Databases:** Neo4j (Graph storage), PostgreSQL (Relational state), MongoDB (Document/context store).
* **Containerization:** Docker, Docker Compose.nal state), MongoDB (Document/context store).
* **Containerization:** Docker, Docker Compose.
