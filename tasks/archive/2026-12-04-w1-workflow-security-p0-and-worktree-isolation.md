# Task — `gravity-workflow` : Durcissement P0 `printenv`/globs & isolation worktree

- **Task ID :** `TASK-AUD-07`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-1`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Sécurité P0, Metrics & Socle Partagé`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger les 2 failles de sécurité `P0` de `pre_tool_guard` (`CODE-04-1` : contournement `xargs printenv` et wrappers `exec`/`nice`/`timeout`/`stdbuf` ; `CODE-04-2` : contournement par glob `*`/`?` de l'auto-protection plugin/hooks dans `paths.py`) ainsi que la fuite de répertoires fantômes `workspaces/<wt>` lors d'événements `pre_tool_guard` en `git worktree` (`CODE-04-9`).

## Décisions figées
- Décision 1 : Dans `evaluator.py::_check_segment_inline_or_wrapper`, refuser inconditionnellement `inner_head == "printenv"` dans la branche `xargs`, car `xargs` injecte des noms de variables arbitraires depuis `stdin`. Conserver `evaluator.py` strictement `< 750 L`.
- Décision 2 : Dans `shell_parser.py::_extract_command_head_args_rich`, déballer les wrappers `exec`, `nice`, `timeout` et `stdbuf` (avec leurs options/drapeaux/durées usuels et `--`) exactement comme `env`/`sudo`/`nohup`/`time`/`command`.
- Décision 3 : Dans `paths.py::_resolve_candidate_path`, lorsqu'un chemin contient `*` ou `?`, résoudre le plus long préfixe parent sans glob et le tester contre `active_root` / `active_hooks_dir` avant de retourner `None` (ou retourner la base résolue si elle vise le plugin/hooks protégé).
- Décision 4 : Dans `pre_tool_guard.py::record_live_event` et `state_writer.py::update_live_state`, court-circuiter immédiatement si `is_worktree_path(ws_root)` est vrai afin de ne créer aucun dossier dans `$GRAVITY_WORKFLOW_HOME/workspaces/`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/policy/evaluator.py` *(code)*
  - `plugin/hooks/policy/shell_parser.py` *(code)*
  - `plugin/hooks/policy/paths.py` *(code)*
  - `plugin/hooks/pre_tool_guard.py` *(code)*
  - `plugin/observability/state_writer.py` *(code)*
  - `tests/test_safety_paths.py` *(test, non-code)*
  - `tests/test_hooks_runtime.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/_shared/*` *(traité via `sync_shared.py` après `TASK-AUD-09`)*.

## Ancres exactes
- `plugin/hooks/policy/evaluator.py::_check_segment_inline_or_wrapper (~L197-L323)` — *refuser inconditionnellement `inner_head == "printenv"` sous `xargs` (`~L279-L297`), garder `< 750 L`*
- `plugin/hooks/policy/shell_parser.py::_extract_command_head_args_rich (~L409-L512)` — *déballer `exec`, `nice`, `timeout`, `stdbuf` et leurs options*
- `plugin/hooks/policy/paths.py::_resolve_candidate_path (~L55-L108)` — *gérer les préfixes parents avant `*`/`?` contre `_is_active_plugin_protected_path` et `_is_active_plugin_root_path`*
- `plugin/hooks/pre_tool_guard.py::record_live_event (~L21-L49)` — *ignorer si `is_worktree_path(ws_root)`*
- `plugin/observability/state_writer.py::update_live_state (~L219-L293)` — *ne pas créer `workspaces/<wt>` pour un worktree*
- `tests/test_safety_paths.py` — *couvrir `xargs printenv`, wrappers `exec`/`nice`/`timeout`/`stdbuf`, globs `*`/`?` sur plugin/hooks*
- `tests/test_hooks_runtime.py` — *vérifier absence de `workspaces/<wt>` après `record_live_event`/`update_live_state` en worktree*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-workflow`), 100 % stdlib Python 3.10+, zéro `shell=True`, `evaluator.py < 750 L`, autres `.py < 800 L`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `echo AWS_SECRET_KEY | xargs printenv DISPLAY` et `exec|nice|timeout 5|stdbuf -o0 printenv` sont refusés (`deny`).
- [ ] `rm -rf "~/.gemini/config/plugins/gravity-workflow/*"` et variantes `hooks/*`, `hooks.jso?` sont refusés (`deny`).
- [ ] Un événement `pre_tool_guard` dans un `git worktree` ne crée pas de dossier sous `workspaces/`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-workflow && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, nombre de lignes d'`evaluator.py` et confirmation de l'entrée `CHANGELOG.md`.
