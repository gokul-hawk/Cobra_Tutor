# 🐍🎓 CobraTutor: The Advanced Agentic Intelligent Tutoring System

Welcome to the comprehensive documentation for **CobraTutor**, an open-source, highly sophisticated Intelligent Tutoring System (ITS) designed to personalize learning through the power of Multisignal Graph Knowledge Tracing (MGKT), multi-agent large language models (LLMs), and real-time interactive UI. 

This document provides a highly detailed breakdown of every single directory, file, and component that powers the CobraTutor platform.

---

## 🌟 1. System Architecture Overview

CobraTutor is a distributed application built around three primary pillars:
1. **The Interactive Frontend**: A React 19 / Vite application featuring complex routing, Monaco-based code editors, React Flow knowledge graphs, and dynamic Agentic chat interfaces.
2. **The Agentic Backend**: A Django-based API layer integrating LangChain, LangGraph, Groq, and custom Reinforcement Learning (RL) components to manage an army of tutoring agents.
3. **The Knowledge & Data Layer**: A dual-database architecture utilizing MongoDB for document storage and session state, paired with Neo4j for deep, semantic Knowledge Graph representations of learning concepts.

---

## 💻 2. Frontend Application (`/frontend`)

The frontend is a modern React application. It uses Vite for lightning-fast HMR and building, Tailwind CSS for utility-first styling, and numerous specialized libraries for education tech.

### `frontend/src/`
The heart of the client-side code.

*   `App.jsx` & `main.jsx`: The primary entry points and routers for the application. Sets up global state, authentication wrappers, and React Router configurations.
*   `index.css` & `App.css`: Global styles, including Tailwind directives and custom CSS variables for the application's glassmorphic design system.

### `frontend/src/components/`
Contains the granular React components that make up the UI.

#### 🤖 Agentic Interfaces
*   **`AgentCode.jsx`**: A highly interactive component for the "Coding Phase". It features side-by-side pair programming with the Agent, submission handling, and test-case execution.
*   **`AgentDebugger.jsx`**: A specialized interface triggered when a student writes buggy code. It shifts the AI into a "debugging" state, utilizing LangGraph sub-agents to step through the code with the student.
*   **`AgentQuiz.jsx`**: Handles the dynamic generation of quizzes based on the student's current Knowledge Tracing state.
*   **`AgentTutor.jsx`**: The primary orchestrator component. It integrates the main chatbot, tracks the current pedagogical phase (theory, code, quiz), and bridges the UI with backend Agent APIs.

#### 📝 Code & Editors
*   **`CodeEditor.jsx`**: A wrapper around `@monaco-editor/react`. Provides a VSCode-like experience in the browser with syntax highlighting, autocomplete, and error linting.
*   **`CodeDisplay.jsx`**: A read-only variant of the editor, used for showing examples or the AI's suggested solutions.
*   **`Coding.jsx`**: A standard, non-agentic coding interface for homework or isolated practice.
*   **`PairCodingPanel.jsx`**: An advanced split-view panel used when the student and AI are writing code concurrently.
*   **`Playground.jsx`**: A freeform sandbox environment where students can execute arbitrary Python/JavaScript code using `Pyodide` or Web Workers.

#### 📊 Visualizations & Data
*   **`KnowledgeGraph.jsx`**: Uses `reactflow` to query the backend Neo4j database and render a beautiful, interactive map of the curriculum. Nodes change color and size based on the student's real-time MGKT mastery scores.
*   **`SandboxRenderer.jsx` & `VisualizerRenderer.jsx`**: Complex rendering engines that capture the stdout/stderr of browser-executed code and visualize data structures (like arrays or graphs) dynamically.

#### ⚙️ Layout & Authentication
*   **`Dashboard.jsx` & `Dashboard.css`**: The main hub view after logging in. Composed of Left, Center, and Right panels.
*   **`Login.jsx` & `Register.jsx`**: Secure authentication forms connecting to Django's SimpleJWT framework.
*   **`common/` & `panels/`**: Directories containing reusable UI atoms (Buttons, Modals, Spinners) and structural layouts (Sidebars, Navbars).
*   **`Chat/` & `EmbeddableChat/`**: Reusable chat UI widgets containing message bubbles, typing indicators, and markdown rendering (`react-markdown`, `rehype-highlight`).

### `frontend/src/services/` & `frontend/src/utils/`
*   Axios interceptors for managing JWT tokens.
*   API wrappers for seamless communication with the Django backend.
*   Utility functions for formatting dates, parsing code blocks out of LLM responses, and calculating color gradients for the Knowledge Graph.

---

## 🧠 3. Backend API & Agents (`/backend`)

The backend is built on Django and Django REST Framework (DRF), but it goes far beyond typical CRUD applications by embedding a full Machine Learning and Agentic AI pipeline.

### `backend/core/`
The standard Django project settings.
*   `settings.py`: Configuration for MongoDB (`djongo`), Neo4j (`neomodel`), installed apps, CORS, and REST Framework.
*   `asgi.py` / `wsgi.py`: Entry points for deployment.

### `backend/chatbot/`
The most complex application in the system, responsible for AI inference and Knowledge Tracing.

*   **`views.py`**: The API endpoints that the frontend hits (e.g., `/api/chat/`, `/api/submit-code/`).
*   **`models.py`**: MongoDB schemas for tracking Chat History, Student Profiles, and active Sessions.

#### `backend/chatbot/services/` (The Brains)
This directory houses the proprietary algorithms and ML models.

*   **`persistent_tutor.py`**: The master class for a student's session. It loads the LangGraph state, fetches historical context, calls the LLM, and updates the knowledge tracing state in real-time.
*   **`context_service.py`**: Manages the vector store and conversational memory, ensuring the LLM doesn't forget past mistakes.
*   **`groq_service.py`**: A specialized adapter for calling Groq's ultra-fast inference APIs (Llama 3 / Mixtral) to ensure sub-second response times for the chat UI.
*   **`rl_selector.py`**: A Reinforcement Learning module that determines the best pedagogical approach (e.g., give a hint vs. give the answer) based on Q-values.
*   **`mistake_service.py`**: Analyzes code submissions to categorize conceptual errors and save them to the student's profile.

#### Knowledge Tracing Models
*   **`gkt_service.py` & `gkt_model.py`**: The core implementation of Graph Knowledge Tracing.
*   **`gat_service.py`**: Graph Attention Network (GAT) implementation. Calculates attention weights between concepts to see how learning one concept impacts another.
*   **`bkt_service.py`**: A baseline implementation of Bayesian Knowledge Tracing for comparison.
*   **`train_gnn.py`**: Script to dynamically update GNN weights (`gnn_weights.json`) based on student data batches.

### `backend/knowledge_graph/`
Manages the curriculum structure.
*   **`models.py`**: Uses `neomodel` to define `ConceptNode` and `PrerequisiteRel` structures in Neo4j.
*   **`views.py` & `serializers.py`**: Endpoints for the frontend to fetch the tree structure for React Flow.

### `backend/main_agent/`
*   Contains the LangGraph orchestrator. It uses state machines to route the user between different sub-agents (e.g., CodingAgent, TheoryAgent, QuizAgent) depending on the context of the conversation.

---

## 🔬 4. Research, Simulation, & Evaluation (`/backend/` root)

CobraTutor is not just a platform; it is a research project. The root of the `backend` directory contains dozens of scripts used to validate the MGKT model for publication.

### Simulation Scripts
*   **`simulate_real_bkt.py` / `simulate_real_dkt.py` / `simulate_real_gkt.py`**: Scripts that run synthetic student interactions through classic KT models.
*   **`simulate_advanced_mgkt.py`**: Runs the proprietary Multisignal Graph Knowledge Tracing model.
*   **`simulate_ablation_study.py` & `simulate_publication_ablation.py`**: Scripts that systematically disable features of the MGKT model (e.g., turning off structural signals or temporal signals) to prove their individual effectiveness.
*   **`simulate_full_system_flow.py`**: An end-to-end simulation of a student logging in, taking a quiz, learning theory, and writing code, tracking the database state at every step.

### Metrics & Plotting
*   **`calculate_research_auc.py`**: A massive script that computes Area Under the Receiver Operating Characteristic Curve (ROC-AUC), RMSE, and Accuracy for all KT models, outputting results to `auc_benchmark_results.txt`.
*   **`generate_auc_curves.py` & `plot_paper_plots.py`**: Uses `matplotlib` and `seaborn` to generate high-quality PNGs (`auc_comparison_curve.png`, `learning_curve.png`) suitable for academic journals.
*   **`benchmark_pykt_style.py`**: Ensures that CobraTutor's metrics are strictly comparable to the PyKT benchmarking framework.

---

## 🐳 5. Infrastructure & Deployment

### `docker-compose.yml`
The entire stack is containerized.
1.  **`frontend`**: Builds the Vite app and serves it on port 5173. Mounts volumes for hot-reloading.
2.  **`backend`**: Runs the Django development server on port 8000. Injects environment variables from `.env`.
3.  **`db` (MongoDB)**: The official Mongo image, storing its data in the `mongo_data` Docker volume.
4.  **`graph_db` (Neo4j)**: The enterprise Neo4j image. Exposes the bolt protocol on 7687 and the browser UI on 7474. Mounts `neo4j_data` and `./import` for easy dataset loading.

### Data Migrations
*   The `.tar` files (`mongo_data.tar`, `neo4j_data.tar`) at the root are snapshot backups. They enable seamless cross-device synchronization by allowing developers to spin up the exact same database state anywhere.

---

## 🔑 6. Getting Started Guide

### Prerequisites
*   Docker & Docker Compose installed.
*   Node.js v18+ and Python 3.10+ (if running bare-metal).
*   A `.env` file containing API keys for Groq/OpenAI/Gemini.

### Bootstrapping the Environment
1. **Clone the repo.**
2. **Setup the Environment**:
   ```bash
   cp .env.example .env
   # Edit .env to add your keys
   ```
3. **Start Docker Compose**:
   ```bash
   docker-compose up --build -d
   ```
4. **Run Migrations (Optional, if not using snapshot)**:
   ```bash
   docker exec -it cobra_backend_1 python manage.py makemigrations
   docker exec -it cobra_backend_1 python manage.py migrate
   ```
5. **Access the System**:
   *   **Application**: `http://localhost:5173`
   *   **Admin Panel**: `http://localhost:8000/admin`
   *   **Neo4j Graph Explorer**: `http://localhost:7474` (Default pass is usually `password` unless changed in `.env`).

---

## 📈 7. Future Road Map
*   **Expanded Modalities**: Incorporating audio-based Knowledge Tracing.
*   **Production Deployment**: Kubernetes Helm charts for scalable deployment.
*   **PyKT Integration**: Native export of student datasets directly to the PyKT standard format.

*Built with ❤️ by the CobraTutor Team.*
