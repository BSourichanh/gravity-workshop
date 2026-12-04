# Task — `gravity` : API MCP `purge`, invalidation cache Live & filtrage watermark

- **Task ID :** `TASK-UX-20`
- **Spec ID :** `SPEC-UX-08`
- **Spec source :** `specs/2026-12-02-dashboard-metrics-purge.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Purge Engine & Live Watermark Filter`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Étendre la couche backend/MCP et Live de `gravity` pour :
1. Exposer l'action `purge` dans l'outil MCP existant `gravity_metrics_action` (0 nouvel outil MCP) avec validation stricte `scope in ("all", "history", "pending", "ignored")` et `confirm=True` (sans exiger `target`), puis invalider immédiatement le cache SPI Live sur toute mutation réussie.
2. Surveiller `data/history.jsonl` dans `live_provider.py` et filtrer les sessions `brain/` récentes (et archives supprimées) dans `live_sessions.py` à partir de `cleared_before_epoch` et `suppressed_cids` reçus via `SPI-1` (`metrics --view live-meta`), sans jamais lire les fichiers internes de `gravity-metrics` directement.

## Décisions figées
- Zéro nouvel outil MCP : réutiliser `gravity_metrics_action` (`EXPECTED_MCP_TOOLS` inchangé dans `validate.py`).
- Dans `api.py::run_metrics_cli_action`, pour `clean_action == "purge"` : ne pas exiger `target`/`conversation_id`/`slug` ; exiger `scope` dans `("all", "history", "pending", "ignored")` et `confirm is True` (*fail-closed*), transmettre `--scope <scope> --confirm` via `SPI-1` à `dashboard_provider.py`.
- Après tout `invoke_dashboard_provider` réussi (`res.get("ok") is True`) dans `run_metrics_cli_action`, appeler `invalidate_spi_view_cache("metrics")` dans `live_provider.py` (invalidation ciblée sans jeter le cache incrémental des transcripts).
- Dans `live_provider.py`, surveiller aussi `m_watch / "data" / "history.jsonl"` dans le token `metrics` (en plus des `*.json` racine).
- Dans `live_sessions.py::discover_brain_sessions`, filtrer `recent_roots` si `cleared_before_epoch is not None and (r["mtime_ns"] / 1e9) <= cleared_before_epoch` ou `(r["cid"] in suppressed_cids and (r["mtime_ns"] / 1e9) <= suppressed_cids[r["cid"]])` (sauf si `r["cid"] == explicit_cid` ou `r["cid"] in active_captures`), et écarter `archived_roots` dont le `cid` est supprimé (sauf `explicit_cid`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/tools_schema.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/live_sessions.py` *(code)*
  - `tests/test_metrics_purge_api.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/mcp/widget_html.py`, `plugin/mcp/ui/*`, `plugin/dashboard/providers/live_progress.py` *(couverts par `TASK-UX-22` en Vague 2)*, `shared/gravity_shared/`.

## Ancres exactes
- `plugin/dashboard/api.py::ALLOWED_METRICS_ACTIONS (~L15-L22)` & `run_metrics_cli_action (~L135-L197)` — *ajouter `"purge"`, `ALLOWED_PURGE_SCOPES = ("all", "history", "pending", "ignored")`, validation `scope`/`confirm` sans `target` pour `purge`, et invalidation `invalidate_spi_view_cache("metrics")` après succès.*
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L178-L233)` — *ajouter `"purge"` à `gravity_metrics_action` `action.enum` + propriétés `scope` (`enum: ["all", "history", "pending", "ignored"]`) et `confirm` (`boolean`).*
- `plugin/mcp/server.py::_handle_metrics_action (~L422-L445)` — *transmettre `scope` et `confirm` vers `api.run_metrics_cli_action`.*
- `plugin/dashboard/providers/live_provider.py::reset_live_cache (~L58-L64)`, `_dir_json_token (~L412-L423)` & `get_live_session_state (~L524-L615)` — *ajouter `invalidate_spi_view_cache`, inclure `data/history.jsonl` dans le watch token `metrics`, extraire `cleared_before_epoch` et `suppressed_cids` de `live-meta` et les relayer à `_discover_brain_sessions`.*
- `plugin/dashboard/providers/live_sessions.py::discover_brain_sessions (~L253-L397)` — *accepter `cleared_before_epoch` et `suppressed_cids` optionnels pour filtrer `recent_roots` (et `archived_roots` supprimés) en préservant `active_captures` et `explicit_cid`.*
- `tests/test_metrics_purge_api.py` — *couvrir `api.run_metrics_cli_action("purge", ...)` (validation `scope`/`confirm`, refus fail-closed, invalidation cache SPI), `tools_schema` + `server._handle_metrics_action`, filtrage `discover_brain_sessions` par `cleared_before_epoch`/`suppressed_cids`, et invalidation token `data/history.jsonl`.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, découplage `SPI-1` strict (zéro lecture directe des fichiers internes `gravity-metrics`), `10` outils MCP inchangés (`validate.py::EXPECTED_MCP_TOOLS`), UTF-8 sans BOM / LF, `shared/gravity_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `gravity_metrics_action` accepte `action="purge"` avec `scope` et `confirm=True` (rejet fail-closed si `confirm` absent ou `scope` invalide) sans exiger `target`.
- [ ] `invalidate_spi_view_cache("metrics")` exécuté après succès de `run_metrics_cli_action` et `data/history.jsonl` surveillé dans le watch token Live.
- [ ] `discover_brain_sessions` masque les sessions récentes `<= cleared_before_epoch` ou supprimées tout en gardant `active_captures` et les sessions post-purge.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
