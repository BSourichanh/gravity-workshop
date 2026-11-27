# Task — `gravity-metrics` : Index léger `live-meta`, résolution récent-d'abord & filtres Historique

- **Task ID :** `TASK-UX-07`
- **Spec ID :** `SPEC-UX-02`
- **Spec source :** `specs/2026-11-27-dashboard-session-selection.md`
- **Acceptance Criteria Covered :** `AC-1`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `1`
- **Nom de vague :** `Indexation et résolution SPI-1 Metrics`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Fiabiliser la résolution et le filtrage des sessions côté `gravity-metrics` et enrichir la vue SPI-1 `live-meta` pour supprimer le double appel lourd `view="metrics"` dans `gravity/live_provider.py` tout en résolvant les collisions de slugs/labels et la perte de fenêtre sur `update`.

## Décisions figées
- Isoler la logique pure d'indexation et de résolution récent-d'abord dans `plugin/metrics/history.py` afin de maintenir `plugin/scripts/dashboard_provider.py` strictement sous `800` lignes (actuellement `756 L`).
- Enrichir `get_live_meta_view` (rétrocompatible SPI-1) avec :
  - `recorded_by_cid`: index léger `{cid: {label, project, status, detail_slug, ended_at, archived_at, total_tokens, useful_tokens, agents, primary_model, current_phase}}` conservant le **max timestamp** (`max(ended_at, archived_at)`) en cas de conversation multi-fenêtres ;
  - `recent_archived`: liste bornée (ex. top `30` plus récentes) triée par date décroissante pour alimenter le `<optgroup>` *Archivées récentes* du cockpit Live ;
  - intégration de `_stat_token(history_path)` dans la signature `live-meta`.
- Corriger `resolve_session_index` et `_resolve_target_record` pour parcourir `records` du plus récent au plus ancien sur `detail_slug`/`label`/`cid` (cohérent avec `list(reversed(filtered))`).
- Garantir dans `update_session_metadata` que le résultat retourné inclut le `record` mis à jour avec son nouveau `detail_slug` fiable, et faire respecter `label`/`detail_slug` dans `resolve_sealed_update_target` / `run_action("update")`.
- Appliquer les filtres `project` et `q` également sur `pending_sessions` et `ignored_sessions` dans `get_metrics_view` (avec `_stat_token` sur le transcript actif ou dossier `brain/` pour rafraîchir correctement), et exposer `source` (`"report"` | `"history_fallback"`) + `summary_only: bool` dans `get_session_detail_view`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/history.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/config/module.json` (aucune nouvelle vue SPI-1 requise), `plugin/hooks/*`, `../gravity/*`.

## Ancres exactes
- `plugin/metrics/history.py::resolve_session_index (~L320-L346)` — *résolution récent-d'abord sur `detail_slug`/`label`/`cid` + helpers purs `build_recorded_index` / sélection max timestamp multi-fenêtres*
- `plugin/metrics/store.py::resolve_sealed_update_target (~L223-L253)` — *cibler la fenêtre exacte quand `label` ou `detail_slug` est fourni*
- `plugin/metrics/store.py::update_session_metadata (~L418-L466)` — *garantir la présence du nouveau `detail_slug` et `record` dans le retour*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L327-L377)` — *filtrer `pending_sessions` et `ignored_sessions` par `project` et `q` + signature fraîcheur*
- `plugin/scripts/dashboard_provider.py::_resolve_target_record (~L380-L400)` — *aligner l'ordre de résolution récent-d'abord*
- `plugin/scripts/dashboard_provider.py::get_session_detail_view (~L417-L454)` — *exposer `source` et `summary_only` lors du repli `history_fallback`*
- `plugin/scripts/dashboard_provider.py::run_action (~L499-L561)` — *propager `label`/`target` sur `update` et garder `< 800 L`*
- `plugin/scripts/dashboard_provider.py::get_live_meta_view (~L639-L696)` — *exposer `recorded_by_cid`, `recent_archived` et `_stat_token(history_path)`*
- `tests/test_dashboard_provider.py` — *couvrir `live-meta` multi-fenêtres, résolution récent-d'abord, `update-meta` slug, filtres `pending`/`ignored`, `history_fallback`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- `plugin/scripts/dashboard_provider.py` strictement `< 800` lignes et payload sous `450_000` octets ; posture lecture seule absolue pour les vues `metrics`, `session-detail`, `live-meta`.
- Confinement strict `audits/agents/` inchangé.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_live_meta_view` retourne `recorded_by_cid` (max timestamp en multi-fenêtres) et `recent_archived` avec signature réactive aux modifications de `history.jsonl`.
- [ ] Renommer un label via `update-meta` retourne le nouveau `detail_slug`, et `resolve_session_index` / `_resolve_target_record` ciblent la session la plus récente en cas de collision.
- [ ] `get_metrics_view` applique `project` et `q` sur `pending_sessions` et `ignored_sessions`, et `get_session_detail_view` indique explicitement `source="history_fallback"` + `summary_only=True` quand le rapport JSON manque.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-metrics && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `plugin/scripts/dashboard_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
