# Task — `gravity-workflow` : `install.py` (~75 L) & `validate.py`/`validators/*` minces sur `_shared`

- **Task ID :** `TASK-WF-04a`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `95f3a85`)*
- **Vague :** `10`
- **Nom de vague :** `M5 Workflow — Installer & Validators`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w9-workflow-worktrees-swarm-and-runner`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Remplacer le monolithe FAIL `gravity-workflow/install.py` (`1 762` L `[main]` / `1 877` L `[dev]`) par un lanceur mince (`~75` L) déléguant à `_shared.installer_core` (tout en conservant le bootstrap workspace & nettoyage optionnel de `uninstall.py`), et slimmer `plugin/scripts/validate.py` + `plugin/scripts/validators/{base,plugin_validator,workspace_validator}.py` (`< 350` L / module) sur `_shared.validator_core` (incluant suppression de la référence obsolète à `hooks/hook_runtime.py` dans `validators/base.py:483` et `plugin_validator.py:322`).

## Décisions figées
- Décision 1 : Conserver `uninstall.py` (28 L) inchangé en tant que wrapper vers `install.main(["--uninstall", ...])`.
- Décision 2 : Conserver la validation workspace spécifique (`.agents/rules/`, `@include`, `profile.json`) dans `workspace_validator.py` (`< 350` L) et déléguer la validation générique plugin à `_shared.validator_core`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `install.py` *(code, 1/5)*
  - `plugin/scripts/validate.py` *(code, 2/5)*
  - `plugin/scripts/validators/base.py` *(code, 3/5)*
  - `plugin/scripts/validators/plugin_validator.py` *(code, 4/5)*
  - `plugin/scripts/validators/workspace_validator.py` *(code, 5/5)*
  - `tests/test_install.py`, `tests/test_uninstall.py`, `tests/test_validators.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** migration des hooks sur `_shared.hook_runtime` (`TASK-WF-04b`), `dashboard_provider.py` (`TASK-WF-04c`).

## Ancres exactes
- `install.py::main (~L39-L1650)` — *remplacer les `1 762` L par un lanceur `~75` L sur `_shared.installer_core` (conserver hooks post-install workspace via helper dédié)*
- `plugin/scripts/validate.py::main (~L19-L140)` — *déléguer à `_shared.validator_core` + `workspace_validator` (< 180 L)*
- `plugin/scripts/validators/base.py::Report (~L88-L737)` — *déléguer utilitaires communs à `_shared.validator_core` (< 250 L) et retirer refs `hook_runtime` (`~L483`)*
- `plugin/scripts/validators/plugin_validator.py::validate_plugin (~L60-L445)` — *déléguer à `_shared.validator_core` (`ALLOWED_LOCAL_MODULES` incluant `_shared`, `dashboard_provider`, `< 250` L)*
- `plugin/scripts/validators/workspace_validator.py::validate_workspace (~L28-L293)` — *appuyer sur `_shared.validator_core` (`< 300` L)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, 11 flags CLI `C11` intacts, `< 350` L par module, permissions exécutables `chmod 0755` imposées sur `plugin/scripts/` et `plugin/hooks/` (correction des échecs `100644` hérités de `main` dans `test_install`/`test_validators`).

## Critères d'acceptation & Vérifications obligatoires
- [x] `install.py ~75` L, chaque fichier `validators/*.py < 350` L ; `test_install.py`, `test_uninstall.py`, `test_validators.py` verts.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_install.py tests/test_uninstall.py tests/test_validators.py
  ```

## Retour attendu pour l'atelier
Fournir tailles finales, résultats tests `install`/`uninstall`/`validators` et confirmation `CHANGELOG.md`.
