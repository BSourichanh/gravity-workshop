# Task — `gravity-workflow` : Décomposition SRP de `policy/inline_scripts.py` (3 modules < 600 L)

- **Task ID :** `TASK-WF-01b`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `ed3abd8`)*
- **Vague :** `7`
- **Nom de vague :** `M5 Workflow — Split Inline Scripts`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w6-workflow-split-python-ast`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Décomposer le monolithe WARN `plugin/hooks/policy/inline_scripts.py` (`1 379` L) en 3 modules SRP `< 600` L chacun : `policy/js_eval.py` (`~540` L : scanning/commentaires/évaluation littéraux & templates JS), `policy/stdin_inspect.py` (`~250` L : détection interpréteurs stdin & affectations PowerShell/pipes) et `policy/inline_scripts.py` (`~580` L : extraction & inspection principale).

## Décisions figées
- Décision 1 : Préserver les signatures importées par `policy/evaluator.py` et `policy/git_and_fs.py` (en particulier le ré-export explicite de `_extract_inline_spec` dans `inline_scripts.py`, aux côtés de `_inspect_inline_script_code`, `_get_stdin_interpreter_kind`, `_inspect_stdin_payload`, `_extract_piped_literal_payload`).
- Décision 2 : Aucun import hors stdlib Python 3.10+.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/policy/inline_scripts.py` *(code, 1/5)*
  - `plugin/hooks/policy/js_eval.py` *(code, 2/5)*
  - `plugin/hooks/policy/stdin_inspect.py` *(code, 3/5)*
  - `tests/test_safety_inline_scripts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `hooks/policy/evaluator.py` (`TASK-WF-04b`).

## Ancres exactes
- `plugin/hooks/policy/inline_scripts.py::_inspect_inline_script_code (~L29-L1164)` — *garder `_extract_inline_spec`, `_expand_ruby_interpolations`, `_tokenize_script_literals`, `_fold_inline_concat`, `_inspect_inline_script_code` (< 600 L)*
- `plugin/hooks/policy/js_eval.py::_eval_js_str_expr (~L1-L540)` — *new file : extrait de `inline_scripts.py` (`~L285-L828`)*
- `plugin/hooks/policy/stdin_inspect.py::_inspect_stdin_payload (~L1-L260)` — *new file : extrait de `inline_scripts.py` (`~L1165-L1379`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 600` L par module, fail-closed `EC-2`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `inline_scripts.py`, `js_eval.py` et `stdin_inspect.py` font `< 600` L chacun.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_safety_inline_scripts.py tests/test_safety_paths.py
  ```

## Retour attendu pour l'atelier
Fournir lignes par module, résultat `test_safety_inline_scripts.py` et confirmation `CHANGELOG.md`.
