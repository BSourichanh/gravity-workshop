---
id: lifecycle-4-phases
layer: warm
domain: workflows
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [wave-execution-contract]
files:
  - AGENTS.md
  - docs/conception/05-gouvernance-pm-et-plan-execution.md
  - ../gravity/scripts/audit_ecosystem.py
  - ../gravity/scripts/ecosystem_install.py
  - ../gravity-architect/plugin/scripts/sync_tracking.py
---

# Cycle de Travail en 4 Phases & Portes Anti-Dérive (`R2`)

Protocole opérationnel du chef de projet dans `gravity-workshop` pour toute évolution des 4 dépôts suivis.
**Hors-périmètre :** commandes d'onboarding `init`/`add` (`../gravity-architect/plugin/skills/gravity-architect/SKILL.md`).

## Les 4 phases & les 6 portes (`05 § 2`)

| Phase | Objectif | Outils / Livrables | Porte de sortie (fail-closed) |
|---|---|---|---|
| **1. Conception** | Cadrer besoin, ROI, compatibilité Antigravity et standard dépôts | `research` RO, `/grill-me`, `/plan`, `specs/YYYY-MM-DD-<slug>.md` (`SPEC-*`) | Statut spec `validated` + `AC-*` |
| **2. Planification** | Découper en lots bornés avec ancres code exactes | `research` (`::`/`~L`), `tasks/` (`TASK-*`, `Spec source`), `waves.py --check-waves` | **Portes 1–2** + **1 checkpoint** humain (`Porte 6`) |
| **3. Production** | Exécuter vague par vague sans édition directe depuis la racine | `waves.py --export-wave`, `/swarm` + `swarm_wave.py` (worktrees), `CHANGELOG.md` en worktree | Reviewer à froid + tests locaux + commit `[TASK-*]` sur `refonte/socle` |
| **4. Validation** | Vérifier 100 % fail-closed, pousser/archiver et installer | `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`, archivage, `cli.py record` | **Portes 4–5** vertes, `WIP` propre |

## Règles critiques par phase
- **Mono-workspace (`Porte 3`) :** ouvrir uniquement `gravity-workshop` en session de pilotage (zéro multi-root sur les 5 dépôts pour ne pas saturer `defaultRulesBudget` 20k) ; posture **RO stricte** sur `../gravity*`.
- **3 contrôles avant spec :** (1) ROI/existant, (2) [`IMPACT.md`](../../tracking/antigravity/IMPACT.md), (3) [`repo-standard.md`](../../templates/repo-standard.md) + [`tracking/projects/`](../../tracking/projects/_TEMPLATE.md).
- **Hygiène tokens :** `sync_tracking.py --workspace . --offline --print-delta` (`NO_EDITORIAL_CHANGES` => ne pas relire) ; `research` RO pour explorer ; `/compact` après rédaction des tasks et `> 250k` tokens.
- **Routage profils :** `quick` (docs, templates, UI, CLI simples) ; `standard` (sécurité, hooks, AST, installeurs, `core/`, `gravity_shared`).

## Séquence stricte de clôture (Phase 4)
1. **Contrôles globaux (`Porte 5`) :** `python3 ../gravity/scripts/sync_shared.py --check` puis `python3 ../gravity/scripts/audit_ecosystem.py --verify-parallel --strict --check-installed`. Stopper si `FAIL` ou branche != cible (`refonte/socle` / `dev`).
2. **Archivage atelier (`Porte 4`) :** passer specs/tasks terminées en `done` vers `specs/archive/` et `tasks/archive/`, mettre à jour `ECOSYSTEM.md`/`ROADMAP.md`/`tracking/TRACEABILITY.md`, puis `sync_tracking.py --offline --ack-editorial --print-delta`.
3. **Réinstallation finale :** `python3 ../gravity/scripts/ecosystem_install.py --update --modules <...> --strict` en clôture de Validation seule (jamais mi-vague).
4. **Release (`main` + tag `vX.Y.Z`, `Porte 6`) :** uniquement sur accord humain explicite.
