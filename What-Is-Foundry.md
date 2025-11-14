# What Is Foundry?

**Foundry** is a lightweight architectural framework for building clean, scalable full-stack applications — especially suited for **solo developers and small teams** who want to deliver enterprise-grade software without enterprise-grade complexity.

Foundry is not a boilerplate, not a monolithic template, and not a strict technological prescription.  
It is a **methodology**, a **set of conventions**, and a structure for organizing your platform so it can grow intentionally rather than chaotically.

The goal is simple:

> **Define your platform clearly. Build applications confidently. Deploy services predictably.**

Foundry establishes a consistent way to model your business, structure your systems, define your actors and roles, and connect your applications to infrastructure — while staying flexible enough to evolve with your stack and your goals.

---

# Why Foundry Exists

Solo developers and small teams face a unique challenge:  
you must make every architectural decision alone — repeatedly — usually while also building the product itself.

This leads to:

- Disorganized service boundaries  
- Unclear data ownership  
- Inconsistent security models  
- Duplicated logic  
- Forgotten design intentions  
- Features built without context  
- Painful rewrites later  

Foundry solves this by giving you:

- A clear platform model  
- A structured application layer  
- A consistent service layer  
- Simple schemas that define your architecture  
- Tools that validate your structure as you build  
- Guidance that scales your decision-making  

It is the missing architectural foundation for teams that don’t have the luxury of multiple specialized architects.

---

# A Proven Start Stack

Foundry provides a **proven start stack** — a set of defaults that work well together in real production systems. These aren’t hard requirements, but they provide a strong, reliable starting point. The framework is designed to expand to many more technologies over time.

---

## Infrastructure Orchestration — Terraform

Foundry standardizes on **Terraform** for Infrastructure-as-Code, allowing you to reliably manage:

- VPC & networking  
- Compute (ECS, Lambda, EC2)  
- Databases  
- Storage  
- IAM & security boundaries  
- Secrets  
- Environment configurations  

Terraform gives solo developers the same deployment consistency used by large engineering teams.

---

## Infrastructure Hosting — AWS (GCP & Azure Soon)

Foundry’s primary reference architecture is built on **AWS**, taking advantage of:

- ECS / Fargate  
- ECR  
- RDS  
- S3  
- Lambda  
- API Gateway  
- CloudWatch  
- IAM  
- Secrets Manager  

Support for **Google Cloud** and **Azure** is planned as the framework’s multi-cloud architecture expands.

---

## Backend Frameworks

Foundry supports two primary backend stacks based on the needs of the feature or service.

### Spring / Spring Boot

Excellent for:

- Enterprise APIs  
- Complex domain logic  
- High-scale services  
- Strict RBAC & JWT authorization flows  
- Multi-service ecosystems  

### FastAPI (Python)

Best for:

- Lightweight services  
- ML/NLP microservices  
- Internal utilities  
- Event processors  
- Simple REST APIs  

Foundry encourages polyglot backends when appropriate — each service should use the technology that best fits its workload.

---

## Frontend Frameworks

Foundry is frontend-agnostic but works especially well with **Next.js**, which is ideal for:

- SaaS dashboards  
- Administrative interfaces  
- Hybrid SSR/CSR applications  
- High-performance UIs  

Any modern frontend framework can integrate with the Foundry platform structure.

---

## CI/CD — GitHub Actions + Python Automation

Foundry’s CI/CD model uses:

- **GitHub Actions** as the pipeline engine  
- **Custom Python scripts** to orchestrate build, validation, packaging, and deployment  

This provides:

- Cached and optimized builds  
- Automated linting and tests  
- Docker image creation  
- Terraform plan/apply stages  
- Environment separation  
- Clear, maintainable workflow logic  

This gives small teams the reliability of a mature release pipeline with straightforward implementation.

---

# How Foundry Organizes Your Platform

Foundry divides your system into four core layers:

1. **Platform Layer**  
   Business actors, roles, domains, capabilities.

2. **Application Layer**  
   Features, flows, and use cases — how the platform behaves.

3. **Service Layer**  
   Backend services, frontends, workers, and supporting modules.

4. **Environment Layer**  
   Infrastructure, deployments, CI/CD, and production environments.

This allows you to separate *what the business is* from *how the system works* from *where it runs*.

---

# Universal Platform Systems

Nearly every real-world product needs a set of foundational systems.  
Foundry acknowledges these patterns as universal and incorporates them into the platform layer.

---

## Platform-Level Database (Identity & Account Model)

Foundry assumes a **core platform database** dedicated to shared entities.

### Identity

Represents a real individual — the human behind all activity on the platform.

### Account

Represents a persona, membership, or brand/domain-specific presence that an identity possesses.

- One **identity** → Many **accounts**  
- Each account may have different:
  - roles  
  - permissions  
  - scopes  
  - brand/domain associations  

This clean separation allows platforms to support multiple products or brands while remaining unified at the identity level.

---

## Admin Dashboard

Most platforms need a secure internal interface for:

- Monitoring platform activity  
- Managing identities and accounts  
- Reviewing system state  
- Accessing reporting and analytics  
- Overseeing business processes  

While Foundry does not mandate a specific frontend, it provides guidance to ensure the admin dashboard aligns with the platform’s actor/role framework and service boundaries.

---

## Feedback Loop & Operational Queue

A functioning digital ecosystem requires a structured feedback channel.  
Foundry treats this as a first-class architectural pattern.

Standard components include:

- A way for users to submit issues, tickets, or reports  
- An internal task queue for support or operational staff  
- Clear lifecycle states (open → in progress → resolved → archived)  
- Role-based access to each stage or action  

This system becomes the backbone of operational health, support processes, and platform governance.

---

# Learn More

Continue with the rest of the documentation to explore:

- **[Philosophy](Philosophy.md)**  
- **[Layering System](Layering-System.md)**  
- **[Business Actors & Roles](Business-Actors-and-Roles.md)**  
- **[Foundry Schemas](Schemas.md)**  
- **[Directory Structure](Directory-Structure.md)**  
- **[Foundry CLI](Foundry-CLI.md)**  
- **[Build Your First Project](Building-Your-First-Project.md)**  
