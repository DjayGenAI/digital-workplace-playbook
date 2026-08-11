# AppSheet → Power Platform Migration Playbook

A practitioner's playbook for migrating **Google AppSheet** apps to **Microsoft Power Platform**
at enterprise scale — the assessment framework, migration approach, and adoption practices I use
to convert business-critical apps with functional parity and minimal disruption.

> Written from hands-on experience leading Google Workspace → Microsoft 365 transformations
> and AI-assisted app modernization. Framework-agnostic; pairs well with agentic tooling such as
> the [appsheet-migrator](https://github.com/DjayGenAI/appsheet-migrator) workflow.

---

## Why migrate AppSheet to Power Platform

Organizations standardizing on Microsoft 365 often inherit a long tail of AppSheet apps built
on Google Workspace. Left unmanaged, these become orphaned when the underlying data and identity
move to Microsoft. Migrating them to Power Platform consolidates the estate, brings apps under
enterprise governance, and unlocks Copilot and Dataverse.

## The decision: migrate, rebuild, retire, or retain

Not every app should move. I triage each app against four outcomes:

| Outcome | When it applies |
|---|---|
| **Migrate** | Actively used, moderate complexity, clear Power Platform equivalent |
| **Rebuild** | Valuable but poorly built, or needs capabilities AppSheet couldn't offer |
| **Retire** | Low/no usage, or duplicated by an existing M365 capability |
| **Retain (temporarily)** | Deep offline/edge cases pending a longer-term plan |

## Assessment framework

Before building anything, inventory each app across the dimensions that actually drive effort:

1. **Data** — tables, relationships, key logic, virtual columns
2. **Business logic** — simple lookups vs. multi-step, cross-table rules
3. **Offline** — online-only vs. full offline sync and conflict resolution
4. **Integrations** — number and type of external connections
5. **Security** — row-level, multi-dimensional, or multi-tenant access
6. **AI / advanced** — OCR, prediction, chat, geolocation, barcodes
7. **Scale** — concurrent users, record volume, delegation limits
8. **Builder capacity** — citizen developer vs. pro-dev team

Score each dimension, total it, and let the score — not opinion — recommend Power Platform
(low-code), a hybrid split with Azure, or pro-code.

## Migration approach

1. **Inventory & export** — capture the app definition and, where the export can't, the live UX (screens, navigation, forms) as the design target.
2. **Map features** — map each AppSheet feature to its Power Platform equivalent with honest ✅ / ⚠️ / ❌ confidence markers and a gap list.
3. **Blueprint** — write a build contract: chosen path, feature mapping, ordered backlog, and per-task acceptance criteria.
4. **Build → test loop** — build against the blueprint and validate against acceptance criteria; iterate until parity is reached.
5. **Validate for fidelity** — check the rebuilt canvas app against the original UX so users experience continuity, not a downgrade.

## Governance & Centers of Excellence

Migration is the start, not the finish. Sustainable low-code estates need a CoE:
environment strategy, DLP policies, connector governance, naming/lifecycle standards,
and a maker-enablement path so citizen developers build safely.

## Adoption: the part most migrations underinvest in

A perfectly migrated app that no one adopts is a failed migration. What works:

- **Champions over comms** — enable trusted power users per function/region
- **Persona-based enablement** — training relevant to how each group actually works
- **Executive sponsorship** — visible leadership use sets the tone
- **Measure and iterate** — track active usage, not just go-live

## Lessons learned

- **Assess before you build.** The score, not enthusiasm, picks the target.
- **Design fidelity drives adoption.** Preserve the UX users know.
- **AI multiplies a small team.** Agentic build/test loops turn weeks into days — but a human owns the acceptance bar.
- **Governance is a feature.** Ungoverned low-code becomes tomorrow's shadow IT.

---

### About the author

**Dhananjay Tiwari** — Forward Engineering Lead & Digital Workplace Leader.
19+ years across Fortune 500 organizations in Microsoft 365, collaboration, AI adoption,
and AI-assisted app modernization.
[LinkedIn](https://www.linkedin.com/in/dtiwari/) · [GitHub](https://github.com/DjayGenAI)

<sub>Shared as a knowledge resource. Opinions and approaches are my own.</sub>
