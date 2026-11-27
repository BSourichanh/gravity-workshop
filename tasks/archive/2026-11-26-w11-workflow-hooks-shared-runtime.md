# Task — `gravity-workflow` : Migration des hooks & politique sécurité sur `_shared.hook_runtime`

- **Task ID :** `TASK-WF-04b`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `f5ec293`)*
- **Vague :** `11`
- **Nom de vague :** `M5 Workflow — Hooks Shared Runtime`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w10-workflow-install-and-validators`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Migrer tous les hooks restants (`pre_tool_guard.py`, `post_tool_format.py`, `session_start_caveman.py`, `safety_policy.py`) et `policy/evaluator.py` de `plugin/hooks/hook_runtime.py` vers `plugin/_shared/hook_runtime.py`, en conservant le comportement fail-closed absolu (`EC-2` : `force_ask` sortie `0` sur stdin vide/malformé/exception dans `pre_tool_guard.py`) et la directive Caveman (`off`/`lite`/`full`/`ultra`/`auto`).

## Décisions figées
- Décision 1 : Aucun hook ne doit plus importer `hooks/hook_runtime.py` avant sa suppression dans `TASK-WF-04c`.
- Décision 2 : `pre_tool_guard.py` reste strictement fail-closed (`force_ask` sortie `0` en cas d'exception).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/pre_tool_guard.py` *(code, 1/5)*
  - `plugin/hooks/post_tool_format.py` *(code, 2/5)*
  - `plugin/hooks/session_start_caveman.py` *(code, 3/5)*
  - `plugin/hooks/safety_policy.py` *(code, 4/5)*
  - `plugin/hooks/policy/evaluator.py` *(code, 5/5)*
  - `tests/test_hooks_runtime.py`, `tests/test_caveman.py`, `tests/test_safety_shell.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** suppression de `hooks/hook_runtime.py` et `dashboard_provider.py` (`TASK-WF-04c`).

## Ancres exactes
- `plugin/hooks/pre_tool_guard.py::main (~L13-L74)` — *importer `_shared.hook_runtime` ; garder `_fallback_emit` fail-closed `force_ask` (`EC-2`)*
- `plugin/hooks/post_tool_format.py::main (~L38-L128)` — *importer `_shared.hook_runtime` ; conserver sortie `{}` 0*
- `plugin/hooks/session_start_caveman.py::main (~L17-L78)` — *importer `_shared.hook_runtime`*
- `plugin/hooks/safety_policy.py::first_str_arg (~L1-L169)` — *remplacer `from hook_runtime import ...` (`~L11`) par `_shared.hook_runtime`*
- `plugin/hooks/policy/evaluator.py::evaluate_tool_call (~L14-L699)` — *remplacer `from hook_runtime import ...` (`~L14`) par `_shared.hook_runtime`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 750` L par module, fail-closed `EC-2`, permissions exécutables `chmod 0755` préservées sur tous les scripts sous `plugin/hooks/` et `plugin/scripts/` (fix `100644` hérité de `main`).

## Critères d'acceptation & Vérifications obligatoires
- [x] `0` import de `hooks.hook_runtime` dans `plugin/hooks/`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_hooks_runtime.py tests/test_caveman.py tests/test_safety_shell.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers migrés, résultats tests hooks/caveman/safety et confirmation `CHANGELOG.md`.
