---
id: docs-index
layer: warm
domain: index
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: []
files:
  - projects.json
  - AGENTS.md
  - ECOSYSTEM.md
  - templates/repo-standard.md
---

# Index Documentaire Warm (`docs/`)

Point d'entrée IA de `gravity-workshop` (architecture transverse, contrats et dettes).
**Conception M1 (`DEC-ARCH-01`) :** [`conception/00-INDEX.md`](conception/00-INDEX.md) (cahier des charges, userflows, Option C2, plan `M2–M6`).
**Hors-périmètre :** guides utilisateurs publics des plugins (`../<repo>/README.md`, `../gravity/docs/`, `../gravity-workflow/docs/`).

## Chargement progressif (économie de tokens)

1. **Hot** *(chargé d'office)* : [`../AGENTS.md`](../AGENTS.md), [`../ECOSYSTEM.md`](../ECOSYSTEM.md), [`../tracking/antigravity/IMPACT.md`](../tracking/antigravity/IMPACT.md), [`../tracking/projects/`](../tracking/projects/_TEMPLATE.md).
2. **Warm** *(à la demande via cet index)* : charger uniquement les fiches liées à l'intention (`<= 4 000 o`/fiche, hors `docs/conception/`).
3. **Cold** *(sur besoin explicite)* : `audits/`, `specs/archive/`, `tasks/archive/`, `tracking/antigravity/releases/`, `archives/`.

## Table de routage IA → Fiches

| Intention / Besoin | `id` | `domain` | `ssot` | Fiche |
|---|---|---|---|---|
| Topologie 5 dépôts + `gravity_shared` (`DEC-ARCH-01`) | `ecosystem-topology` | `architecture` | `true` | [ecosystem-topology.md](architecture/ecosystem-topology.md) |
| Bounded Contexts, ports `SPI` & DDD/Hexagonal | `hexagonal-and-ddd` | `architecture` | `true` | [hexagonal-and-ddd.md](architecture/hexagonal-and-ddd.md) |
| Registre `module.json`, MCP App & `SPI-1` | `module-registry-and-ui` | `architecture` | `false` | [module-registry-and-ui.md](architecture/module-registry-and-ui.md) |
| Dettes techniques, monolithes & couplages | `known-tech-debt` | `architecture` | `true` | [known-tech-debt.md](architecture/known-tech-debt.md) |
| `$GRAVITY_HOME`, `gravity_shared` & signaux `SPI-3` | `storage-and-signals` | `contracts` | `true` | [storage-and-signals.md](contracts/storage-and-signals.md) |
| Hooks `PreInvocation`..`Stop` (`SessionStart` off) | `hooks-and-safety` | `contracts` | `false` | [hooks-and-safety.md](contracts/hooks-and-safety.md) |
| Pipeline `specs/` → `tasks/` → `wave_plan_v1` → Swarm | `wave-execution-contract` | `contracts` | `true` | [wave-execution-contract.md](contracts/wave-execution-contract.md) |
| Cycle 4 phases, RO strict & séquencement validation | `lifecycle-4-phases` | `workflows` | `true` | [lifecycle-4-phases.md](workflows/lifecycle-4-phases.md) |
| Les 6 portes fail-closed anti-dérive IA (`R2`) | `anti-drift-gates` | `workflows` | `true` | [anti-drift-gates.md](workflows/anti-drift-gates.md) |
| Standard 3 couches, budgets & frontmatter YAML | `documentation-standard` | `workflows` | `true` | [documentation-standard.md](workflows/documentation-standard.md) |
| Carte dense des points d'entrée & symboles | `symbol-map` | `reference` | `false` | [symbol-map.md](reference/symbol-map.md) |

**Traçabilité 1:1 (`M2–M6`) :** [`tracking/TRACEABILITY.md`](../tracking/TRACEABILITY.md).

## Graphe de dépendances

```mermaid
flowchart TD
  IDX[docs-index] --> TOPO[ecosystem-topology]
  IDX --> STD[documentation-standard]
  TOPO --> HEX[hexagonal-and-ddd]
  TOPO --> REG[module-registry-and-ui]
  TOPO --> STOR[storage-and-signals]
  REG --> DEBT[known-tech-debt]
  STOR --> HOOKS[hooks-and-safety]
  STOR --> WAVE[wave-execution-contract]
  WAVE --> LIFE[lifecycle-4-phases]
  WAVE --> GATES[anti-drift-gates]
  LIFE --> GATES
  REG --> SYM[symbol-map]
  WAVE --> SYM
```

## Invariants
- Chaque fiche Warm `docs/**/*.md` (hors `docs/conception/`) reste strictement `<= 4 000 octets`, UTF-8 sans BOM, LF, sans chemin absolu machine.
- Les chemins dans `files:` du frontmatter sont relatifs à la racine de l'atelier (`../<repo>/...`).
