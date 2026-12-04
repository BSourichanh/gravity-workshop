# Dashboard : Vidage ciblé des données métriques, watermark `cleared_before` & garde-fous Live

- **Spec ID :** `SPEC-UX-08`
- **Date :** 2026-12-02
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`, `AC-7`
- **Projets impactés :** `gravity-metrics` | `gravity`
- **Tasks :** [`2026-12-02-w1-metrics-purge-watermark-engine.md`](../../tasks/archive/2026-12-02-w1-metrics-purge-watermark-engine.md) · [`2026-12-02-w1-gravity-purge-api-live-filter.md`](../../tasks/archive/2026-12-02-w1-gravity-purge-api-live-filter.md) · [`2026-12-02-w2-metrics-purge-spi-and-cli.md`](../../tasks/archive/2026-12-02-w2-metrics-purge-spi-and-cli.md) · [`2026-12-02-w2-gravity-purge-ui-and-phase-guard.md`](../../tasks/archive/2026-12-02-w2-gravity-purge-ui-and-phase-guard.md)

---

## 1. Problème & Critères de succès
Quatre problèmes liés nuisent à l'exploitation quotidienne du Dashboard Gravity :
1. **Absence d'options de vidage des données métriques :** le Dashboard n'expose que la suppression unitaire (`remove`), sans aucune action ciblée ou globale pour vider l'historique, la file « À enregistrer », les ignorées ou réinitialiser le store `$GRAVITY_HOME/metrics/`.
2. **Effet « résurrection » depuis `~/.gemini/antigravity/brain/` :** `brain/` est le stockage natif lecture seule des conversations Antigravity. Vider `history.jsonl` ou supprimer une session via `remove` (qui purge aussi `ignored.json`) retire la session des archives, ce qui la fait immédiatement réapparaître dans **Historique → À enregistrer** (`milestone_analyzer.py::list_pending_sessions`) et dans **Session (Live)** (`live_sessions.py::discover_brain_sessions`), tant que le dossier `brain/<cid>` existe. De plus, `apply_remove` ne nettoie jamais `$GRAVITY_HOME/signals/session-metrics/*.json`, et le cache 5 s de `live_provider.py` ne surveille pas `data/history.jsonl`.
3. **Orphelins et résidus d'état :** des captures orphelines (`active_captures.json` sans dossier `brain/`), d'anciennes entrées `session_meta.json` et des fichiers `signals/session-metrics/tmp*.json` persistent sans mécanisme de purge.
4. **Saut prématuré du stepper Live en phase `Validation` :** dans `gravity/plugin/dashboard/providers/live_progress.py`, `classify_agent_phase` mélange `type_name` et `role` puis teste `_VALIDATION_TOKENS` avant `_CONCEPTION_TOKENS` (un sous-agent `type_name="research"` au rôle contenant `Verifier`/`Audit`/`Check` bascule en `"validation"`), et `build_live_phases` n'impose aucun verrou `Production → Validation` sur `reached[3]`, marquant `Production` à `done` (`0` token, `0` agent) dès la phase `Conception`/`Planification`.

**Critères de succès :**
- **`AC-1` (État `purge_state.json` & watermark `cleared_before`) :** `gravity-metrics/plugin/metrics/lifecycle.py` gère `<store_dir>/purge_state.json` (atomique + verrou `purge_state.lock` via `_shared`, `schema_version: 1`, `cleared_before` ISO-UTC, `cleared_before_epoch` float haute précision, `suppressed_cids: {cid: float_epoch}` plafonné à `500`, `updated_at`) sans jamais modifier `~/.gemini/antigravity/brain/`.
- **`AC-2` (Moteur `apply_purge` 4 portées & anti-résurrection `apply_remove`) :** `gravity-metrics/plugin/metrics/store.py` fournit `apply_purge(scope, *, store_dir=None, brain_dir=None, now_epoch=None)` validant `scope in ("history", "pending", "ignored", "all")` (*fail-closed*) :
  - `history` : enregistre les `conversation_id` existants de `history.jsonl` dans `suppressed_cids` (`now_epoch`), vide `data/history.jsonl`, purge `reports/*.{json,md,html}` (confinement `_path_safety`), régénère `METRICS.md`, et purge `$GRAVITY_HOME/signals/session-metrics/*.json` via `_signal_bus.resolve_signals_dir` + `SLUG_RE` + `_path_safety` + `_file_lock` (zéro modification de `gravity_shared/`).
  - `pending` : supprime de `active_captures.json` les captures orphelines (`brain/<cid>` absent) et les captures inactives (`last_status != "RUNNING"`), puis pose `cleared_before` / `cleared_before_epoch = now_epoch` dans `purge_state.json`.
  - `ignored` : enregistre les `cid` ignorés dans `suppressed_cids` (`now_epoch`) puis vide `ignored.json`.
  - `all` : exécute `history` + vide `active_captures.json`, `ignored.json` et `session_meta.json` + pose `cleared_before` / `cleared_before_epoch = now_epoch` et réinitialise `suppressed_cids = {}`.
  - **Anti-résurrection `apply_remove` :** lorsque `apply_remove` supprime la dernière fenêtre d'un `cid`, il appelle `record_suppressed_cid(cid, now_epoch)` (empêchant sa résurrection dans *À enregistrer* et *Live* même si `brain/<cid>` existe encore) et nettoie/republie le signal projet associé dans `signals/session-metrics/`. Inversement, `apply_record`, `start_capture` et `unignore` lèvent la suppression (`clear_suppressed_cid(cid)`).
- **`AC-3` (Filtrage `list_pending_sessions` & `discover_brain_sessions`) :**
  - `milestone_analyzer.py::list_pending_sessions` masque toute session non active (`cap_entry is None and last_status != "RUNNING"`) dont `activity_epoch <= cleared_before_epoch` ou `(cid in suppressed_cids and activity_epoch <= suppressed_cids[cid])`, tout en affichant toute nouvelle activité strictement postérieure (`activity_epoch > cutoff`) ou capture active.
  - `gravity/plugin/dashboard/providers/live_sessions.py::discover_brain_sessions` et `live_provider.py::get_live_session_state` appliquent le même filtrage sur `recent_roots` (et écartent `archived_roots` supprimés) à partir de `cleared_before_epoch` / `suppressed_cids` reçus via `SPI-1` (`metrics --view live-meta`), en préservant toujours `active_captures` et la session explicitement sélectionnée.
- **`AC-4` (Contrat SPI-1, CLI `purge`, API & invalidation cache Live) :**
  - `gravity-metrics` déclare `"purge"` dans `plugin/config/module.json::dashboard.actions`, expose `purge` dans `scripts/dashboard_provider.py::run_action` (`--scope`, `--confirm` requis, *fail-closed*) et dans `scripts/cli.py` (`purge --scope <scope> --confirm [--json]`), et expose `cleared_before`, `cleared_before_epoch`, `suppressed_cids` dans `get_live_meta_view` (avec `_stat_token(purge_path)` conditionnel pour préserver la signature quand absent) et `purge_state` dans `get_metrics_view` (les deux fichiers `<= 800 L`).
  - `gravity` étend l'outil MCP existant `gravity_metrics_action` (`0` nouvel outil MCP ; `EXPECTED_MCP_TOOLS` inchangé) via `dashboard/api.py`, `mcp/tools_schema.py` et `mcp/server.py` : `"purge"` accepté sans `target`, validation stricte de `scope` et `confirm=True`, invalidation immédiate du cache SPI Live (`invalidate_spi_view_cache("metrics")`) après toute mutation réussie, et surveillance de `data/history.jsonl` dans `live_provider.py`.
- **`AC-5` (UI Dashboard « Vider les données » & budget HTML `<= 135 000 B`) :**
  - L'onglet **Historique** (`metrics_views_js.py`, `app_js.py`) ajoute un bouton/panneau ciblé « Vider les données » offrant les 4 portées (`Historique & rapports`, `File À enregistrer & orphelines`, `Sessions ignorées`, `Tout réinitialiser`) avec confirmation inline `renderInlineConfirm` obligatoire (zéro `window.confirm`/`alert`/`prompt`, zéro `innerHTML`), toast de résultat et invalidation/rafraîchissement de `state.live` (et reset `liveUi.selectedSessionId` sur `purge`/`remove`).
  - Micro-factorisation DOM/DRY sûre dans `widget_html.py` (`_D`, `_O`, `_on`, `_sa`), `metrics_views_js.py` et `app_js.py` maintenant `render_dashboard_html()` strictement **`<= 135 000 B`** (cible `<= 134 500 B`, zéro changement de comportement sur les symboles/sélecteurs testés).
- **`AC-6` (Correctif saut prématuré en `Validation` dans `live_progress.py`) :**
  - `classify_agent_phase` donne priorité à `type_name in ("research", "explorer") → "conception"` avant l'inspection lexicale de `role`.
  - `build_live_phases` bloque `reached[3]` (`Validation`) lorsque `not is_archived and not wf_all_done and not reached[2]` (`Production` jamais atteinte), maintenant `live_progress.py < 800 L`.
- **`AC-7` (Qualité, tests & validations fail-closed) :** 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, tests unitaires complets sur `gravity-metrics` et `gravity`, `CHANGELOG.md` `[Unreleased]` par worktree, et 100 % PASS sur `validate.py --strict`, `agy plugin validate`, `sync_shared.py --check` et `audit_ecosystem.py --verify-parallel --strict`.

## 2. Capacités existantes vérifiées
- `gravity-metrics/plugin/metrics/store.py` possède déjà `apply_remove`, `purge_session_details` (confiné `_path_safety`) et `_resolve_signal_gravity_home`.
- `gravity-metrics/plugin/metrics/lifecycle.py` possède déjà `state_file_lock` et `_atomic_write_json` via `_shared`.
- `gravity/plugin/mcp/ui/charts_js.py` possède déjà `renderInlineConfirm` (pattern `.inline-confirm.danger` + `.btn-danger`) et `app_js.py` possède `renderSlideOver` + `showToast`.
- `gravity/plugin/core/bundle.py::export_bundle` utilise une allowlist explicite : `metrics/purge_state.json` est naturellement exclu des exports ZIP portables sans modification de `bundle.py`.
- `gravity/plugin/dashboard/providers/spi.py` valide déjà dynamiquement `dashboard.actions[]` depuis `module.json`, et `gravity_metrics_action` peut accueillir `purge` sans ajouter de 11e outil MCP.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. `purge_state.json` (`cleared_before` + `suppressed_cids`) + panneau 4 portées + garde-fous Live** | Zéro écriture dans `brain/` (RO strict) ; repart proprement à `0` session affichée ; supprime la résurrection sur `purge` et `remove` ; zéro changement dans `gravity_shared/` | Nécessite micro-factorisation `widget_html.py` pour rester sous `135 000 B` | **Retenue** |
| B. Basculer les sessions `brain/` dans `ignored.json` | Pas de nouveau fichier JSON | Pollue l'onglet « Ignorées » et laisse les sessions visibles 6 h/48 h dans Live | Rejetée |
| C. Nettoyer uniquement `history.jsonl` sans watermark | Minimal | Résurrection immédiate de toutes les sessions `brain/` dans « À enregistrer » et Live | Rejetée |

## 4. Architecture retenue
- **Frontières Hexagonales / SPI-1 (KISS/DRY) :**
  - **Domaine stockage (`gravity-metrics/plugin/metrics/{lifecycle,store,milestone_analyzer}.py`) :** porte seul le schéma `purge_state.json`, les règles de purge par portée, l'anti-résurrection `suppressed_cids` et le filtrage de `list_pending_sessions`.
  - **Adapteurs entrants `gravity-metrics` (`scripts/dashboard_provider.py`, `scripts/cli.py`, `config/module.json`) :** exposent l'action `purge` (exigeant `--confirm` + `--scope` valide) et publient `cleared_before_epoch` / `suppressed_cids` dans la vue RO `live-meta` (`SPI-1`).
  - **Adapteurs `gravity` (`dashboard/api.py`, `mcp/{tools_schema,server}.py`, `dashboard/providers/{live_provider,live_sessions,live_progress}.py`, `mcp/{widget_html,ui/metrics_views_js,ui/app_js}.py`) :** zéro accès direct aux fichiers internes de `gravity-metrics` (consommation 100 % `SPI-1`), invalidation ciblée `_SPI_VIEW_CACHE`, surveillance `data/history.jsonl`, UI pure DOM sous `135 000 B`, et garde-fous de phase `research`/`Production → Validation`.

## 5. Impacts & Invariants vérifiés
- **Contrôle 1 (ROI / existant) :** réutilise `gravity_metrics_action`, `renderInlineConfirm`, `renderSlideOver`, `_shared.{atomic_io,file_lock,path_safety,signal_bus}` sans modifier `gravity_shared/` (évite toute cascade sur `gravity-architect` et `gravity-workflow`).
- **Contrôle 2 (`IMPACT.md`) :** compatible avec le cockpit MCP App (`App v2.36.0`), `open_gravity_dashboard` et `agy plugin validate`.
- **Contrôle 3 (`repo-standard.md` & `tracking/projects/`) :** 100 % stdlib Python 3.10+, `< 800 L` sur les modules modifiés (`milestone_analyzer.py`, `dashboard_provider.py`, `live_progress.py`), bundle HTML `<= 135 000 B`, zéro `innerHTML`/`window.confirm`, UTF-8 sans BOM / LF, `CHANGELOG.md` mis à jour en worktree.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-19` | `1` | `gravity-metrics` | [`2026-12-02-w1-metrics-purge-watermark-engine.md`](../../tasks/archive/2026-12-02-w1-metrics-purge-watermark-engine.md) | `purge_state.json`, `apply_purge` 4 portées, purge signaux, anti-résurrection `remove` & filtrage pending |
| `TASK-UX-20` | `1` | `gravity` | [`2026-12-02-w1-gravity-purge-api-live-filter.md`](../../tasks/archive/2026-12-02-w1-gravity-purge-api-live-filter.md) | API/MCP `purge` sans `target`, invalidation cache SPI Live, watch `history.jsonl` & filtrage Live `cleared_before` |
| `TASK-UX-21` | `2` | `gravity-metrics` | [`2026-12-02-w2-metrics-purge-spi-and-cli.md`](../../tasks/archive/2026-12-02-w2-metrics-purge-spi-and-cli.md) | Action SPI-1 `purge` (`module.json`, `dashboard_provider.py`), `live-meta` watermark & CLI `purge` |
| `TASK-UX-22` | `2` | `gravity` | [`2026-12-02-w2-gravity-purge-ui-and-phase-guard.md`](../../tasks/archive/2026-12-02-w2-gravity-purge-ui-and-phase-guard.md) | UI « Vider les données » 4 portées, micro-factorisation HTML `<= 135 ko` & garde-fous `live_progress.py` |
| `TASK-UX-23` | `3` | `gravity-metrics` | [`2026-12-02-w3-metrics-extract-purge-module.md`](../../tasks/archive/2026-12-02-w3-metrics-extract-purge-module.md) | Extraction `plugin/metrics/purge.py` (SRP, `store.py < 800 L`, zéro rupture d'API) |
