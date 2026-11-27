# Task — `gravity-metrics` : `install.py` (~70 L), `validate.py` (< 300 L), `cli.py`, `workspace_resolver.py` & `metrics/__init__.py`

- **Task ID :** `TASK-MET-03a`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `52b3e93`)*
- **Vague :** `9`
- **Nom de vague :** `M5 Metrics — Installer, Validator, CLI & Resolver`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w8-metrics-hooks-spi-and-audits`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Remplacer `gravity-metrics/install.py` (`631` L `[main]` / `767` L `[dev]`) par un lanceur mince (`~70` L) sur `_shared.installer_core` (rétablissant la parité `_is_symlink_or_junction` et `_is_lock_oserror` Windows) ; slimmer `plugin/scripts/validate.py` (`845` L `[main]` / `776` L `[dev]` -> `< 300` L) sur `_shared.validator_core` (en retirant `"mcp"`, `"widget_html"`, `"bridge_links"`, `"hook_runtime"` de `ALLOWED_LOCAL_MODULES`) ; porter `plugin/scripts/cli.py` (`dev` 10 sous-commandes `--json`, sans `--bridge-db` ni `PendingBridgeJobsError`) ; porter `plugin/metrics/workspace_resolver.py` (`479` L `[dev]`, conservant le classement historique `*-studio` documenté) ; et mettre à jour `plugin/metrics/__init__.py` (retrait `bridge_links`/`PendingBridgeJobsError`, ajout `technical_signals` & `workspace_resolver`).

## Décisions figées
- Décision 1 : Conserver les 11 flags CLI (`C11`) dans `install.py` via `_shared.installer_core` et les 10 sous-commandes CLI `--json` dans `cli.py`.
- Décision 2 : Nettoyer `gravity-studio` dans tests/docs (`100 %` EN, `SKILL.md <= 160` car.), tout en conservant le classement historique documenté `*-studio` dans `workspace_resolver.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `install.py` *(code, 1/5)*
  - `plugin/scripts/validate.py` *(code, 2/5)*
  - `plugin/scripts/cli.py` *(code, 3/5)*
  - `plugin/metrics/workspace_resolver.py` *(code, 4/5)*
  - `plugin/metrics/__init__.py` *(code, 5/5)*
  - `plugin/skills/gravity-metrics/SKILL.md`, `README.md`, `plugin/README.md`, `tests/test_install.py`, `tests/test_validate.py`, `tests/test_technical_and_workspace.py`, `tests/test_bridge_v030.py`, `tests/test_workflow_and_pending_v042.py` *(docs & tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** suppression des fichiers legacy `plugin/mcp/*`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py` (`TASK-MET-03b/c`).

## Ancres exactes
- `install.py::main (~L31-L631)` — *déléguer à `_shared.installer_core` (`~70` L) avec parité Windows `_is_symlink_or_junction` / `_is_lock_oserror`*
- `plugin/scripts/validate.py::validate_plugin (~L49-L845)` — *déléguer à `_shared.validator_core` (`< 300` L), retirer `mcp`/`widget_html`/`bridge_links`/`hook_runtime` d'`ALLOWED_LOCAL_MODULES`*
- `plugin/scripts/cli.py::build_parser (~L39-L398)` — *porter `[dev] ~L1-L651` (10 sous-commandes `--json`), sans `--bridge-db` ni `PendingBridgeJobsError`*
- `plugin/metrics/workspace_resolver.py::resolve_agent_workspace (~L1-L479)` — *new file sur `refonte/socle` : portage `[dev] ~L36-L479` (classement historique `*-studio` documenté uniquement)*
- `plugin/metrics/__init__.py::__all__ (~L1-L179)` — *retirer exports `bridge_links` / `PendingBridgeJobsError` ; exporter `technical_signals` & `workspace_resolver`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `install.py ~70` L, `validate.py < 300` L, `SKILL.md <= 160` car., docs EN.

## Critères d'acceptation & Vérifications obligatoires
- [x] `cli.py` 10 sous-commandes `--json` sans `--bridge-db` ; `metrics/__init__.py` sans `bridge_links`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_install.py tests/test_validate.py tests/test_technical_and_workspace.py
  ```

## Retour attendu pour l'atelier
Fournir tailles `install.py`/`validate.py`, résultats tests et confirmation `CHANGELOG.md`.
