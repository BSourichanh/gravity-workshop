# Task — `gravity` : `installer_core.py` (11 flags) & synchroniseur SHA-256 `sync_shared.py`

- **Task ID :** `TASK-SHARED-03`
- **Spec ID :** `SPEC-SHARED-02`
- **Spec source :** `specs/2026-11-26-spec-shared-02-installer-validator-sync.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `3`
- **Nom de vague :** `M3 Socle Partagé — Installer & Sync`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w1-gravity-shared-primitives`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Créer `shared/gravity_shared/installer_core.py` (unifiant les 4 installeurs `install.py` 11 flags avec rollback, réécriture `"python3"` Windows, `_is_symlink_or_junction` et retry `WinError 5/32/33`) et `scripts/sync_shared.py` (projection déterministe vers `<repo>/plugin/_shared/` + `.shared_manifest.json` SHA-256 avec `--apply`, `--check`, `--json`).

## Décisions figées
- Décision 1 : Conserver les 11 flags exacts (`C11`) et l'enregistrement `$GRAVITY_HOME/core/sources.json` (`C5`).
- Décision 2 : `sync_shared.py --check` est strictement fail-closed (`exit 1` dès qu'un fichier `_shared/` ou `.shared_manifest.json` manque ou diverge en SHA-256).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/installer_core.py` *(code, 1/5)*
  - `scripts/sync_shared.py` *(code, 2/5)*
  - `tests/test_shared_installer.py`, `tests/test_sync_shared.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** remplacement des `install.py` des 4 dépôts (M4/M5).

## Ancres exactes
- `shared/gravity_shared/installer_core.py::run_installer (~L1-L520)` — *new file : moteur 11 flags (`--scope`, `--workspace`, `--target`, `--method`, `--force`, `--skip-validate`, `--strict`, `--no-fix-python`, `--dry-run`, `--check`, `--uninstall`), rollback transactionnel, `sources.json` (réf. `gravity/install.py ~L229-L660` & `gravity-workflow/install.py ~L324-L733`)*
- `scripts/sync_shared.py::sync_shared_plugins (~L1-L260)` — *new file : projection `gravity/shared/gravity_shared/*.py` -> `*/plugin/_shared/` + `.shared_manifest.json` SHA-256 (`--apply`, `--check`, `--json`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 550` L par module, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `installer_core.py` et `sync_shared.py` `< 550` L chacun, 100 % stdlib.
- [ ] `sync_shared.py --check` détecte toute modification ou suppression dans `plugin/_shared/` ou `.shared_manifest.json`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest tests/test_shared_installer.py tests/test_sync_shared.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers créés, résultats des tests (`test_shared_installer.py`, `test_sync_shared.py`) et confirmation `CHANGELOG.md`.
