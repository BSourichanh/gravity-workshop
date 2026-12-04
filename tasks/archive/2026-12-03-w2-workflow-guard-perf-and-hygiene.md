# Task — `gravity-workflow` : Fast-path `pre_tool_guard.py`, Allowlist `printenv` & Hygiène `SKILL.md`

- **Task ID :** `TASK-UX-11-W2C`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-6`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `2`
- **Nom de vague :** `Intégration Backend & Correctifs P0`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w1-gravity-token-efficiency-ssot`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Réduire la latence du hook `PreToolUse` (`~79 ms/appel` mesurés sur `3 577` appels) sur les outils de lecture/édition grâce à des *lazy imports*, supprimer le faux positif sur la lecture des variables d'affichage (`DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`) sans affaiblir `01-safety-boundaries.md` (`env` et `os.environ` restent strictement bloqués), synchroniser `_shared/token_efficiency.py`, et ajouter les règles d'hygiène contexte dans `SKILL.md`.

## Décisions figées
- Décision 1 : Fast-path *lazy imports* dans `safety_policy.py` / `evaluator.py` : pour `read_file`/`view_file`/`grep_search`/`search_files`/`list_dir`/`find_by_name`/`edit_file`/`write_file`/`replace_file_content`/`multi_replace_file_content`/`write_to_file`, éviter d'importer `python_ast*`, `inline_scripts` et `js_eval`, tout en exécutant exactement les mêmes contrôles secrets + protection harnais (`< 35 ms` médian mesuré en subprocess).
- Décision 2 : Dans `_is_env_dump_segment`, autoriser `printenv <VAR1> [<VAR2>...]` uniquement si **tous** les arguments positionnels (hors `-0`/`--null`) sont dans `{"DISPLAY", "WAYLAND_DISPLAY", "XDG_RUNTIME_DIR", "TERM", "LANG", "LC_ALL", "PWD", "OSTYPE"}` ; maintenir le blocage strict sur `env`, `printenv` sans argument, `printenv <AUTRE>` et `os.environ`, en ajoutant dans le message de refus : `(variables d'affichage autorisees via: printenv DISPLAY WAYLAND_DISPLAY XDG_RUNTIME_DIR)`.
- Décision 3 : Ajouter dans `plugin/skills/gravity-workflow/SKILL.md` les règles concises d'hygiène contexte (déléguer code/tests/captures `.png` vers `/swarm`/sous-agents, batcher Diaulos par jalon sauf blocages/questions urgentes, éviter `schedule` `240–300 s`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/_shared/token_efficiency.py` *(code, projeté depuis `gravity`)*
  - `plugin/hooks/pre_tool_guard.py` *(code)*
  - `plugin/hooks/policy/evaluator.py` *(code)*
  - `plugin/hooks/policy/git_and_fs.py` *(code)*
  - `plugin/.shared_manifest.json` *(métadonnée SHA-256 non-code)*
  - `plugin/skills/gravity-workflow/SKILL.md` *(skill doc, non-code)*
  - `tests/test_safety_paths.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks.json` (matcher conservé intact), `plugin/hooks/policy/python_ast*.py`.

## Ancres exactes
- `plugin/_shared/token_efficiency.py::new_efficiency_acc (~L1-L260)` — *synchronisé depuis `gravity/shared/gravity_shared/token_efficiency.py`*
- `plugin/hooks/pre_tool_guard.py::main (~L52-L108)` — *importer uniquement le chemin minimal avant `evaluate_tool_call` (lazy load pour les analyseurs lourds)*
- `plugin/hooks/policy/evaluator.py::evaluate_tool_call (~L607-L710)` — *router les outils lecture/édition sans importer `python_ast*`/`inline_scripts`/`js_eval`, et enrichir le message de refus `env` avec l'alternative `printenv DISPLAY WAYLAND_DISPLAY XDG_RUNTIME_DIR`*
- `plugin/hooks/policy/git_and_fs.py::_is_env_dump_segment (~L604-L618)` — *autoriser `printenv` uniquement sur l'allowlist stricte `SAFE_ENV_PRINTENV_VARS`, bloquer tout `env` / `printenv` nu / autre variable*
- `plugin/skills/gravity-workflow/SKILL.md (~L1-L60)` — *ajouter règles concises d'hygiène contexte (délégation `/swarm`, batching Diaulos par jalon hors urgences, éviter `schedule` 240–300 s)*
- `tests/test_safety_paths.py (~L16-L260)` — *tester allowlist `printenv DISPLAY`, refus `env | grep DISPLAY`, refus `printenv SECRET_KEY`, protection `.env` sur fast-path `read_file` et benchmark `< 50 ms` subprocess*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-workflow`), 100 % stdlib Python 3.10+, `"python3"` dans `hooks.json`, fail-closed exit 0 garanti.
- Frontière sécurité `01-safety-boundaries.md` 100 % préservée (`read_file .env` et `env` toujours bloqués).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `printenv DISPLAY WAYLAND_DISPLAY` autorisé ; `env`, `printenv` nu et `printenv API_KEY` toujours bloqués avec indice d'alternative dans `reason` (`AC-6`).
- [ ] Fast-path `read_file`/`edit_file` vérifie secrets/tamper sans charger AST (`< 35 ms` médian mesuré) ; `SKILL.md` mis à jour (`AC-6`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && agy plugin validate ./plugin --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, latence médiane mesurée de `pre_tool_guard.py` sur `read_file` avant/après, résumé des tests ajoutés/passés et résultat exact des vérifications.
