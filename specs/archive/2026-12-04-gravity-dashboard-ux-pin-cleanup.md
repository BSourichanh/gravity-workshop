# Nettoyage UX Gravity Dashboard suite aux 7 retours `[UX-PIN]`

- **Spec ID :** `SPEC-CORE-03`
- **Date :** 2026-12-04
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`, `AC-7`
- **Projets impactés :** `gravity`
- **Tasks :**
  - [`2026-12-04-w1-gravity-dashboard-tabs-and-full-live.md`](../../tasks/archive/2026-12-04-w1-gravity-dashboard-tabs-and-full-live.md)
  - [`2026-12-04-w2-gravity-dashboard-ui-ux-pins.md`](../../tasks/archive/2026-12-04-w2-gravity-dashboard-ui-ux-pins.md)

---

## 1. Problème & Critères de succès
L'audit visuel du Gravity Dashboard dans Gravity UI Studio (`7` retours `[UX-PIN]`) a identifié plusieurs éléments redondants ou trompeurs dans la navigation, la vue **Session** et la vue **Projets**.

Critères d'acceptation validés par l'utilisateur :
- **AC-1 (`[UX-PIN #1]`) :** Retirer le bouton d'onglet générique **`Gravity UI`** de la barre principale (`g-nav-main`) pour les modules non dédiés en `ui.mode == "mcp-app"` (tout en conservant leur fiche dans l'onglet **Système**).
- **AC-2 (`[UX-PIN #2]`) :** Sur le badge de fraîcheur `#g-live-fresh`, retirer le préfixe `"Fraîcheur : "` afin d'afficher directement la durée relative (ex. `il y a 13 min`).
- **AC-3 (`[UX-PIN #3]`) :** Retirer complètement le bouton `#g-live-action` (`Enregistrer` / `Mettre à jour`) de la vue **Session** (`g-live-toolbar`) ; l'enregistrement manuel reste géré depuis l'onglet **Historique**.
- **AC-4 (`[UX-PIN #4]`) :** Afficher par défaut tous les sous-agents de la conversation (`full_conversation=True`) côté serveur MCP et UI, et retirer le bandeau `"+N sous-agents hors fenêtre"` / `"Vue complète"` (`toggle-live-full`).
- **AC-5 (`[UX-PIN #5]`) :** Retirer le bandeau d'avertissement `"Compaction recommandée (> 250k)..."` (`.compact-tip`) de la vue **Session**.
- **AC-6 (`[UX-PIN #6]`) :** Retirer les bandeaux empilés d'alertes `eco.alerts` + `delta.hygiene_alerts` (`dev a N commit(s) d'avance...`) dans la vue **Projets** (`renderArchitectView`).
- **AC-7 (`[UX-PIN #7]`) :** Transformer `#g-refresh-btn` en icône discrète **`↻`** (`title` et `aria-label` explicites) et le masquer sur l'onglet **Session** (auto-actualisé), en le gardant visible uniquement sur **Projets**, **Historique** et **Système**.

## 2. Capacités existantes vérifiées
- `plugin/dashboard/providers/__init__.py::build_dashboard_tabs` construit déjà dynamiquement la liste des onglets selon `ui.mode`.
- `plugin/mcp/server.py` et `plugin/dashboard/api.py` supportent déjà `full_conversation: bool` sur `get_live_session_state`.
- `plugin/mcp/ui/` sépare proprement `app_js.py`, `live_views_js.py`, `views_js.py` et `styles.py` en pur DOM (`0` `innerHTML`/`eval`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| A — Filtrer `ui.mode == "mcp-app"` dans `build_dashboard_tabs` + `full_conversation=True` par défaut + nettoyage ciblé UI en 2 vagues | Aucune duplication, tests existants facilement mis à jour, HTML encore allégé (`< 512 Ko`) | Mise à jour des assertions unitaires dans `test_dashboard_providers.py`, `test_mcp_server.py` et `test_ui_live_and_charts.py` | **Retenue** |
| B — Masquer uniquement en CSS côté client | Laisse du code mort et des onglets/RPC inutiles dans le DOM | Complexité inutile | Rejetée |

## 4. Architecture retenue
- **Vague 1 (`TASK-CORE-01`) :** Évolution backend minimale et rétrocompatible (`build_dashboard_tabs` exclut les modules génériques `ui.mode == "mcp-app"` de la barre d'onglets tout en laissant `modules` intact dans `overview` ; `server.py` ouvre et actualise `live` avec `full_conversation=True` par défaut, tout en honorant un `full_conversation=False` explicite).
- **Vague 2 (`TASK-CORE-02`) :** Évolution UI pure DOM et CSS (`app_js.py`, `live_views_js.py`, `views_js.py`, `styles.py`) + mise à jour complète des tests Node/Python et entrée `CHANGELOG.md`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`docs/INDEX.md`](../docs/INDEX.md) et [`templates/repo-standard.md`](../templates/repo-standard.md).
- Invariants conservés : 100 % stdlib Python 3.10+, pur DOM (`0` `innerHTML`/`eval`), `font-size >= 12px`, HTML brut `< 512 Ko`, RO strict hors worktree, 0 toucher aux 4 autres dépôts.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-CORE-01` | `1` | `gravity` | [`2026-12-04-w1-gravity-dashboard-tabs-and-full-live.md`](../../tasks/archive/2026-12-04-w1-gravity-dashboard-tabs-and-full-live.md) | Onglets sans `mcp-app` générique et `full_conversation=True` par défaut |
| `TASK-CORE-02` | `2` | `gravity` | [`2026-12-04-w2-gravity-dashboard-ui-ux-pins.md`](../../tasks/archive/2026-12-04-w2-gravity-dashboard-ui-ux-pins.md) | Retraits/ajustements UI `[UX-PIN #2..#7]`, CSS, tests & CHANGELOG |
