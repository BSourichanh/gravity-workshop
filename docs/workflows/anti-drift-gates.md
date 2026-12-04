---
id: anti-drift-gates
layer: warm
domain: workflows
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [lifecycle-4-phases, wave-execution-contract]
files:
  - AGENTS.md
  - projects.json
  - tracking/TRACEABILITY.md
  - docs/conception/05-gouvernance-pm-et-plan-execution.md
---

# Les 6 Garde-Fous Anti-Dérive IA (`R2`)

Synthèse opérationnelle des garde-fous mécaniques empêchant l'IA de contourner les plans de conception (`docs/conception/05 § 2`, `tracking/TRACEABILITY.md`).

## Matrice des 6 garde-fous fail-closed

| Garde-fou | Règle bloquante | Mécanisme vérifiable | Rejet automatique si… |
|---|---|---|---|
| **Traçabilité `Spec -> Task -> Wave`** | Toute task active dérive d'une spec `validated` | `io_utils.py::parse_artifact_file` + `waves.py::validate_waves` (`SPEC-GOV-02`) | `Spec ID` / `Spec source` absent, fichier spec manquant, `Statut != validated`, `AC-*` vide, dépendance manquante ou cyclique, `wave(dep) >= wave(task)`. |
| **Périmètre borné & RO code** | Lots bornés, 0 édition directe `../gravity*` | `waves.py` + `AGENTS.md` + `swarm_wave.py` | `> 5` fichiers code (hors `tests/` et docs), `> 1` task/dépôt/vague, chevauchement `target_files`, ancre `::`/`~L` manquante, ou édition directe hors worktree. |
| **Mono-workspace & budgets** | Contexte borné Hot / Warm / Cold | `AGENTS.md` + `projects.json` v6 + `sync_tracking.py` | Ouverture multi-root des 5 dépôts ; `AGENTS.md > 2 500` B, `ECOSYSTEM.md > 6 000` B, `tracking/projects/*.md > 3 500` B, `IMPACT.md > 6 000` B, Warm `docs/* > 4 000` B. |
| **Commits `[TASK-*]` & hygiène** | Aucune tâche `ready` périmée ni commit orphelin | `atelier_status.py` (`AUD-05-09`) + `[TASK-*]` | Task `ready` dont la spec est archivée/superseded ou dont le code est déjà appliqué ; référence active non-Cold à d'anciens noms retirés. |
| **Audit strict & stdlib 3.10+** | Revue à froid + intégrité `_shared` + 0 monolithe | Reviewer `/swarm` + `sync_shared.py --check` + `audit_ecosystem.py --verify-parallel --strict --check-installed` | Verdict `BLOCKER`/`MAJOR`, écart SHA-256 `plugin/.shared_manifest.json`, `plugin/*.py > 800` L (`WARN --strict`) / `> 1 500` L (`FAIL`), import hors stdlib 3.10+, divergence `--check-installed`. |
| **Validation humaine (prod & release)** | Approbations explicites bornées | Phase 2 -> Phase 3 & Release | Exécution production sans validation humaine ; tout `merge -> main` ou `git tag vX.Y.Z` sans accord humain explicite. |

## Références rapides
- Matrice complète 1:1 (`R1–R4`, `AC-1..6`, `#1–#30`, `EC-1..6`, `C1–12`, `SPI-1..4`, modules) : [`tracking/TRACEABILITY.md`](../../tracking/TRACEABILITY.md).
- Plan détaillé `W1..W17` : [`docs/conception/05-gouvernance-pm-et-plan-execution.md`](../conception/05-gouvernance-pm-et-plan-execution.md).
