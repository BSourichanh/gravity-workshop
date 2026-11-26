# Task — `gravity` : `install.py` & `validate.py` minces sur `_shared`, `module.json`, `hooks.json` & retrait `workflow_provider`

- **Task ID :** `TASK-CORE-04`
- **Spec ID :** `SPEC-CORE-02`
- **Spec source :** `specs/2026-11-26-spec-core-02-cli-decomposition-and-audit.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `13`
- **Nom de vague :** `M4 Gravity — Installer, Validator & Manifests`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w12-gravity-bundle-and-updater`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Remplacer `gravity/install.py` (`660` L `[main]` / `826` L `[dev]`) par un lanceur mince (`~70` L) déléguant à `_shared.installer_core` ; slimmer `plugin/scripts/validate.py` (`896` L `[main]` / `1 066` L `[dev]` -> `< 350` L) sur `_shared.validator_core` ; aligner `plugin/config/module.json` (`SPI-1` / `SPI-3`) et `plugin/hooks.json` (`dev`) ; supprimer le legacy `workflow_provider.py` et nettoyer les références `gravity-studio` dans les tests/docs de `gravity`.

## Décisions figées
- Décision 1 : Conserver les 11 flags CLI (`C11`) dans `install.py` (délégués à `_shared.installer_core`) pour que `audit_ecosystem.py` les inspecte sans régression.
- Décision 2 : `plugin/hooks.json` garde `"python3"` en source (`C12`) ; `validate.py --fix-python-cmd` réécrit la copie installée sous Windows.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `install.py` *(code, 1/5)*
  - `plugin/scripts/validate.py` *(code, 2/5)*
  - `plugin/config/module.json` *(code/config JSON, 3/5)*
  - `plugin/hooks.json` *(code/config JSON, 4/5)*
  - `plugin/dashboard/providers/workflow_provider.py` *(code supprimé, 5/5)*
  - `tests/test_install.py`, `tests/test_validate.py`, `docs/*.md`, `plugin/skills/gravity/SKILL.md` *(tests & docs, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `scripts/audit_ecosystem.py` (`TASK-CORE-05`).

## Ancres exactes
- `install.py::main (~L31-L660)` — *remplacer l'implémentation dupliquée par un lanceur `~70` L déléguant à `_shared.installer_core`*
- `plugin/scripts/validate.py::validate_plugin (~L1-L896)` — *déléguer à `_shared.validator_core` et ne conserver que les sondes MCP/E2E Core (`< 350` L)*
- `plugin/config/module.json::schema_version (~L1-L40)` — *déclarer métadonnées `SPI-1` / `SPI-3` alignées sur `plugin.json`*
- `plugin/hooks.json::hooks (~L1-L25)` — *new file sur `refonte/socle` : portage `[dev]` branchant `pre_invocation_gravity.py` avec `"python3"`*
- `plugin/dashboard/providers/workflow_provider.py::get_workflow_state (~L1-L330)` — *suppression finale du provider couplé legacy*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `install.py ~70` L, `validate.py < 350` L, `SKILL.md <= 160` car., docs 100 % EN sans `gravity-studio`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_shared.py --check` vert ; `plugin/scripts/validate.py --strict` vert ; `agy plugin validate ./plugin --strict` vert sous chemin non caché.
- [ ] `workflow_provider.py` supprimé ; 0 référence `gravity-studio` dans `gravity/`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_install.py tests/test_validate.py
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir tailles `install.py`/`validate.py`, résultats `test_install`/`test_validate`/`validate --strict` et confirmation `CHANGELOG.md`.
