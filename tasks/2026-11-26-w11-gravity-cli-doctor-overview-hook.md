# Task — `gravity` : Scission `init_env.py` (`doctor`, `overview`), `registry.py` (`SPI-1/2`) & `pre_invocation_gravity`

- **Task ID :** `TASK-CORE-03a`
- **Spec ID :** `SPEC-CORE-02`
- **Spec source :** `specs/2026-11-26-spec-core-02-cli-decomposition-and-audit.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `11`
- **Nom de vague :** `M4 Gravity — CLI & Registry SPI`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w10-gravity-dashboard-ui-views`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Décomposer `plugin/scripts/init_env.py` (`864` L `[main]` / `1 420` L `[dev]`) en `core/doctor.py` (`< 550` L), `core/overview.py` (`< 400` L) et `scripts/init_env.py` (`< 500` L) ; mettre à jour `core/registry.py` pour propager `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) dans `core/modules.json` avec écritures atomiques `_shared.atomic_io` ; et porter `hooks/pre_invocation_gravity.py` de `dev` branché sur `_shared.hook_runtime`.

## Décisions figées
- Décision 1 : Conserver 100 % des flags et signatures de sortie JSON/humaine (`--status`, `--check`, `--migration-plan`, `--guide`, `--dashboard`, `--json`).
- Décision 2 : `registry.py` propage `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) de façon transparente dans `$GRAVITY_HOME/core/modules.json`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/init_env.py` *(code, 1/5)*
  - `plugin/core/doctor.py` *(code, 2/5)*
  - `plugin/core/overview.py` *(code, 3/5)*
  - `plugin/core/registry.py` *(code, 4/5)*
  - `plugin/hooks/pre_invocation_gravity.py` *(code, 5/5)*
  - `tests/test_init_env.py`, `tests/test_migration_plan.py`, `tests/test_registry.py`, `tests/test_hooks.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `core/bundle.py` et `core/updater.py` (`TASK-CORE-03b`), `hooks.json` (`TASK-CORE-04`).

## Ancres exactes
- `plugin/scripts/init_env.py::run_environment (~L388-L864)` — *déléguer diagnostic à `core.doctor` et guide/overview à `core.overview` ; réduire `< 500` L*
- `plugin/core/doctor.py::build_migration_plan (~L1-L520)` — *new file : extrait de `init_env.py` (`~L110-L496` `[main]` / `~L119-L779` `[dev]`)*
- `plugin/core/overview.py::render_overview_markdown (~L1-L380)` — *new file : guide `--guide` et résumé 0-token (`init_env.py ~L497-L535` `[main]` / `~L895-L1045` `[dev]`)*
- `plugin/core/registry.py::validate_module_contract (~L64-L303)` — *propager `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) dans `modules.json` via `_shared.atomic_io`*
- `plugin/hooks/pre_invocation_gravity.py::main (~L1-L110)` — *new file sur `refonte/socle` : portage `[dev] ~L24-L132` appuyé sur `_shared.hook_runtime`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 550` L par fichier, 0 écriture sur `--status`/`--check`/`--guide`/`--migration-plan`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `init_env.py < 500` L, `doctor.py < 550` L, `overview.py < 400` L, `pre_invocation_gravity.py < 120` L.
- [ ] `modules.json` contient `dashboard` et `capture_policy` si déclarés par les compagnons.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_init_env.py tests/test_migration_plan.py tests/test_registry.py tests/test_hooks.py
  ```

## Retour attendu pour l'atelier
Fournir tailles des modules scindés, résultats tests et confirmation `CHANGELOG.md`.
