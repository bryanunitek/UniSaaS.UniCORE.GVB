---
title: "UniSaaS.UniCORE.GVB — Roadmap"
author: Bryan Fred, Unitek Systems Limited, Bedford, United Kingdom
version: "Version 1.0 · June 2026"
status: v1.0 (DRAFT v0.01)
licence: CC BY 4.0
---

# UniSaaS.UniCORE.GVB — Roadmap

**What arrives here, when, under what trigger condition, and how the SaaS-shape industry classifications are sequenced.**

---

## Status today

This repository holds the canonical public identity of UniSaaS.UniCORE.GVB — the **SaaS-deployment-shape substrate-services layer**. The licence, the substrate-services scope, the industry classifications, the certification trigger, and the naming rules. **Source code is not yet published.**

The implementation work is being done in the private working repository `bryanunitek/UniSaaS.UniCORE.GVB-Claw` (paired with the on-prem-shape `bryanunitek/UniCORE.GVB-Claw`). Source code becomes public on certification of the first SaaS Vertical CORE built on UniSaaS.UniCORE.

---

## The certification trigger

The trigger that moves UniSaaS.UniCORE.GVB from documentation-only to documentation-plus-code is:

> The first SaaS Vertical CORE built on UniSaaS.UniCORE is **certified Powered by UniCORE AI / built on the TrueAI Foundation**.

When that certification is recorded, the SaaS-shape substrate-services contents are extracted and published. They are distributed as follows:

- The **industry-agnostic SaaS-shape substrate-services code** is published in this repository (`bryanunitek/UniSaaS.UniCORE.GVB`) under CC BY 4.0.
- The **industry-classified SaaS releases** (`bryanunitek/UniSaaS.UniCORE.GVB.Law`, `bryanunitek/UniSaaS.UniCORE.GVB.Accounting`, `bryanunitek/UniSaaS.UniCORE.GVB.Banking`, etc.) are created and published at the same time, under CC BY 4.0.

The certification gate is not a marketing milestone. It is a quality threshold. Source code arriving here before that claim is earned would dilute the badge.

---

## SaaS-shape industry classifications — open list

The industry list is **open** and tracks the on-prem-shape sister list at [`UniCORE.GVB/ROADMAP.md`](https://git.unitek-systems.com/UniCORE/UniCORE.GVB/src/branch/main/ROADMAP.md) (mirror: [GitHub](https://github.com/bryanunitek/UniCORE.GVB/blob/main/ROADMAP.md)).

| Classification | Industry served |
|---|---|
| `UniSaaS.UniCORE.GVB.Law` | Law firms — global and regional |
| `UniSaaS.UniCORE.GVB.Accounting` | Accounting firms |
| `UniSaaS.UniCORE.GVB.Banking` | Banking |
| `UniSaaS.UniCORE.GVB.Healthcare` | Healthcare |
| `UniSaaS.UniCORE.GVB.Government` | Government and public sector |
| `UniSaaS.UniCORE.GVB.Space-Industry` | Space industry — Harmony, Peace, Space Exploration, for Humanity |

**Military is intentionally absent and will not be added.** The deployment shape (on-prem vs SaaS) does not change the Positioning Principle.

---

## What arrives at certification

When UniSaaS.UniCORE is certified, this repository receives:

### Source code (industry-agnostic, SaaS-shape)
- The SaaS-shape substrate-services source code extracted from `UniSaaS.UniCORE.GVB-Claw` — sharing one codebase with the on-prem-shape sister where possible, with SaaS-specific deltas isolated to:
  - **Multi-tenant routing** — tenant-by-email resolution across hosted accounts.
  - **Signing-key separation** — per-tenant signing-key isolation appropriate for hosted operation.
  - **Hosted operational shape** — multi-tenant capacity, region pinning, tenant lifecycle management at the hosted-operator layer.
- The build files that compile the substrate.
- Tests for the substrate.

### Documentation
- `docs/` — full architecture covering SaaS deployment topology and the operator/customer responsibility split.
- `INDUSTRY-CLASSIFICATIONS.md` — formal index of how classifications are added.
- `IRREVOCABLE-LICENCE-DECLARATION.md` — formal irrevocability cross-reference.
- `BRAND-AND-TRADEMARK-USE-POLICY.md` — names + marks rules.
- `DISCUSSIONS.md` — purpose of the Discussions tab.
- `SUCCESSION.md` — stewardship reference.

### Industry-classified sibling repositories
- `bryanunitek/UniSaaS.UniCORE.GVB.Law` and the rest of the classifications, created at the certification moment.

---

## What does NOT arrive at certification

- **Vertical CORE Business Objects** stay in their own Vertical CORE repositories.
- **Operational state of any specific hosted SaaS service** stays with whoever operates the service (Unitek Systems USA Inc as PROD-tier operator, or any other operator including a global entity running their own Private SaaS on their own kit).
- **Working-state churn** stays in the private `UniSaaS.UniCORE.GVB-Claw` repository.
- **Tenant data of any hosted instance** is never part of the gift surface.

---

## Operator model — three deployment positions

Under SaaS-shape deployment, the substrate-services may be operated in one of three positions, all under the same CC BY 4.0 licence:

1. **Hosted SaaS** — operated by a SaaS operator (e.g. Unitek Systems USA Inc as PROD-tier operator) on the operator's infrastructure, serving many tenants. Operator holds operational responsibility.
2. **Private SaaS** — a global entity (typically a customer at scale) runs the SaaS stack on **their own hardware, their own data centre, their own cloud account**. The customer holds operational responsibility. The same code runs; the operator shape changes.
3. **Self-hosted** — any third party stands up the SaaS stack on infrastructure of their choosing under CC BY 4.0.

The gift surface is uniform across all three positions. There is no privileged operator tier.

---

## How Unitek Systems USA Inc relates to this gift

Unitek Systems USA Inc surfaces as the **GVB PROD-tier SaaS operator entity** when Phase II onward activates production-grade tiers. When it operates hosted SaaS services on top of UniSaaS.UniCORE.GVB, it does so as **one consumer of the gift among many**, under the same CC BY 4.0 licence as anyone else.

The commercial position of Unitek Systems USA Inc sits in:
- The hosted **service** (the running infrastructure, the SLAs, the support).
- The **Vertical CORE Business Objects** kept in the relevant Vertical CORE working repositories.
- **Professional services, integration, and customisation** offered to clients.

A global entity choosing the Private SaaS position keeps operational responsibility in their own hands. Both positions are valid under the gift.

---

## Sequence of certification

1. **Build** — `UniSaaS.UniCORE.GVB-Claw` is built privately.
2. **Self-assessment** — the producer pair self-assesses against the Nine Invariants.
3. **Solution Review** — independent Solution Review by a Certified Expert.
4. **Certification recorded** — the certification claim becomes valid.
5. **Public publication** — the SaaS-shape substrate-services source is extracted and published.

---

## Time horizon

The same horizon that applies to the wider programme applies here. SaaS-shape source publication depends on the certification arc; the certification arc takes as long as it takes to build the substrate-services to the standard the invariants require. That is decade-shaped work.

One chapter of that horizon is the transition to post-quantum cryptography, sequenced against a now-public, industry-shared clock (NIST FIPS 203/204/205; begin before 2030, disallow classical public-key by 2035). See [`POST-QUANTUM.md`](https://git.unitek-systems.com/UniCORE/UniSaaS.UniCORE.GVB/src/branch/main/POST-QUANTUM.md) (mirror: [GitHub](https://github.com/bryanunitek/UniSaaS.UniCORE.GVB/blob/main/POST-QUANTUM.md)) for the threat, current honest status, priority order (long-lived record signatures first), roadmap, and timeline. The SaaS shape inherits the same posture as the on-prem substrate.

See [`UniVERSE/HORIZON.md`](https://git.unitek-systems.com/UniCORE/UniVERSE/src/branch/main/HORIZON.md) (mirror: [GitHub](https://github.com/bryanunitek/UniVERSE/blob/main/HORIZON.md)).

---

## What readers can do today

- **Cite the architecture** — the position of UniSaaS.UniCORE.GVB as the SaaS-shape substrate-services layer is public and citable now.
- **Read the canonical material** — the Foundation triad is fully published.
- **Read the on-prem-shape sister** — [`UniCORE.GVB`](https://git.unitek-systems.com/UniCORE/UniCORE.GVB) (mirror: [GitHub](https://github.com/bryanunitek/UniCORE.GVB)) records the substrate-services scope in detail; the SaaS-shape inherits that scope.
- **Discuss** — open a thread on this repository's [Discussions tab](https://github.com/bryanunitek/UniSaaS.UniCORE.GVB/discussions).

---

## Versioning of this document

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | First publication. SaaS-shape substrate-services repository created public; certification trigger recorded; source code held until certification of the first SaaS Vertical CORE built on UniSaaS.UniCORE. |

Revisions tracked in git history.

---

## Contact

- **Public discussion:** [GitHub Discussions](https://github.com/bryanunitek/UniSaaS.UniCORE.GVB/discussions)
- **Private contact / connection request:** [LinkedIn](https://www.linkedin.com/in/bryan-fred-02209753/)

— Bryan Fred, Unitek Systems Limited, Bedford, United Kingdom, June 2026.
