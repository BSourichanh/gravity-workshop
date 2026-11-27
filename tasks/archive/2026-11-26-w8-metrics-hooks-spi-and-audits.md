# Task — `gravity-metrics` : Hooks `SPI-2` (`pre_invocation_metrics`), `dashboard_provider` (`SPI-1`), `audits_reader` & `module.json`

- **Task ID :** `TASK-MET-02`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `ee0e48b`)*
- **Vague :** `8`
- **Nom de vague :** `M5 Metrics — Hooks SPI-2 & Provider SPI-1`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w7-metrics-locks-atomic-and-signals`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Découpler `hooks/pre_invocation_metrics.py` via `SPI-2` (lecture dynamique de `capture_policy` dans `$GRAVITY_HOME/core/modules.json`, suppression totale des regexes codées en dur `_ARCHITECT_*_RE` et de l'import privé `collector._extract_label_keywords`, et retrait `PendingBridgeJobsError`) ; migrer `pre_invocation_metrics.py` et `session_start_metrics.py` sur `_shared.hook_runtime` ; créer `scripts/dashboard_provider.py` (`SPI-1`, `< 550` L) ; retirer l'import `.bridge_links` de `audits_reader.py` (`~L12`) en maintenant l'isolation stricte `audits/agents/` ; et déclarer `SPI-1` + `SPI-3` (`ui.mode: "none"`) dans `config/module.json`.

## Décisions figées
- Décision 1 : `pre_invocation_metrics.py` ne doit contenir aucune mention ni regex codée en dur `/gravity-architect` (`SPI-2` dynamique avec repli vide propre).
- Décision 2 : `audits_reader.py` reste strictement RO sur `audits/agents/` et rejette `audits/code/`, symlinks et jonctions (`_shared.path_safety`).
- Décision 3 : `hooks/hook_runtime.py` n'est plus importé par aucun hook (`TASK-MET-03a` retire son entrée de `validate.py`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/pre_invocation_metrics.py` *(code, 1/5)*
  - `plugin/hooks/session_start_metrics.py` *(code, 2/5)*
  - `plugin/scripts/dashboard_provider.py` *(code, 3/5)*
  - `plugin/metrics/audits_reader.py` *(code, 4/5)*
  - `plugin/config/module.json` *(code/config JSON, 5/5)*
  - `tests/test_hook.py`, `tests/test_audits_reader.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `install.py`, `validate.py`, `cli.py`, `workspace_resolver.py`, `metrics/__init__.py` (`TASK-MET-03a`).

## Ancres exactes
- `plugin/hooks/pre_invocation_metrics.py::main (~L15-L598)` — *migrer sur `_shared.hook_runtime`, lire `capture_policy` (`SPI-2`) dans `modules.json`, retirer `_ARCHITECT_*_RE` & `PendingBridgeJobsError`*
- `plugin/hooks/session_start_metrics.py::main (~L15-L72)` — *migrer sur `_shared.hook_runtime` + `_shared.{atomic_io,file_lock}`*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L1-L520)` — *new file : fournisseur `SPI-1` CLI (`--view metrics|session-detail --action ... --since-signature --json`, `< 550` L)*
- `plugin/metrics/audits_reader.py::discover_audit_roots (~L1-L608)` — *supprimer import `.bridge_links` (`~L12`) et `_load_bridge_workspace_dirs` (`~L48`) depuis `[dev]` ; garder isolation `audits/agents/`*
- `plugin/config/module.json::schema_version (~L1-L40)` — *déclarer `ui.mode: "none"`, `dashboard` (`SPI-1`) et `signals.produces` (`["session-metrics"]` `SPI-3`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 550` L par fichier créé/modifié, isolation `audits/agents/` RO.

## Critères d'acceptation & Vérifications obligatoires
- [x] `0` regex `/gravity-architect` codée en dur dans `pre_invocation_metrics.py` ; `dashboard_provider.py` conforme `SPI-1`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_hook.py tests/test_audits_reader.py
  ```

## Retour attendu pour l'atelier
Fournir preuve absence couplage `/gravity-architect`, tests `SPI-1`/`SPI-2` et confirmation `CHANGELOG.md`.
