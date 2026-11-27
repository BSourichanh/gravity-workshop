# Gravity Workshop

Atelier privé de conception, planification par vagues (`specs/`, `tasks/`) et suivi **Hot / Warm / Cold** de l'écosystème **Gravity** (`BSourichanh/gravity-workshop`, architecture `DEC-ARCH-01` Option C2).

> **Posture lecture seule stricte :** aucune modification directe dans les dépôts suivis (`../gravity`, `../gravity-architect`, `../gravity-workflow`, `../gravity-metrics`). Ouvrir uniquement `gravity-workshop` en session de pilotage (`Porte 3`) ; les évolutions sont spécifiées ici puis exécutées sur la branche cible via `/swarm` + `swarm_wave.py` (ou `run_workflow` en opt-in).

## Dépôts suivis (`DEC-ARCH-01`)

| Dépôt | Chemin relatif | Rôle |
|---|---|---|
| **Gravity Core + SSOT** | [`../gravity`](../gravity) | `$GRAVITY_HOME`, registre modules, MCP App `gravity_dashboard` (`SPI-1`), SSOT `shared/gravity_shared/` & `sync_shared.py` |
| **Gravity Architect** | [`../gravity-architect`](../gravity-architect) | Conception, suivi Hot/Cold, `sync_tracking.py`, `waves.py` (`wave_plan_v1`), veille Antigravity |
| **Gravity Workflow** | [`../gravity-workflow`](../gravity-workflow) | Orchestration Swarm / `run_workflow`, garde-fous `PreToolUse`, `evo`, `evals` et `/caveman` |
| **Gravity Metrics** | [`../gravity-metrics`](../gravity-metrics) | Collecte coûts/tokens/sessions, signaux `SPI-3`, lecteur RO `audits/agents/` |

## Arborescence clé & budgets (Hot / Warm / Cold)

- [`AGENTS.md`](AGENTS.md) *(<= 2 500 o)* — Charte chef de projet, mono-workspace (`Porte 3`) et cycle 4 phases.
- [`ECOSYSTEM.md`](ECOSYSTEM.md) *(<= 6 000 o)* — Tableau de bord synthétique, alertes et feuille de route active.
- [`ROADMAP.md`](ROADMAP.md) — Jalons `M1–M6` de la refonte (fusionnés sur `main` ; `refonte/socle` conservée).
- [`projects.json`](projects.json) — Manifeste `schema_version: 6` des dépôts suivis, budgets Hot/Warm et `verify_commands`.
- [`docs/INDEX.md`](docs/INDEX.md) *(Warm `<= 4 000 o`/fiche)* & [`docs/conception/00-INDEX.md`](docs/conception/00-INDEX.md) *(Dossier M1)* — Architecture, contrats `SPI-1..4` et plan d'exécution.
- [`specs/_TEMPLATE.md`](specs/_TEMPLATE.md) & [`tasks/_TEMPLATE.md`](tasks/_TEMPLATE.md) — Gabarits `SPEC-*` / `TASK-*` traçables (`archive/` en couche Cold).
- [`tracking/TRACEABILITY.md`](tracking/TRACEABILITY.md) — Matrice de traçabilité `R1–R4` / `AC-1..AC-6` ↔ `SPEC-*` ↔ `TASK-*`.
- [`tracking/projects/_TEMPLATE.md`](tracking/projects/_TEMPLATE.md) *(<= 3 500 o/fiche)*, [`IMPACT.md`](tracking/antigravity/IMPACT.md) *(<= 6 000 o)* et snapshots gitignorés (`tracking/snapshots/`).
- [`templates/repo-standard.md`](templates/repo-standard.md) — Standard structurel commun des dépôts plugins.
- [`audits/`](audits/agents/README.md) & [`archives/`](archives/README.md) — Couche Cold : audits agents (`audits/agents/`), audits code (`audits/code/`) et archives historiques.

## Commandes de pilotage

```bash
# Synchroniser l'état local + delta éditorial (offline)
python3 ../gravity-architect/plugin/scripts/sync_tracking.py --workspace . --offline --print-delta

# Valider les vagues et la traçabilité Spec -> Task (fail-closed)
python3 ../gravity-architect/plugin/core/waves.py --check-waves --workspace .

# Exécuter la suite E2E complète de l'écosystème (444 tests, sandbox isolée)
python3 ../_e2e_suite/run_e2e.py --target-milestone M6 --json
```

Sous Antigravity, utiliser `/gravity-architect` (lecture seule 0-token, `spec`, `task`, `sync`, `audit`, `archive`).
