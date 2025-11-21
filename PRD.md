# Product Requirements Document: Adaptive Entity System (AES)

**Version:** 1.1  
**Author:** Senior Staff Engineer, Google DeepMind (Systems & Infrastructure)  
**Date:** November 21, 2025  
**Status:** Approved for Engineering

---

## Executive Summary

The Adaptive Entity System (AES) is a self-evolving software framework that synthesizes, composes, and maintains code entities in response to natural language requests. The system employs large language models (LLMs) as reasoning engines but enforces strict deterministic execution boundaries through a graph-based component architecture. It prioritizes **Composition over Creation**, **Minimal Sufficient Change**, and **Proactive Consistency Maintenance**.

**Core Value Proposition:** Reduce software development cycle time from hours to seconds by treating code as a malleable, graph-structured asset rather than static text files, while maintaining strict type safety and architectural invariants.

---

## 1. Problem Statement

### 1.1 Current State

Modern software development suffers from the "Translation Gap"—the cognitive distance between a natural language requirement and the rigid syntax of code. Developers manually decompose intents into artifacts, manage dependency graphs, and enforce interface contracts. This manual orchestration is error-prone, slow, and resistant to change.

### 1.2 Desired State

A **Neuro-Symbolic System** that:

1.  **Symbolic:** Maintains a rigorous, type-safe graph of executable entities (the "Ground Truth").
2.  **Neural:** Uses LLMs to navigate, compose, and extend this graph based on fuzzy intent.
3.  **Convergent:** Ensures the system evolves towards higher stability and reusability over time, rather than entropy (technical debt).

---

## 2. System Overview

### 2.1 Architecture Principles

1.  **Composition over Creation (CoC)**: The planner searches for a subgraph isomorphism that satisfies the request before attempting synthesis.
2.  **Minimal Sufficient Change (MSC)**: Modifications are scoped to the smallest possible subgraph to minimize regression risk.
3.  **Proactive Consistency Maintenance (PCM)**: The system continuously solves for graph invariants; an entity cannot be saved if it violates the type system or dependency acyclicity.
4.  **Deterministic Runtime**: While generation is probabilistic, execution is deterministic. The "Magic" stops at the compiler.

### 2.2 High-Level Architecture

The architecture separates the **Reasoning Plane** (Probabilistic) from the **Control Plane** (Deterministic).

```
┌────────────────────────────────────────────────────────────────────┐
│                         Interface Layer                            │
│   REST API / WebSocket / CLI (Protobuf/gRPC)                       │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────────────┐
│                       Orchestration Layer                          │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Request Coordinator (Saga Pattern Manager)                  │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
      ┌────────────────────────┼─────────────────────────┐
      │                        │                         │
┌─────▼──────┐           ┌─────▼─────┐            ┌──────▼─────┐
│  Reasoning │           │  Control  │            │  Execution │
│   Plane    │           │   Plane   │            │   Plane    │
│            │           │           │            │            │
│ • Intent   │           │ • Entity  │            │ • Virtual  │
│   Parser   │           │   Graph   │            │   Linker   │
│ • Strategy │           │ • Type    │            │ • Sandbox  │
│   Solver   │           │   Checker │            │   Pool     │
│ • Code     │           │ • Dep     │            │ • Event    │
│   Synth    │           │   Resolver│            │   Bus      │
└─────┬──────┘           └─────┬─────┘            └──────┬─────┘
      │                        │                         │
      └────────────────────────┼─────────────────────────┘
                               │
                     ┌─────────▼──────────┐
                     │  Persistence Layer │
                     │ • PG (Metadata)    │
                     │ • Vector Store     │
                     │ • Blob (Source)    │
                     └────────────────────┘
```

---

## 3. Core Concepts & Data Models

### 3.1 The Entity Model

An **Entity** is a versioned, addressable unit of behavior. Crucially, it is **self-contained** regarding its dependencies.

```typescript
interface Entity {
  // Identity & Versioning
  id: UUID; // v7 (Time-ordered)
  version: number;
  hash: string; // Content-addressable hash of implementation + schema

  // Taxonomy
  type: EntityType;
  name: string;
  description: string;

  // Contract
  schema: {
    input: ZodSchema; // Pre-conditions / Arguments
    output: ZodSchema; // Post-conditions / Return Type
    config: ZodSchema; // Static configuration
  };

  // Implementation
  implementation: {
    language: "typescript" | "python";
    format: "esm" | "commonjs";
    body: string; // The actual source code
  };

  // Dependency Management
  dependencies: {
    // Internal Graph Dependencies (Entity-to-Entity)
    entities: Record<string, EntityId>; // local_name -> entity_id
    // External Package Dependencies (NPM/PyPI)
    packages: Record<string, string>; // package_name -> version_constraint
  };

  // Metadata
  metadata: EntityMetadata;
}

type EntityType =
  | "atom" // Pure function, no side effects
  | "workflow" // Orchestrates other entities (Code-based composition)
  | "resource" // Stateful connection (DB, API Client)
  | "adapter" // Shape transformation (Type A -> Type B)
  | "test" // Verification unit
  | "policy"; // Governance rule
```

### 3.2 Code Resolution & Linking Strategy

To ensure "Code" in the DB runs reliably, we implement a **Virtual Linking System**:

1.  **Import Rewriting**: When an entity is materialized for execution, its internal imports (e.g., `import { User } from './user'`) are rewritten to resolve to the specific versions of the dependent entities in the graph.
2.  **Dependency Injection**: All external I/O (Resources) must be injected. Entities do not import `fs` or `database` directly; they receive providers via the execution context.
3.  **Package Isolation**: External packages (NPM) are resolved via a shared, cached `node_modules` layer, or isolated via per-execution containers if version conflicts exist.

### 3.3 Planning Resolution Strategy (The "Solver")

The system treats request satisfaction as a search problem over the graph of existing entities.

**Tiers of Resolution:**

1.  **Direct Hit (O(1))**: Semantic search identifies an exact match.
2.  **Composition (O(E))**: A subgraph exists that, when connected, satisfies the intent. The planner generates a `workflow` entity that wires them together.
3.  **Adaptation (O(E))**: A subgraph exists but interface signatures mismatch. The planner synthesizes `adapter` entities to bridge the types.
4.  **Synthesis (Generative)**: No subgraph exists. The planner synthesizes a new `atom` or `resource`.

---

## 4. Functional Requirements

### 4.1 Entity Lifecycle & Consistency

- **FR-1.1 (Atomic Writes):** Entity creation/update is transactional. Metadata, vector embeddings, and source blobs update atomically.
- **FR-1.2 (Immutable History):** Code is never overwritten. Updates create new versions. Old versions remain addressable (crucial for preventing regression in dependent chains).
- **FR-1.3 (Dependency Validation):** The system SHALL NOT save an entity if:
  - It imports a non-existent entity.
  - It creates a circular dependency cycle.
  - Its TypeScript/Python syntax is invalid.
  - It fails static analysis (linting).

### 4.2 The Planning Engine

- **FR-2.1 (Ambiguity Detection):** If intent confidence < 0.8, the system must generate a **Clarification Request** (structured question) rather than guessing.
- **FR-2.2 (Adapter Synthesis):** When composing Entity A (Output: `User`) to Entity B (Input: `Person`), if `User != Person` but fields overlap, the system automatically generates a transformation entity.
- **FR-2.3 (Dry Run):** The system provides a `preview_execution` capability, simulating the graph traversal without executing side effects (where possible).

### 4.3 Execution Environment

- **FR-3.1 (Sandboxed Runtimes):**
  - **Level 1 (Pure):** V8 Isolate / WASM. No network, no disk. For `atoms` and logic `workflows`.
  - **Level 2 (I/O):** Containerized (gVisor/Firecracker). Allowed whitelisted network access. For `resources`.
- **FR-3.2 (Streaming Protocol):** Execution emits a stream of JSONL events: `StepStart`, `Log`, `StepEnd`, `Error`.
- **FR-3.3 (Secret Injection):** Secrets are never stored in Entity code. They are injected at runtime from a secure Vault based on `resource` configuration.

---

## 5. Non-Functional Requirements

### 5.1 Performance & Latency budgets

- **NFR-1.1 (Cold Start):** Sandbox instantiation < 200ms.
- **NFR-1.2 (Resolution):** Planning phase < 3000ms.
- **NFR-1.3 (E2E):** Simple request to execution < 5000ms.

### 5.2 Reliability

- **NFR-2.1 (Durable Queues):** All state-changing requests are durable. System crash during generation does not lose the user's intent.
- **NFR-2.2 (Self-Healing):** If an entity execution fails due to dependency updates, the system flags the entity as `needs_repair` and triggers a background maintenance job.

### 5.3 Security

- **NFR-3.1 (Supply Chain):** All external packages (NPM/PyPI) must be scanned and allowlisted.
- **NFR-3.2 (Code Injection):** User input to generated entities is treated as untrusted. Zod schemas are enforced at the runtime boundary.

---

## 6. Data Model (PostgreSQL + pgvector)

```sql
-- Core Definitions
CREATE TABLE entities (
    id UUID PRIMARY KEY,
    version INT NOT NULL,
    type TEXT NOT NULL, -- enum: atom, workflow, resource...
    schema JSONB NOT NULL, -- Zod definitions
    implementation TEXT NOT NULL, -- The source code
    dependencies JSONB NOT NULL, -- { internal: {}, external: {} }
    config JSONB DEFAULT '{}', -- Runtime configuration defaults
    hash TEXT NOT NULL, -- Merkle hash of content
    created_at TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE(id, version)
);

-- The Graph
CREATE TABLE entity_references (
    source_id UUID NOT NULL,
    target_id UUID NOT NULL,
    target_version_req TEXT NOT NULL, -- Semver range
    type TEXT NOT NULL, -- uses, imports, implements

    PRIMARY KEY (source_id, target_id)
);

-- Search
CREATE TABLE entity_embeddings (
    entity_id UUID REFERENCES entities(id),
    vector vector(1536), -- Text-embedding-3-large
    model_version TEXT
);
```

---

## 7. API Surface

### 7.1 REST / gRPC

- `POST /v1/intent/plan` -> Returns `Plan` (Sequence of steps, required entities, confidence).
- `POST /v1/intent/execute` -> Returns `JobId` (Async execution).
- `GET /v1/entities/{id}/graph` -> Returns the dependency tree.
- `POST /v1/admin/packages/allowlist` -> Manage external dependencies.

---

## 8. Implementation Strategy

### Phase 1: The Deterministic Core (Weeks 1-4)

- **Goal:** Build a system that can execute _manually written_ entities safely.
- **Key Deliverables:**
  - Postgres Schema & Graph Logic.
  - The "Virtual Linker" (Runtime dependency resolution).
  - Sandbox (V8 Isolates).
  - **No LLMs yet.**

### Phase 2: The Synthesizer (Weeks 5-8)

- **Goal:** Use LLMs to generate valid entities.
- **Key Deliverables:**
  - Prompt Engineering for strict Typescript generation.
  - AST Parser/Validator (to reject invalid LLM code).
  - Test generation (LLM writes unit tests for its own code).

### Phase 3: The Composer (Weeks 9-12)

- **Goal:** Multi-entity orchestration.
- **Key Deliverables:**
  - Semantic Search Integration.
  - Adapter Synthesis.
  - "Repair" Agent (Self-healing broken entities).

---

## 9. Risks & Mitigations

### 9.1 The "Dependency Hell" Risk

**Risk:** Synthesized entities rely on thousands of different NPM package versions, creating bloat and conflicts.
**Mitigation:**

1.  **Curated Standard Library:** The system provides a robust set of pre-installed primitives (Lodash, date-fns, axios).
2.  **Linting Rules:** The synthesizer is instructed to prefer standard library over new packages.

### 9.2 The "Black Box" Risk

**Risk:** Users don't trust code they didn't write.
**Mitigation:**

1.  **Explainability:** Every generated entity includes a `docstring` explanation of _why_ it was built this way.
2.  **Review Mode:** Breaking changes trigger a "Pull Request" workflow requiring human approval.

### 9.3 Infinite Loops

**Risk:** LLM creates recursive logic (A calls B, B calls A).
**Mitigation:**

1.  **Static Analysis:** Cycle detection in the graph before save.
2.  **Runtime Limits:** Execution depth limits and timeout budgets (default 30s).
