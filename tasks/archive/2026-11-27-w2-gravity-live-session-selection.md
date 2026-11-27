# Task — `gravity` : Sélection Live multi-catégories, isolement `wf_state` & fallback SPI-1

- **Task ID :** `TASK-UX-08`
- **Spec ID :** `SPEC-UX-02`
- **Spec source :** `specs/2026-11-27-dashboard-session-selection.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `2`
- **Nom de vague :** `Backend Live & Fallback SPI-1`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-metrics-session-index-and-resolution`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger le backend Live (`live_provider.py`, `live_progress.py`, `api.py`) afin qu'une sélection d'ancienne session ne détruise plus la liste des autres sessions, supprime le sous-processus redondant `view="metrics"` au polling 2 s au profit de `live-meta`, affiche les métadonnées exactes (`archived`, `recorded`, `detail_slug`, `is_live`, `archive_only`, `category`) sans contaminer la vue par le `wf_state` courant ni écraser la phase des agents, et bascule en repli lecture seule via SPI-1 `session-detail` lorsque `brain/<cid>` a été purgé.

## Décisions figées
- Garder `live_provider.py` compact (`<= 800` lignes) en plaçant la projection pure d'un rapport `session-detail` (`archive_only=True`) et le correctif de phase archivée dans `plugin/dashboard/providers/live_progress.py`.
- Dans `_discover_brain_sessions` / `get_live_session_state` :
  - Toujours calculer l'ensemble complet des sessions sélectionnables (`active` suivies, `recent` non archivées jusqu'à 24 h / fenêtre configurée, et `archived` récentes issues de `live-meta.recent_archived` + `brain/`), **même lorsque `explicit_cid` est fourni**.
  - Si `explicit_cid` correspond à une session hors top N ou absente de la liste filtrée mais présente sur disque, l'inclure sans supprimer les autres sessions.
  - Si `brain/<cid>` est absent mais que `cid` est présent dans `live-meta` (ou résoluble via `invoke_dashboard_provider("metrics", view="session-detail", ...)`), construire une vue Live `archive_only=True` via `live_progress.py` en conservant la liste complète `sessions` et un avertissement non bloquant si introuvable partout.
- Supprimer `_load_archived_status_ro`'s appel `invoke_dashboard_provider("metrics", view="metrics", ...)` : consommer `recorded_by_cid` et `recent_archived` directement depuis le seul appel `live-meta` (en comparant `mtime_ns / 1e9 <= max(ended_at, archived_at) + 60`).
- Remplacer l'éviction FIFO de `_WF_CHILD_CACHE` (`_cache_put`) par une politique LRU simple (`dict.pop` + réinsertion) pour éviter le thrashing au-delà de `256` fichiers.
- Isoler `wf_state` : ne pas charger/attacher le `wf_state` du workspace courant lorsque la session sélectionnée est `archived`, `archive_only`, ou une ancienne session explicite distincte de la session courante.
- Dans `live_progress.py::build_live_phases`, ne plus écraser `agents[0]["phase"] = "validation"` sur une session archivée.
- Exposer sur `selected_session` : `archived`, `recorded`, `detail_slug`, `is_live`, `archive_only`, `category`, `label`, `updated_at`, `project`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/live_progress.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*` (traité en Vague 3), `plugin/mcp/server.py`, `../gravity-metrics/*`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::_cache_put (~L74-L77)` — *éviction LRU au lieu de FIFO*
- `plugin/dashboard/providers/live_provider.py::_load_archived_status_ro (~L435-L469)` — *supprimer l'appel SPI-1 `view="metrics"` et exploiter `live-meta.recorded_by_cid`*
- `plugin/dashboard/providers/live_provider.py::_is_candidate_archived (~L472-L478)` — *comparer contre `max(ended_at, archived_at)`*
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L497-L577)` — *conserver toutes les sessions même avec `explicit_cid` et inclure les catégories `active`/`recent`/`archived`*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L580-L718)` — *isolement `wf_state`, fallback SPI-1 `session-detail` si `brain/<cid>` absent, métadonnées complètes `selected_session`*
- `plugin/dashboard/providers/live_progress.py::build_live_phases (~L654-L759)` — *ne pas écraser la phase de l'agent racine en validation sur archivée + helper projection `session-detail` -> Live (`archive_only`)*
- `plugin/dashboard/api.py::get_live_session_state (~L277-L320)` — *propagation propre et validation des paramètres Live*
- `tests/test_live_and_metrics_actions.py` — *adapter `test_freshness_filtering_archived_via_signal_bus_and_fallback` (liste complète conservée) + tester fallback `archive_only`, isolement `wf_state`, 0 appel `view="metrics"` et phases archivées*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- Plafond payload `450_000` octets respecté (`enforce_payload_budget`) et appel SPI-1 borné (`shell=False`, timeout `15s`).
- `live_provider.py` et `live_progress.py` maintenus propres et testables isolément (KISS/SOLID).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Passer un `session_id` explicite conserve les autres sessions disponibles dans `sessions[]`, classées par catégorie (`active`, `recent`, `archived`).
- [ ] Aucun appel `invoke_dashboard_provider("metrics", view="metrics", ...)` n'est émis lors de `get_live_session_state`.
- [ ] Une session archivée expose `archived=True`, `recorded=True`, `detail_slug`, conserve la phase réelle de l'agent racine et n'est pas contaminée par le `wf_state` d'une session active concurrente.
- [ ] Une session dont `brain/<cid>` est absent mais présente dans `session-detail` s'ouvre avec `archive_only=True` sans masquer les sessions actives.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests adaptés/ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
