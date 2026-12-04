# Task — `gravity-workflow` : Correction `RuntimeError` sur `Path.expanduser()` dans `policy/paths.py`

- **Task ID :** `TASK-WF-07`
- **Spec ID :** `SPEC-WF-03`
- **Spec source :** `specs/archive/2026-12-03-workflow-paths-expanduser-guard.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fix RuntimeError expanduser PreToolUse`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Éviter le crash `RuntimeError: Could not determine home directory.` levé par `Path(cleaned).expanduser()` dans `_is_active_plugin_protected_path` et `_is_active_plugin_root_path` lorsque `PreToolUse` inspecte un jeton débutant par `~` suivi d'un nom d'utilisateur inexistant (ex. `~10.1`, `~80-250`, `~1/15` dans un message `python3` / script inline / littéral AST), tout en préservant intégralement l'auto-protection du plugin actif (`~/` réel, chemins absolus/relatifs et traversals `~10.1/../../...`).

## Décisions figées
- Décision 1 : Extraire `_resolve_candidate_path(path, ws_root=None, hooks_dir=None) -> Optional[Path]` dans `plugin/hooks/policy/paths.py` en utilisant `os.path.expanduser(cleaned)` puis `Path(expanded)` et en capturant `(OSError, ValueError, RuntimeError)`.
- Décision 2 : Refactoriser `_is_active_plugin_protected_path` et `_is_active_plugin_root_path` pour déléguer la résolution à `_resolve_candidate_path` (DRY), sans modifier les signatures ni les exports de `safety_policy.py`.
- Décision 3 : Ajouter des tests de non-régression unitaires et bout-en-bout (`pre_tool_guard.py`) dans `tests/test_safety_paths.py`, et mettre à jour `docs/safety-and-hooks.md` + `CHANGELOG.md` (`[Unreleased]`) dans le même worktree.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/policy/paths.py` *(code, 1 fichier)*
  - `tests/test_safety_paths.py` *(test, non-code)*
  - `docs/safety-and-hooks.md` *(doc vivante, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks.json`, `plugin/hooks/pre_tool_guard.py`, `plugin/_shared/*`, `plugin/hooks/policy/git_and_fs.py`, `plugin/hooks/policy/python_ast*.py`, `plugin/hooks/policy/evaluator.py`.

## Ancres exactes
- `plugin/hooks/policy/paths.py::_is_active_plugin_protected_path (~L55-L76)` — *extraire et appeler `_resolve_candidate_path` avec `os.path.expanduser()` et capture `(OSError, ValueError, RuntimeError)`*
- `plugin/hooks/policy/paths.py::_is_active_plugin_root_path (~L78-L94)` — *réutiliser `_resolve_candidate_path` (DRY)*
- `tests/test_safety_paths.py::TestSafetyPaths (~L16-L250)` — *ajouter tests non-régression tilde non résolvable (`~10.1`, `~80-250`, `~1/15`) en `run_command` Python + AST inline, protection `~/` + traversal `~10.1/../../...` vers le plugin actif (`deny`), et exécution subprocess `pre_tool_guard.py` sans `force_ask`/`RuntimeError`*
- `docs/safety-and-hooks.md (~L13-L27)` — *documenter la tolérance aux jetons tilde non résolvables (`~10.1`) dans la résolution des chemins protégés*
- `CHANGELOG.md (~L8-L38)` — *ajouter entrée `### Fixed` pour `TASK-WF-07` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-workflow`), 100 % Python 3.10+ stdlib, UTF-8 sans BOM, LF, `"python3"` dans `hooks.json`.
- KISS, DRY, SOLID ; préserver les symboles exportés de `plugin/hooks/policy/paths.py` et `plugin/hooks/safety_policy.py`.
- Ne pas exécuter `git commit`/`git push` depuis un sous-agent/worktree (réservé au chef d'orchestre après validation).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Aucun `RuntimeError` ni `force_ask` parasite sur `run_command` (`python`/`python3`) ou littéral AST contenant `~10.1`, `~80-250`, `~1/15`, `~unknownuser/foo` (`AC-1`).
- [ ] Auto-protection `deny` conservée sur `~/...`, chemins relatifs/absolus et traversal `~10.1/../../...` vers le plugin actif (`AC-2`).
- [ ] `docs/safety-and-hooks.md` et entrée `[Unreleased]` de `CHANGELOG.md` mis à jour en worktree (`AC-3`).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && agy plugin validate ./plugin --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
