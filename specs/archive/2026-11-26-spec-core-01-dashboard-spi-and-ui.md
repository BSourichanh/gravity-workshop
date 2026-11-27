# `gravity_dashboard` — Découplage `SPI-1` & UI pure-DOM modulaire

- **Spec ID :** `SPEC-CORE-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity`
- **Tasks :** [`2026-11-26-w6-gravity-dashboard-spi-core.md`](../tasks/archive/2026-11-26-w6-gravity-dashboard-spi-core.md), [`2026-11-26-w7-gravity-dashboard-live-and-mcp.md`](../tasks/archive/2026-11-26-w7-gravity-dashboard-live-and-mcp.md), [`2026-11-26-w8-gravity-retire-bridge-provider.md`](../tasks/archive/2026-11-26-w8-gravity-retire-bridge-provider.md), [`2026-11-26-w9-gravity-dashboard-ui-base.md`](../tasks/archive/2026-11-26-w9-gravity-dashboard-ui-base.md), [`2026-11-26-w10-gravity-dashboard-ui-views.md`](../tasks/archive/2026-11-26-w10-gravity-dashboard-ui-views.md)

---

## 1. Problème & Critères de succès
- **Problème (`#5`, `SPI-1`, § 5.2):** Sur `main` et `archive/pre-refonte-dev`, `gravity/plugin/dashboard/providers/` contient `~3 900` LOC de couplage inversé inspectant directement les fichiers internes des compagnons (`architect_provider.py`, `metrics_provider.py`, `workflow_provider.py`, `bridge_provider.py`, plus `metrics_actions`, `metrics_audits`, `live_tree` en `dev`). De plus, `api.py:79`, `server.py:452` et `views_js.py:232` affichent le faux repli `"0/8"`, et des références actives `gravity-studio` / `gravity-bridge` persistent.
- **Exigences & contrats couverts :** `R4`, `AC-4`, `AC-5`, `#5`, `EC-1`, `C4`, `C8`, `SPI-1`.
- **Résultat mesurable :**
  1. `dashboard/providers/spi.py` implémente le contrat `SPI-1` (sous-processus `shell=False`, timeout `15s`, `--view <id> --since-signature <sig> --json` / `--action <id>`) via `plugin_dir` dans `core/modules.json`.
  2. Suppression intégrale des fournisseurs compagnons internes (`architect_provider.py`, `metrics_provider.py`, `workflow_provider.py`, `bridge_provider.py`) ; `gravity` ne conserve que `spi.py`, `__init__.py`, `core_provider.py`, `generic_provider.py`, `live_provider.py` (appuyé sur `_shared.transcript_reader`) et `live_progress.py`.
  3. Remplacement de `"0/8"` par `"0/0"` dans `dashboard/api.py`, `mcp/server.py` et l'UI modulaire (`mcp/ui/*`).
  4. UI HTML5 pure-DOM (`< 150` KiB, `0` `innerHTML`, `0` URL HTTP externe), `tools_schema.py` séparé de `mcp/server.py` (`< 600` L), vues JS modulaires (`charts_js.py`, `live_views_js.py`, `metrics_views_js.py`), zéro référence active `gravity-studio`/`gravity-bridge`, tests `test_dashboard_spi.py`, `test_mcp_server.py`, `test_ui_live_and_charts.py` à 100 %.

## 2. Capacités existantes vérifiées
- `gravity/plugin/dashboard/api.py` (`build_initial_summary ~L16-L132`, `"0/8"` at `~L79`), `providers/__init__.py` (`unchanged_response ~L56`, `enforce_payload_budget ~L300`), `core_provider.py` (`~L60-L148`), `generic_provider.py` (`~L45-L121`).
- `gravity/plugin/mcp/server.py` (`734` L `[main]`, `"0/8"` at `~L452`) + `dev` (`tools_schema.py`, `live_provider.py`, `charts_js.py`, `live_views_js.py`, `metrics_views_js.py`).
- Conception M1 : [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#5`, `SPI-1`, § 5.1–5.2), [`02-userflows.md`](../docs/conception/02-userflows.md) (`F2`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Dispatcher `SPI-1` générique + UI modulaire en 5 lots `<= 5` fichiers (`W6..W10`)** | Découple totalement `gravity` des compagnons, reste `< 600` L/module (hors exemption `mcp/ui/*.py`) | Exige que chaque compagnon implémente `scripts/dashboard_provider.py` en M4/M5 | **Retenue** |
| B — Conserver les providers compagnons dans `gravity` | Évite les sous-processus | Maintient le couplage inversé et les monolithes `> 800` L | Rejetée |

## 4. Architecture retenue
- **`TASK-CORE-01a` (`W6`) :** créer `dashboard/providers/spi.py`, nettoyer `providers/__init__.py` (retirer `open_sqlite_ro`), adapter `core_provider.py`, mettre à jour atomiquement `dashboard/__init__.py` et `dashboard/api.py` (retrait `get_bridge_state` + `"0/8" -> "0/0"`).
- **`TASK-CORE-01b` (`W7`) :** adapter `generic_provider.py`, créer `live_progress.py`, porter `live_provider.py` sur `_shared.transcript_reader` (retirer `_BRIDGE_SNIFF_CACHE`), extraire `mcp/tools_schema.py`, mettre à jour `mcp/server.py` (routage `SPI-1` + `"0/0"`).
- **`TASK-CORE-01c` (`W8`) :** supprimer définitivement `dashboard/providers/bridge_provider.py` (`450` L) et nettoyer les assertions `get_bridge_state` associées.
- **`TASK-CORE-02a` (`W9`) :** mettre à jour `mcp/widget_html.py`, `mcp/ui/styles.py` (`WIDGET_CSS`), `mcp/ui/views_js.py` (`"0/0"` + nettoyage `gravity-studio`), `mcp/ui/app_js.py`, supprimer `architect_provider.py`.
- **`TASK-CORE-02b` (`W10`) :** mettre à jour `mcp/ui/__init__.py` (`__all__` avec `WIDGET_CSS`), porter/moduler `charts_js.py`, `live_views_js.py`, `metrics_views_js.py` (`< 800` L cible), supprimer `metrics_provider.py`. *(Suppression finale de `workflow_provider.py` dans `TASK-CORE-04`.)*

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Fast-path `since_signature` (`unchanged_response`), plafond réponse `450 000` B (`enforce_payload_budget`) et confinement `audits/agents/` préservés.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-CORE-01a` | `6` *(done)* | `gravity` | [`2026-11-26-w6-gravity-dashboard-spi-core.md`](../tasks/archive/2026-11-26-w6-gravity-dashboard-spi-core.md) | Créer `providers/spi.py`, adapter `providers/__init__.py`, `core_provider.py`, `dashboard/__init__.py`, `api.py` (`"0/0"`) |
| `TASK-CORE-01b` | `7` *(done)* | `gravity` | [`2026-11-26-w7-gravity-dashboard-live-and-mcp.md`](../tasks/archive/2026-11-26-w7-gravity-dashboard-live-and-mcp.md) | `generic_provider.py`, `live_provider.py` (`_shared.transcript_reader`), `live_progress.py`, `tools_schema.py`, `mcp/server.py` |
| `TASK-CORE-01c` | `8` *(done)* | `gravity` | [`2026-11-26-w8-gravity-retire-bridge-provider.md`](../tasks/archive/2026-11-26-w8-gravity-retire-bridge-provider.md) | Retirer définitivement `dashboard/providers/bridge_provider.py` |
| `TASK-CORE-02a` | `9` *(done)* | `gravity` | [`2026-11-26-w9-gravity-dashboard-ui-base.md`](../tasks/archive/2026-11-26-w9-gravity-dashboard-ui-base.md) | Mettre à jour `widget_html.py`, `ui/styles.py` (`WIDGET_CSS`), `ui/views_js.py`, `ui/app_js.py`, retirer `architect_provider.py` |
| `TASK-CORE-02b` | `10` *(done)* | `gravity` | [`2026-11-26-w10-gravity-dashboard-ui-views.md`](../tasks/archive/2026-11-26-w10-gravity-dashboard-ui-views.md) | Porter `ui/__init__.py`, `charts_js.py`, `live_views_js.py`, `metrics_views_js.py`, retirer `metrics_provider.py` |
