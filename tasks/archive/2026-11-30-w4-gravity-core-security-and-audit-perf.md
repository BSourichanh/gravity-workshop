# Task — `gravity` : Sécurité Core (`bundle`/`updater`/`doctor`/`init_env`) & perf audit

- **Task ID :** `TASK-AUD-05`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `4`
- **Nom de vague :** `Durcissement Sécurité Core & Performance Audit`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-30-w3-gravity-ui-views-and-validator`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
L'audit Core révèle des contournements symlink par `.resolve()` préalable (`updater.py`, `bundle.py`, `init_env.py`), une absence de plafonds de décompression ZIP-bomb et d'atomicité lors de la restauration (`bundle.py`), 7 sous-processus `git` séquentiels par dépôt dans `updater.py`, un `$` non échappé en PowerShell + une étape 3 fragile + des probes SPI-1 `health` séquentielles dans `doctor.py`, et le fait que `audit_ecosystem.py --verify-parallel` ignore silencieusement `--check-installed` et les contrôles statiques.

## Décisions figées
- Décision 1 : Utiliser systématiquement `resolve_gravity_home_raw()` avant `.resolve()` et vérifier `is_symlink_or_junction` sur les répertoires modules cibles avant `mkdir`.
- Décision 2 : Poser des plafonds explicites de décompression ZIP dans `import_bundle` (taille manifeste `<= 2 MiB`, plafonds par entrée et total décompressé via lecture streamée `zf.open`) + backup/rollback simple ou verrou sur restauration.
- Décision 3 : Conserver chaque fichier strictement `< 800 L` (`audit_ecosystem.py` `742 L`, `updater.py` `662 L`, `bundle.py` `644 L`).

## Périmètre (`5` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/core/bundle.py` *(code, `< 800 L`)*
  - `plugin/core/updater.py` *(code, `< 800 L`)*
  - `plugin/core/doctor.py` *(code)*
  - `plugin/scripts/init_env.py` *(code)*
  - `scripts/audit_ecosystem.py` *(code, `< 800 L`)*
  - `tests/test_bundle.py` *(test, non-code)*
  - `tests/test_updater.py` *(test, non-code)*
  - `tests/test_migration_plan.py` *(test, non-code)*
  - `tests/test_init_env.py` *(test, non-code)*
  - `tests/test_audit_ecosystem.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `shared/gravity_shared/*`, `plugin/_shared/*`, `scripts/audit_checks.py`.

## Ancres exactes
- `plugin/core/bundle.py::set_drive_dir (~L80-L85)`, `export_bundle (~L185-L330)`, `import_bundle (~L479-L595)` — inspecter `resolve_gravity_home_raw()` avant `.resolve()`, borner lecture manifeste et total décompressé en streaming contre ZIP-bomb, ajouter `os.fsync`/verrou/rollback restauration.
- `plugin/core/updater.py::_sources_path (~L65-L75)`, `inspect_git_repo (~L284-L340)`, `_verify_shared_sync_for_repo (~L412-L458)`, `run_update (~L512-L605)` — utiliser `resolve_gravity_home_raw()` avant `.resolve()`, remplacer les 7 appels `git` par `git status --porcelain=v2 --branch` + `fetch` parallèle (`ThreadPoolExecutor`), supprimer les doubles lectures `sources.json`/`inst_manifest`, et retirer la contrainte `repo_dir.name == "gravity"`.
- `plugin/core/doctor.py::_ps_quote (~L36)`, `_build_shell_steps (~L115-L135)`, `diagnose_modules (~L280-L410)` — échapper `$` en `` `$ `` pour PowerShell, rendre la commande étape 3 portable (chemin explicite / `python3`), paralléliser les probes SPI-1 `health`, et remonter les erreurs des providers au lieu de masquer par `"OK"`.
- `plugin/scripts/init_env.py::run_environment (~L184-L195)` — contrôler `is_symlink_or_junction` sur chaque `mod["resolved_home"]` / cible `env_override` avant `mkdir`, et supprimer l'alias inutilisé `_enrich_module_homes (~L46)`.
- `scripts/audit_ecosystem.py::DEFAULT_PLUGINS_DIR (~L58)`, `verify_ecosystem_parallel (~L532-L585)`, `audit_ecosystem (~L595-L640)` — utiliser `safe_home_dir()` au lieu de `Path.home()` à l'import, et ne plus court-circuiter `--check-installed` / contrôles statiques quand `--verify-parallel` est actif.
- `tests/test_bundle.py` — tests ZIP-bomb et symlink `$GRAVITY_HOME`.
- `tests/test_updater.py` — tests symlink `sources`, `git status --porcelain=v2 --branch` et fetch parallèle.
- `tests/test_migration_plan.py` — test échappement `$` PowerShell et probes `health`.
- `tests/test_init_env.py` — test rejet symlink module subdir avant `mkdir`.
- `tests/test_audit_ecosystem.py` — test `--verify-parallel --check-installed`.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé, tous fichiers `< 800 L`.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-4` (Core) : gardes symlinks pré-resolve actifs, ZIP-bomb bornée, `git status --porcelain=v2 --branch` + parallélisme `updater`/`doctor`, `$` PowerShell échappé, `--verify-parallel` compatible avec `--check-installed`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 scripts/audit_ecosystem.py --verify-parallel --strict --check-installed
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes des fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
