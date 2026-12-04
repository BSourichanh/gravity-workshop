# Task — `gravity-workflow` : Isolation worktrees & garde transcript sur Stop

- **Task ID :** `TASK-WF-06`
- **Spec ID :** `SPEC-UX-06`
- **Spec source :** `specs/archive/2026-12-01-dashboard-gravity-only-hardening.md`
- **Acceptance Criteria Covered :** `AC-5`, `AC-6`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Durcissement Gravity-only Dashboard`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Dans `../gravity-workflow`, le hook `Stop` (`stop_session_logger.py`) s'exécute sur toutes les conversations Antigravity et déclenche `evolve_on_stop` -> `state_writer._register_active_workspace`, enregistrant des dépôts et worktrees non-Gravity (ex. `artichaos`) dans `$GRAVITY_HOME/workflow/live_workspaces.json`. De plus, `scripts/dashboard_provider.py` lit `live_workspaces.json` et `workspaces/` sans filtrer `is_worktree_path`, exposant ces worktrees via le SPI `workflow`.

## Décisions figées
- Décision 1 (`AC-5`) : Dans `state_writer.py::_register_active_workspace`, utiliser `_shared.transcript_reader.is_worktree_path(str(ws_root))` et retourner sans écriture si `True`.
- Décision 2 (`AC-5`) : Dans `scripts/dashboard_provider.py` (`_load_registered_workspaces_ro`, `_scan_workspaces_dir_ro`), filtrer en RO toute entrée dont `is_worktree_path(ws_path)` est `True` afin d'ignorer immédiatement d'anciens résidus dans `live_workspaces.json`.
- Décision 3 (`AC-5`) : Dans `hooks/stop_session_logger.py::main`, quitter en no-op (`{}`) si `is_worktree_path(str(ws_root))` est `True` ; sinon, si un fichier transcript existe sur disque (`transcriptPath` ou `$ANTIGRAVITY_BRAIN_DIR/<cid>/.system_generated/logs/transcript.jsonl`), inspecter ses `USER_INPUT` et quitter en no-op s'il ne contient aucune commande Gravity (`/gravity-workflow`, `/gravity-architect`, `/gravity-bridge`, `/gravity <non-consultatif>`) ni `/caveman`. Préserver le comportement existant lorsqu'aucun fichier transcript n'existe sur disque (`tests/test_hooks_runtime.py`).
- Décision 4 (`AC-6`) : Laisser `hooks/pre_tool_guard.py` globalement fail-closed (`evaluate_tool_call` inchangé) ; sa journalisation éventuelle `record_live_event` est déjà protégée côté worktree par `state_writer._register_active_workspace`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/observability/state_writer.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/hooks/stop_session_logger.py` *(code)*
  - `tests/test_hooks_runtime.py` *(test, non-code)*
  - `tests/test_sidecar_widget.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks/pre_tool_guard.py`, `plugin/_shared/`.

## Ancres exactes
- `plugin/observability/state_writer.py::_register_active_workspace (~L139-L175)` — *importer `is_worktree_path` depuis `_shared.transcript_reader` et retourner sans écriture si `is_worktree_path(str(ws_root))` est `True`*
- `plugin/scripts/dashboard_provider.py::_load_registered_workspaces_ro (~L128-L157)` et `_scan_workspaces_dir_ro (~L160-L194)` — *ignorer en lecture seule tout workspace dont `is_worktree_path(ws_path)` est `True`*
- `plugin/hooks/stop_session_logger.py::main (~L17-L84)` — *no-op si `is_worktree_path(str(ws_root))`, ou si le transcript présent sur disque ne contient aucun `USER_INPUT` Gravity/`/caveman` (préserver le fallback quand aucun transcript n'existe sur disque)*
- `tests/test_hooks_runtime.py (~L90-L210)` — *ajouter tests sur worktree ignoré, session avec transcript non-Gravity ignorée (`0` écriture `runs.jsonl`/`live_workspaces.json`), session avec `/gravity-workflow` ou `/caveman` journalisée, tout en préservant les tests existants sans transcript*
- `tests/test_sidecar_widget.py` — *tester le filtrage RO des worktrees dans `dashboard_provider.py` et `_register_active_workspace`*
- `CHANGELOG.md` — *entrée `Fixed` sous `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L`, `0` modification de `plugin/_shared/` ni `pre_tool_guard.py`, `"python3"` dans manifests.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-5` : Aucun worktree ni session avec transcript non-Gravity/`/caveman` n'écrit dans `live_workspaces.json` ; `dashboard_provider.py` filtre les worktrees résiduels en RO.
- [ ] `AC-6` : `test_hooks_runtime.py` existant et nouveaux tests 100 % PASS.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
