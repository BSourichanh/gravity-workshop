# Task — `gravity` : Portage `core/bundle.py` (`EC-4`) & `core/updater.py` sur `_shared`

- **Task ID :** `TASK-CORE-03b`
- **Spec ID :** `SPEC-CORE-02`
- **Spec source :** `specs/2026-11-26-spec-core-02-cli-decomposition-and-audit.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `12`
- **Nom de vague :** `M4 Gravity — Bundle & Updater`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w11-gravity-cli-doctor-overview-hook`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Porter `plugin/core/bundle.py` (`--export` / `--import`, `EC-4`) et `plugin/core/updater.py` (`--check-updates` / `--update`) depuis `archive/pre-refonte-dev` (`854114e`) sur `gravity/refonte/socle`, en les adossant à `_shared.atomic_io`, `_shared.file_lock`, `_shared.path_safety`, en ajoutant la vérification de cohérence `_shared` dans `updater.py`, et en maintenant chaque module `< 750` L.

## Décisions figées
- Décision 1 : Validation 100 % en mémoire avant toute écriture disque dans `bundle.import_bundle` (`EC-4` : rejet symlinks/jonctions, `..`, lettre de lecteur Windows, `NUL`, écart SHA-256).
- Décision 2 : `updater.py` isole les échecs par dépôt et vérifie l'intégrité `_shared` après réinstallation.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/bundle.py` *(code, 1/5)*
  - `plugin/core/updater.py` *(code, 2/5)*
  - `tests/test_bundle.py`, `tests/test_updater.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `init_env.py` (`TASK-CORE-03a`), `install.py` / `validate.py` (`TASK-CORE-04`).

## Ancres exactes
- `plugin/core/bundle.py::import_bundle (~L1-L680)` — *new file sur `refonte/socle` : portage `[dev] ~L33-L680` avec `_shared.atomic_io` et `_shared.path_safety` (`EC-4`)*
- `plugin/core/updater.py::run_update (~L1-L720)` — *new file sur `refonte/socle` : portage `[dev] ~L28-L740` avec `_shared.atomic_io`/`file_lock` + vérification `_shared` inter-dépôts*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 750` L par module, `export_bundle` exclut `modules.json`, `sources.json`, `live_workspaces.json`, `session_meta.json`, `*.lock`, `*.db-wal`, `*.db-shm`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `bundle.py` et `updater.py` chacun `< 750` L ; validation ZIP 100 % en mémoire passante.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_bundle.py tests/test_updater.py
  ```

## Retour attendu pour l'atelier
Fournir tailles finales, résultats `test_bundle.py` & `test_updater.py` et confirmation `CHANGELOG.md`.
