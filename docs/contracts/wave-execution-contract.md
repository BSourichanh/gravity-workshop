---
id: wave-execution-contract
layer: warm
domain: contracts
scope: [gravity-workshop, gravity-architect, gravity-workflow]
ssot: true
depends_on: [storage-and-signals]
files:
  - specs/_TEMPLATE.md
  - tasks/_TEMPLATE.md
  - ../gravity-workflow/plugin/workflows/review_pipeline.py
---

# Contrat d'Exécution par Vagues (`wave_plan_v1` & `Porte 1–2`)

Interface fail-closed entre planification (`gravity-architect/core/waves.py`) et exécution isolée (`gravity-workflow` / `/swarm`).
**Hors-périmètre :** guide pas-à-pas du chef de projet ([lifecycle-4-phases.md](../workflows/lifecycle-4-phases.md)).

## Pipeline `specs/` → `tasks/` → `wave_plan_v1` → Worktrees (`refonte/socle`)

```mermaid
flowchart LR
  SPEC["specs/YYYY-MM-DD-slug.md (validated)"] -->|Spec ID + Spec source| TASK["tasks/YYYY-MM-DD-wN-repo-slug.md"]
  TASK -->|validate_waves| CHECK["core/waves.py --check-waves"]
  CHECK -->|export_wave| PLAN["JSON wave_plan_v1"]
  PLAN -->|défaut: swarm| SWARM["swarm_wave.py prepare -> /swarm -> apply -> cleanup"]
  PLAN -->|opt-in: run_workflow| RUNNER["wave_runner.py + worktree_ops.py + patch_apply.py"]
  SWARM --> WT["git worktree isolé -> diff vérifié -> refonte/socle"]
  RUNNER --> WT
```

## Règles fail-closed de validation (`waves.py::validate_waves`)

1. **Traçabilité `Spec -> Task` (`Porte 1`, `TASK-ARCH-01`) :** `Task ID`, `Spec ID`, `Spec source` (fichier existant sous `specs/` avec `Statut: validated`) et `Acceptance Criteria Covered` obligatoires.
2. **Vague entière `>= 1` & dépôt connu :** `target_project` présent dans `projects.json` ; support optionnel de `Nom de vague` (`wave_name`) ; parsing bilingue FR/EN.
3. **Unicité dépôt/vague (`Porte 2`) :** au plus **1 task par dépôt et par vague** (zéro collision `git worktree`).
4. **Disjonction fichiers :** aucun chevauchement de `target_files` intra-vague.
5. **DAG acyclique :** toutes les `dependencies` existent dans `tasks/` à une vague strictement antérieure (`< wave`).
6. **Plafond & ancres :** `<= 5` fichiers code (`MAX_CODE_FILES_PER_TASK = 5`, hors `.md`/`.rst`/`.txt`/`docs/`/`tests/`) et ancres hybrides (`::` ou `~L`) requises sur chaque fichier code.

## Schéma `wave_plan_v1` (`waves.py::export_wave`)
- Bloque tout statut dans `{"draft", "done", "archived", "cancelled"}`.
- Champs JSON : `schema_version` (`"wave_plan_v1"`), `workspace`, `wave`, `wave_name`, `tasks[]` (`id`, `title`, `repo_id`, `repo_root`, `expected_branch`, `profile` `quick|standard|deep`, `plan_file`, `target_files`, `status`, `spec_id`).

## Exécution isolée (`gravity-workflow`)
- **Mode défaut (`swarm_wave.py`, porté M5) :** `prepare` vérifie `expected_branch` (`refonte/socle`), crée worktrees détachés (`$GRAVITY_HOME/workflow/worktrees/` ou `~/gravity-worktrees` sous Snap `/snap/bin/agy`, `EC-6`), génère briefs `<= 700` car. ; `diff` + `apply` via `apply_verified_patch` ; `cleanup`.
- **Mode opt-in (`wave_runner.py`) :** exécution `run_workflow` parallèle *fail-isolated*, skip `Planner` si `plan_file` présent, mise à jour vraie progression `live_state.json`.
- **Invariant absolu :** builders, reviewers et workers `swarm` n'exécutent jamais `git commit`, `git push` ni `git tag`.
