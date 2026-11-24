# Dashboard unifié Gravity en sidecar local (`gravity/dashboard`)

- **Date :** 2026-11-23
- **Statut :** `superseded` *(remplacée par [`../2026-11-23-gravity-dashboard-mcp-app.md`](../2026-11-23-gravity-dashboard-mcp-app.md) suite à l'arbitrage D1/D2)*
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-metrics` | `gravity-bridge` | `gravity-architect`
- **Handoffs :** aucun

> **Motif de remplacement (D1/D2 — `2026-11-23`) :** Sur Antigravity `App v2.34.0+`, les **MCP Apps natives** (`com.google.antigravity/ui.entrypoints` avec `global` plein écran + `aux_pane` latéral et outils `visibility: ["app"]` à `0` token LLM) apportent une expérience unifiée supérieure sans port TCP local (`4790`), sans surface réseau/CSRF ni opt-in manuel dans `~/.gemini/config/config.json`, tout en restant alignées avec `gravity-metrics@0.4.3` et `IMPACT.md` §2A. Cette fiche est archivée pour référence historique.

---

## 1. Problème & Critères de succès

### Problème
Aujourd'hui, l'observabilité de l'écosystème Gravity est fragmentée et coûteuse en friction :
- `gravity-workflow` expose un sidecar HTTP/SSE mono-module (`live-widget` sur `127.0.0.1:4789`) dédié au graphe d'équipe et aux garde-fous.
- `gravity-metrics` expose une MCP App interactive (`open_metrics_dashboard`), utile en contexte conversationnel mais soumise au cycle d'invocation agent/MCP et au viewport du panneau latéral.
- `gravity` Core (`ui-host`), `gravity-bridge` et `gravity-architect` n'ont aucune vue graphique consolidée.
- La roadmap initiale `gravity v0.2.0` envisageait une convergence 100 % MCP App, alors qu'un **sidecar local permanent** avait été étudié pour un usage cockpit continu hors conversation.

### Critères de succès historiques (repris et adaptés dans la spec MCP App)
1. Un seul cockpit unifié hébergé par `gravity`, activé dynamiquement selon `$GRAVITY_HOME/core/modules.json`.
2. Zéro dépendance externe (100 % stdlib Python 3.10+ et HTML/CSS/JS/SVG vanilla offline).
3. Découplage OCP strict (zéro import Python entre plugins, lecture seule en Lot 1).

---

## 2. Architecture initialement envisagée (non retenue)

- Sidecar HTTP/SSE `gravity/plugin/sidecars/dashboard/` sur `127.0.0.1:4790` (`sidecar.json` avec opt-in manuel `~/.gemini/config/config.json`).
- Endpoints `GET /api/*` + `GET /api/workflow/stream` (SSE).
- Remplacé par `gravity/plugin/mcp_config.json` + `gravity/plugin/mcp/server.py` (stdio JSON-RPC 2.0, `APP_URI = "ui://gravity/dashboard.html"`, polling léger `since_signature` à `0` token LLM) dans [`../2026-11-23-gravity-dashboard-mcp-app.md`](../2026-11-23-gravity-dashboard-mcp-app.md).
