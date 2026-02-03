# Layering System

Foundry enforces a **layered architecture** that keeps platforms understandable as they grow.

Layers exist to:
- Reduce coupling
- Improve testability
- Enable future extraction of services
- Make systems legible to new contributors

---

## Core Layers

### 1. Core
- Domain models
- Shared types
- Invariants
- Business primitives

This layer contains no infrastructure concerns.

---

### 2. Services
- Business logic
- Use cases
- APIs
- Internal contracts

Services depend on Core, never the other way around.

---

### 3. Features
- Composed slices of functionality
- Feature-focused boundaries
- Testable in isolation

Features pull from Core and Services.

---

### 4. Infrastructure
- Deployment configuration
- Scaling rules
- Observability
- Environment wiring

Infrastructure adapts to the application — not the reverse.

---

### 5. Tooling / CLI
- Scaffolding
- Validation
- Automation

Tooling enforces structure without becoming intrusive.

---

## Why Layers Matter

Clear layers allow Foundry to:
- Start as a monolith
- Scale into services
- Extract components cleanly
- Avoid accidental dependencies

Layers are the reason Foundry can evolve without chaos.
