# Task — `gravity-workflow` : Décomposition SRP de `policy/python_ast.py` (4 modules < 650 L)

- **Task ID :** `TASK-WF-01a`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commits `refonte/socle` : `17f4ddf`..`7fc618a`)*
- **Vague :** `6`
- **Nom de vague :** `M5 Workflow — Split Python AST`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune` *(M3 `2026-11-26-w5-gravity-shared-signal-bus-and-spi` archivée `done`)*
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Décomposer le monolithe FAIL `plugin/hooks/policy/python_ast.py` (`1 297` L `[main]` / `1 976` L `[dev]`) en 4 modules SRP `< 650` L chacun : `python_ast_eval.py` (évaluation statique de chaînes/séquences/liaisons), `python_ast_imports.py` (collecte & résolution d'imports dynamiques), `python_ast_readonly.py` (détection hard-deny & appels OS/subprocess/exec/rmtree) et `python_ast.py` (walkers `Pass 1/2` & point d'entrée `inspect_inline_python_code`), en préservant 100 % des tests et le comportement fail-closed `PreToolUse` (`EC-2`).

## Décisions figées
- Décision 1 : Conserver les symboles publics existants de `python_ast.py` (notamment `inspect_inline_python_code`).
- Décision 2 : Chaque module résultant reste strictement `< 650` L et 100 % stdlib Python 3.10+.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/policy/python_ast.py` *(code, 1/5)*
  - `plugin/hooks/policy/python_ast_eval.py` *(code, 2/5)*
  - `plugin/hooks/policy/python_ast_imports.py` *(code, 3/5)*
  - `plugin/hooks/policy/python_ast_readonly.py` *(code, 4/5)*
  - `tests/test_safety_python_ast.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `policy/inline_scripts.py` (`TASK-WF-01b`).

## Ancres exactes
- `plugin/hooks/policy/python_ast.py::inspect_inline_python_code (~L1003-L1297)` — *garder `_walk_python_stmts`, `_inspect_pass2_ast_nodes`, `_inspect_python_ast`, `inspect_inline_python_code` (< 650 L)*
- `plugin/hooks/policy/python_ast_eval.py::_eval_static_str (~L1-L480)` — *new file : extrait de `python_ast.py` (`~L106-L545` `[main]` + extensions `[dev]`)*
- `plugin/hooks/policy/python_ast_imports.py::_collect_python_imports (~L1-L320)` — *new file : extrait de `python_ast.py` (`_PyImports`, `_resolve_dynamic_import_module`, `_collect_python_imports ~L28-L48, ~L546-L648`)*
- `plugin/hooks/policy/python_ast_readonly.py::_inspect_subprocess_call (~L1-L450)` — *new file : extrait de `python_ast.py` (`_raw_code_hard_deny_check`, `_inspect_{rmtree,os_shell,subprocess,exec_spawn,python}_call ~L571-L1002`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L par module, couverture 17 outils & `PreToolUse` fail-closed intacte.

## Critères d'acceptation & Vérifications obligatoires
- [x] Les 4 modules `python_ast*.py` font `< 650` L chacun (`0` FAIL/WARN monolithe).
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_safety_python_ast.py tests/test_safety_shell.py
  ```

## Retour attendu pour l'atelier
Fournir lignes par module `python_ast*.py`, résultat `test_safety_python_ast.py` et confirmation `CHANGELOG.md`.
