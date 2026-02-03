# Philosophy

Foundry is opinionated about **how platforms should grow**, not just how they start.

The core belief is simple:

> **Build lean early without painting yourself into a corner later.**

This philosophy exists because most architectural advice fails founders at the exact moment they need it most — during growth.

---

## Lean by Default

Early-stage platforms must be cost-aware.

Foundry assumes:
- You have a limited budget
- You want to minimize operational overhead
- You don’t want to maintain five services when one will do

Foundry encourages:
- A **monorepo-first approach**
- Shared libraries and modules
- Clear internal boundaries without physical separation
- Infrastructure that is cheap at low scale

Lean is not a shortcut.
Lean is a survival strategy.

---

## Always Assume Success

Foundry treats growth as a *when*, not an *if*.

Even at low usage, Foundry assumes:
- Traffic can spike unexpectedly
- Features can go viral
- External events can drive load

Because of this, Foundry designs for:
- Auto-scaling infrastructure
- Stateless services where possible
- Observability from day one
- Clean separation between logic and infrastructure

You should never need to redesign your system just because people showed up.

---

## Monorepo First, Microservices Later

Foundry is intentionally **not microservices-first**.

Microservices introduce:
- Operational overhead
- Cognitive complexity
- Coordination costs

These costs are not worth paying early.

Foundry instead promotes:
- A single repository
- Clearly defined modules
- Explicit boundaries enforced by convention and tooling

When growth demands separation, Foundry enables:
- A **single intentional migration**
- Automated extraction of services
- Preserved contracts and interfaces

No slow bleed.
No endless refactors.

---

## Change Architecture Once

Foundry assumes that major architectural change should be:
- Planned
- Automated
- Rare

When the time comes to scale:
- You change the structure
- You deploy
- You move forward

Foundry exists to make that moment *boring*.

---

## Developer Experience Is Infrastructure

Foundry treats developer experience as a scaling primitive.

Good DevX means:
- Faster onboarding
- Fewer mistakes
- More consistent systems
- Less tribal knowledge

This is how small teams build platforms that feel larger than they are.

---

## Foundry Is Evolving

Foundry is not finished.
The philosophy is alive.
The tooling will grow.

Everything here is expected to improve as more real systems are built.
