# Task — `gravity-metrics` : Perf `include_pending`, `diaulos` & confinement `store.py`

- **Task ID :** `TASK-AUD-08`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Sécurité P0, Metrics & Socle Partagé`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Résorber la régression ×5,1 de `get_metrics_state` (`CODE-04-3`), corriger le champ `cache_hit_rate_pct` de `by_project` (`CODE-04-4`), câbler `purge --workspace` dans la CLI (`CODE-04-5`), confiner `reports/{slug}` dans `store.py` (`CODE-04-6`), et propager `session_mode` + `keep_active=True` atomique pour `stop_auto_record.py` (`CODE-04-7`).

## Décisions figées
- Décision 1 : Dans `history.py::to_session_record`, persister un résumé compact body-free `diaulos` (`normalize_diaulos_block`) pour éviter de relire les `reports/*.json` à l'ouverture.
- Décision 2 : Dans `dashboard_provider.py::get_metrics_view`, conserver `include_pending: bool = True` en valeur par défaut Python (rétrocompatible avec tous les tests Python existants), lire `bool(params.get("include_pending", True))` dans `main()`, inclure `include_pending` dans `sig`, et lorsque `include_pending=False` : limiter `_brain_stat_tokens` aux seuls `active_captures` et retourner `pending_raw, ignored_raw = [], []` sans appeler `_derive_pending_states_ro` / `list_pending_sessions`. Émettre également `cache_hit_rate_pct` aux côtés de `avg_cache_hit_rate_pct` dans `_aggregate_by_project`.
- Décision 3 : Dans `store.py`, introduire un helper confiné pour `reports/{slug}.{json,md}` (`_SAFE_SLUG_RE` + `is_symlink_or_junction` + `is_within_root`) utilisé par `load_session_for_inspect` et `update_session_metadata`, propager `session_mode=eff_mode` à `collect_run_metrics` dans `archive_conversation`, et ajouter `keep_active: bool = False` (sur `archive_conversation` / `record_session_metrics`) pour conserver `cid` dans `active_captures.json` sans sceller les jalons ni manipuler le fichier hors verrou.
- Décision 4 : Dans `stop_auto_record.py::_maybe_auto_record`, vérifier `is_symlink_or_junction(tpath)` et appeler `archive_conversation(..., keep_active=True)` au lieu du `_preserve_active_capture` hors verrou.
- Décision 5 : Dans `cli.py`, propager `session_mode` dans `_cmd_add`, utiliser `choices=PURGE_SCOPES` + `--workspace` dans `build_parser` et transmettre `workspace` dans `_cmd_purge`. Mettre à jour `plugin/skills/gravity-metrics/SKILL.md` (`reopen`, `purge --workspace`, `--continuous`, `Stop`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/history.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `plugin/hooks/stop_auto_record.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/scripts/cli.py` *(code)*
  - `plugin/skills/gravity-metrics/SKILL.md` *(doc skill, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `tests/test_purge_and_watermark.py` *(test, non-code)*
  - `tests/test_stop_auto_record_and_analytics.py` *(test, non-code)*
  - `tests/test_store.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/_shared/*` *(traité via `sync_shared.py` après `TASK-AUD-09`)*.

## Ancres exactes
- `plugin/metrics/history.py::to_session_record (~L35-L254)` — *persister résumé compact `diaulos` sans corps*
- `plugin/metrics/store.py::record_session_metrics (~L199-L300)` — *supporter `keep_active: bool = False` atomique sans sceller les jalons ni retirer `cid`*
- `plugin/metrics/store.py::archive_conversation (~L303-L419)` — *propager `session_mode` à `collect_run_metrics` et `keep_active`*
- `plugin/metrics/store.py::load_session_for_inspect (~L422-L451)` — *confiner lecture `reports/{slug}.{json,md}`*
- `plugin/metrics/store.py::update_session_metadata (~L454-L517)` — *confiner lecture/suppression `reports/{slug}.{json,md}`*
- `plugin/hooks/stop_auto_record.py::_maybe_auto_record (~L161-L232)` — *check symlink `tpath` + `keep_active=True`*
- `plugin/scripts/dashboard_provider.py::_aggregate_by_project (~L138-L157)` — *émettre `cache_hit_rate_pct` et `avg_cache_hit_rate_pct`*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L444-L520)` — *`include_pending: bool = True`, fast-path `include_pending=False`, `< 800 L`*
- `plugin/scripts/dashboard_provider.py::main (~L717-L756)` — *lire `params.get("include_pending", True)`*
- `plugin/scripts/cli.py::_cmd_add (~L231-L322)` — *propager `session_mode` à `collect_run_metrics`*
- `plugin/scripts/cli.py::_cmd_purge (~L579-L605)` — *transmettre `workspace` à `apply_purge`*
- `plugin/scripts/cli.py::build_parser (~L623-L756)` — *`choices=PURGE_SCOPES` + `--workspace`, `< 800 L`*
- `tests/test_dashboard_provider.py` — *tester `include_pending=False` et `cache_hit_rate_pct`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-metrics`), 100 % stdlib Python 3.10+, zéro `shell=True`, tous les `.py < 800 L`, zéro fuite `audits/code/`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_metrics_view(..., include_pending=False)` ne déclenche pas `list_pending_sessions` et renvoie `cache_hit_rate_pct` dans `by_project`.
- [ ] `cli.py purge --scope workspace --workspace <ws>` fonctionne et `store.py` rejette slug invalide / symlink.
- [ ] `stop_auto_record.py` préserve `cid` atomiquement via `keep_active=True` sans sceller les jalons.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-metrics && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, longueurs de `dashboard_provider.py` / `cli.py` / `store.py` et confirmation de l'entrée `CHANGELOG.md`.
