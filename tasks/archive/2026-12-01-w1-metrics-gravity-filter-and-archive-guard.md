# Task — `gravity-metrics` : Filtre consultatif SPI-2, indexation et garde-fou archivage

- **Task ID :** `TASK-MET-07`
- **Spec ID :** `SPEC-UX-06`
- **Spec source :** `specs/archive/2026-12-01-dashboard-gravity-only-hardening.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-4`, `AC-6`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Durcissement Gravity-only Dashboard`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Dans `../gravity-metrics`, (1) `prompt_classifier.is_gravity_session_prompt` ne filtre pas encore les commandes consultatives `/gravity-architect` (`status|init|sync|...`) et `/gravity-workflow` (`status|evals|init|help`) alignées sur `SPI-2` ; (2) `history.build_recorded_index` n'expose pas `window_mode`, `features_used`, `user_inputs` ni `root_last_step_index` dans les résumés `live-meta` consommés par `gravity` ; (3) `agent_tree.load_known_child_conversation_ids` ignore `swarm/members.json`, et `store.archive_conversation` n'empêche pas d'archiver un sous-agent ou un transcript à `0 USER_INPUT`.

## Décisions figées
- Décision 1 (`AC-1`) : Aligner `prompt_classifier.is_gravity_session_prompt` avec la même règle consultative que `gravity` : exclure `/gravity-architect` nu et `{"init", "add", "sync", "status", "archive", "audit", "help"}`, ainsi que `/gravity-workflow` nu et `{"status", "evals", "init", "help"}` (même après préfixes `{"evo", "quick", "standard", "deep", "--no-verify", "unsafe", "slow", "fast"}`), tout en gardant `True` pour `/gravity-workflow quick|standard|deep|evo` sans autre token, `/gravity-bridge*` et `/gravity init`.
- Décision 2 (`AC-2`) : Dans `history.build_recorded_index`, exposer `window_mode`, `features_used`, `user_inputs` et `root_last_step_index` dans chaque entrée résumée (`recent_archived` & `recorded_by_cid`), sans modifier `plugin/scripts/dashboard_provider.py` (`794 L`).
- Décision 3 (`AC-4`) : Dans `agent_tree.load_known_child_conversation_ids`, scanner aussi `.system_generated/swarm/members.json` (en excluant `role == "coordinator"` et `member_cid == parent_cid`). Dans `store.archive_conversation`, si `not force`, lever `ValueError` lorsque `cid` figure dans `load_known_child_conversation_ids(brain_dir)` ou `is_bridge_child_conversation(...)`, ou lorsque `not update_sealed` et `tx["first_prompt_raw"] is None`. Ne pas bloquer `cli.py add` sur prompts non-slash (`test_technical_and_workspace.py`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/prompt_classifier.py` *(code)*
  - `plugin/metrics/history.py` *(code)*
  - `plugin/metrics/agent_tree.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `tests/test_session_continuity_and_phases.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `tests/test_capture_start_and_pending.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/dashboard_provider.py` (`794 L`), `plugin/_shared/`.

## Ancres exactes
- `plugin/metrics/prompt_classifier.py::is_gravity_session_prompt (~L76-L86, ~L334-L347)` — *exclure `/gravity-architect` nu + consultatifs (`init|add|sync|status|archive|audit|help`) et `/gravity-workflow` nu + préfixes + consultatifs (`status|evals|init|help`), préserver `/gravity-workflow quick|standard|deep|evo`, `/gravity-bridge*`, `/gravity init`*
- `plugin/metrics/history.py::build_recorded_index (~L354-L401)` — *ajouter `window_mode`, `features_used`, `user_inputs`, `root_last_step_index` au dict résumé de chaque record*
- `plugin/metrics/agent_tree.py::load_known_child_conversation_ids (~L234-L294)` — *scanner également `.system_generated/swarm/members.json` et ajouter chaque `conversation_id` worker (`role != "coordinator"` et `member_cid != parent_cid`)*
- `plugin/metrics/store.py::archive_conversation (~L349-L430)` — *si `not force`, rejeter par `ValueError` tout `cid` enfant connu/bridge ou tout transcript sans `USER_INPUT` (`tx["first_prompt_raw"] is None` hors `update_sealed`)*
- `tests/test_session_continuity_and_phases.py` — *tester `is_gravity_session_prompt` consultatif (en préservant `test_bridge_v030.py`)*
- `tests/test_dashboard_provider.py` — *tester les champs étendus de `live-meta`/`build_recorded_index`*
- `tests/test_capture_start_and_pending.py` — *tester détection `swarm/members.json` et rejet `archive_conversation` sur sous-agent / 0 `USER_INPUT` (en préservant `test_technical_and_workspace.py`)*
- `CHANGELOG.md` — *entrée `Fixed` sous `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L`, `0` modification de `plugin/scripts/dashboard_provider.py` (`794 L`) ni `plugin/_shared/`, `"python3"` dans manifests.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : Commandes consultatives `/gravity-architect` et `/gravity-workflow` exclues sans régression sur `quick`/`bridge`/`init`.
- [ ] `AC-2` : `build_recorded_index` expose `window_mode`, `features_used`, `user_inputs`, `root_last_step_index` dans `live-meta`.
- [ ] `AC-4` : `archive_conversation` rejette sous-agents (`subagents/` + `swarm/members.json` + bridge) et transcripts à `0 USER_INPUT` par défaut.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
