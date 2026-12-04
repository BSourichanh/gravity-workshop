# Task — `gravity` : Parcours `os.walk` mono-passe, `TimeoutExpired`, `installer_core` & `_shared`

- **Task ID :** `TASK-AUD-06`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `5`
- **Nom de vague :** `Durcissement Shared Kernel & Vérifications Mono-Passe`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-30-w4-gravity-core-security-and-audit-perf`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
`audit_checks.py` et `shared/gravity_shared/validator_core.py` utilisent `Path.rglob("*")` sans élaguer `.git/objects/` et relisent les mêmes fichiers 3–4× (produisant des erreurs dupliquées dans `validator_core.py`), `run_agy_plugin_validate` ne gère pas `subprocess.TimeoutExpired`, et `installer_core.py` utilise `shutil.copytree` avec `symlinks=False` + `assert` + `shutil.rmtree`. Cette tâche durcit `validator_core.py`, `installer_core.py`, `audit_checks.py` et synchronise `plugin/_shared/` dans le worktree.

## Décisions figées
- Décision 1 : Remplacer `rglob("*")` par `os.walk(..., topdown=True)` élaguant `SKIP_DIRS` avant descente dans `.git`, `__pycache__`, `node_modules`, `.venv`, avec une seule passe de lecture par fichier.
- Décision 2 : Exécuter `python3 scripts/sync_shared.py --apply --repos gravity` en worktree après modification de `shared/gravity_shared/`, afin que `plugin/_shared/` et `plugin/.shared_manifest.json` restent 100 % alignés (la propagation vers les 3 compagnons sera exécutée en Phase 4).
- Décision 3 : Conserver `audit_checks.py` (`704 L`) et `validator_core.py` (`615 L`) strictement `< 800 L`.

## Périmètre (`5` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/validator_core.py` *(code, `< 800 L`)*
  - `shared/gravity_shared/installer_core.py` *(code)*
  - `plugin/_shared/validator_core.py` *(code, projeté depuis `shared/` via `sync_shared.py --apply --repos gravity`)*
  - `plugin/_shared/installer_core.py` *(code, projeté depuis `shared/` via `sync_shared.py --apply --repos gravity`)*
  - `scripts/audit_checks.py` *(code, `< 800 L`)*
  - `plugin/.shared_manifest.json` *(manifeste JSON SHA-256 régénéré par `sync_shared.py`, non-code Python)*
  - `tests/test_shared_validator.py` *(test, non-code)*
  - `tests/test_shared_installer.py` *(test, non-code)*
  - `tests/test_audit_ecosystem.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `shared/gravity_shared/{path_safety,atomic_io,file_lock}.py`, `plugin/core/*`, `scripts/audit_ecosystem.py`.

## Ancres exactes
- `shared/gravity_shared/validator_core.py::_scan_text_hygiene (~L498-L509)`, `validate_plugin_tree (~L543-L555)`, `run_agy_plugin_validate (~L568-L580)`, `fix_python_cmd (~L175-L195)` — remplacer `rglob("*")` par `os.walk` élagué mono-passe sans doublon d'erreur, gérer `(subprocess.TimeoutExpired, OSError)` dans `run_agy_plugin_validate` (retour `rc=124`/`127`), et protéger `fix_python_cmd` contre symlink/`JSONDecodeError`.
- `shared/gravity_shared/installer_core.py::install_copy (~L365-L375)` & `uninstall_plugin (~L435-L455)` — éviter le déréférencement silencieux des symlinks (`symlinks=True` ou rejet explicite à la copie), remplacer `assert target_dir is not None` par un garde explicite, et utiliser `_best_effort_remove` à la place de `shutil.rmtree` sur jonctions.
- `plugin/_shared/validator_core.py::validate_plugin_tree (~L498-L580)` — projeté exclusivement via `python3 scripts/sync_shared.py --apply --repos gravity`.
- `plugin/_shared/installer_core.py::install_copy (~L365-L455)` — projeté exclusivement via `python3 scripts/sync_shared.py --apply --repos gravity`.
- `scripts/audit_checks.py::_iter_repo_files (~L436-L448)` & `check_shared_sync (~L298-L378)` — élaguer `SKIP_DIRS` via `os.walk`, unifier détection `\r` (`b"\r"` en plus de `b"\r\n"`), utiliser `is_symlink_or_junction`, et corriger l'état `in_fence` Markdown (`~L595`).
- `tests/test_shared_validator.py` — tests `TimeoutExpired` sur `run_agy_plugin_validate` et non-duplication d'erreurs encodage.
- `tests/test_shared_installer.py` — test rejet symlink `install_copy` et suppression jonction `uninstall_plugin`.
- `tests/test_audit_ecosystem.py` — test `os.walk` élaguant `.git` et parité `sync_shared`.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé, `sync_shared.py --check --repos gravity` OK.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-4` (`_shared` & `audit_checks`) : `os.walk` élagué mono-passe, `TimeoutExpired` géré, `installer_core` sans déréférencement symlink / `assert` / `rmtree`, parité `sync_shared --check --repos gravity`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity
  python3 plugin/scripts/validate.py --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, sortie exacte de `sync_shared.py --check --repos gravity`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
