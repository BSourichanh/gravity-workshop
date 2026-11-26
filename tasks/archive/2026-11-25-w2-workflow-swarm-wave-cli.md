# Task — `gravity-workflow` : Helper CLI `swarm_wave.py` et bascule docs/skills sur Swarm optimisé

- **Vague :** `4`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-workflow-execution-engine`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-swarm-default-orchestration-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Fournir un helper CLI déterministe (`0` token LLM) `plugin/workflows/swarm_wave.py` consommant `wave_plan_v1` pour orchestrer les worktrees multi-dépôts et la topologie Swarm optimisée, puis basculer les skills, fiches de référence et docs de `gravity-workflow` sur `swarm` par défaut (en instruisant l'appel direct de l'outil `swarm`), tout en gardant `run_workflow` (`wave_runner.py` / `review_pipeline.py`) en opt-in explicite et pour `/gravity-workflow evals`.

## Décisions figées
- Décision 2 : `swarm_wave.py` (`100 %` stdlib, `< 450 L`) expose 4 sous-commandes CLI (`prepare`, `diff`, `apply`, `cleanup`) sur `wave_plan_v1` ; en mono-dépôt, les guides prescrivent `swarm(..., workspace="share")`.
- Décision 3 : `prepare` produit des `builder_briefs` publics ultra-compacts (`<= 700` chars, pointeurs `plan_file`/`worktree`, consigne Caveman 1 ligne, `BUILDER_HYGIENE_DIRECTIVE`, interdiction `git commit/push/tag`, 0 contenu inline) et calcule `reviewer_topology` (`quick` → `1` reviewer mutualisé rapide `flash` ; `standard`/`deep` → `1` reviewer indépendant/tâche `pro` si `allow_pro=true`, sinon `flash` ; `monitor: false`).
- `diff` génère les patches unifiés + `reviewer_briefs` à froid pointant sur `.patch` et `plan_file`. `apply` applique sélectivement les tâches `PASS` sur `dev` via `apply_verified_patch(..., cleanup_worktree=True)`. `cleanup` est idempotent (`try/finally`).
- `SKILL.md` (`<= 6 000` o UTF-8, actuel `5 710` o) et `05-workflows-and-routing.md` doivent explicitement instruire l'appel de l'outil `swarm` par défaut.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/workflows/swarm_wave.py`, `tests/test_swarm_wave.py`, `plugin/skills/gravity-workflow/SKILL.md`, `plugin/skills/gravity-workflow/references/00-quick-start.md`, `plugin/skills/gravity-workflow/references/03-subagents-architecture.md`, `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`, `docs/modes-and-routing.md`, `docs/agents-and-workflows.md`, `docs/architecture.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md`.
- **Exclu :** modification de `profile_engine.py`, `wave_runner.py`, `review_pipeline.py`, `patch_apply.py`, `evals/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/workflows/swarm_wave.py::prepare_wave,extract_wave_diffs,apply_wave,cleanup_wave,main (~L1-L450)` — *(nouveau fichier, 100 % stdlib Python 3.10+, `< 450 L`, LF, no-BOM)* réutilisant `patch_apply.py` (`resolve_worktree_base`, `create_repo_worktree`, `_read_worktree_patch`, `_safe_save_verified_patch`, `apply_verified_patch`, `cleanup_worktree_best_effort`, `collect_changed_files`, `caveman_directive`, `BUILDER_HYGIENE_DIRECTIVE`, `load_level_preset_for_ws`), validation *fail-closed* `wave_plan_v1` (`schema_version == "wave_plan_v1"`, `repo_root` git, `expected_branch`, statuts non bloqués), état JSON persistant sous `<worktree_base>/swarm-wave-<id>.json`.
- `tests/test_swarm_wave.py` — *(nouveau, auto-découvert par `test_unit.py`)* tests unitaires sur dépôts git temporaires couvrant `prepare` (worktree détaché créé, brief `<= 700` chars sans contenu inline, `expected_branch` fail-closed, topologie `quick` mutualisée vs `standard`/`deep` indépendante), `diff` (extraction `.patch` + `reviewer_briefs`), `apply` (application sélective `PASS` sur `dev` + cleanup) et `cleanup` (idempotent, `dev` intact).
- `plugin/skills/gravity-workflow/SKILL.md (~L14-L38, ~L50, ~L58)` — instruire l'appel par défaut de l'outil `swarm` optimisé (`swarm_wave.py` multi-dépôts, `workspace="share"` mono-dépôt), exposer `--engine <swarm|run_workflow>` sur `profile_engine.py`, garder `run_workflow` opt-in & `evals` ; **rester strictement `<= 6 000` octets UTF-8**.
- `plugin/skills/gravity-workflow/references/00-quick-start.md (~L23)` — mentionner `execution_engine: "swarm"` dans les défauts `profile.json`.
- `plugin/skills/gravity-workflow/references/03-subagents-architecture.md (~L11-L37)` — aligner les recommandations modèles/cross-model sur la topologie Swarm optimisée par défaut.
- `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md (~L4-L63)` — basculer matrice, arbre de décision, composants et protocole de vagues sur `swarm` + `swarm_wave.py` par défaut, et `run_workflow` (`wave_runner.py` / `review_pipeline.py`) en opt-in (`--engine run_workflow`) & `evals`.
- `docs/modes-and-routing.md (~L11-L67)` — documenter `--engine <swarm|run_workflow>` et `execution_engine: "swarm"` par défaut.
- `docs/agents-and-workflows.md (~L25-L54)` — documenter `swarm_wave.py` et l'arbre de décision Swarm par défaut (`run_workflow` opt-in).
- `docs/architecture.md (~L52-L103)` — ajouter `swarm_wave.py` dans l'arborescence `plugin/workflows/`.
- `README.md (~L22-L58)` & `plugin/README.md (~L16-L17)` — présenter Swarm optimisé + `swarm_wave.py` comme moteur par défaut et `run_workflow` en opt-in / evals.
- `CHANGELOG.md (~L8-L57)` — compléter `## [Unreleased]` (`### Added`, `### Changed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, aucun jargon `Module XX`, aucun chemin personnel codé en dur.
- `plugin/skills/gravity-workflow/SKILL.md <= 6 000` octets UTF-8.
- Parité `plugin/templates/` ↔ `workspace-template/` intacte.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `swarm_wave.py` passe `prepare` / `diff` / `apply` / `cleanup` en mode fail-closed et respecte `< 450` lignes.
- [ ] `SKILL.md` (`<= 6 000` o) et `05-workflows-and-routing.md` instruisent l'appel par défaut de `swarm` (`run_workflow` opt-in & evals).
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  python plugin/scripts/test_unit.py
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), taille exacte en octets UTF-8 de `SKILL.md`, sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
