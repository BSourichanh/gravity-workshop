# Refonte UI/UX & Unification Gravity Metrics dans Gravity Core

- **Date :** 2026-11-25
- **Statut :** `done`
- **Projets impactés :** `gravity` | `gravity-metrics`
- **Tasks :**
  - [`2026-11-25-w1-gravity-metrics-technical-and-cli.md`](../../tasks/archive/2026-11-25-w1-gravity-metrics-technical-and-cli.md)
  - [`2026-11-25-w1-gravity-live-and-actions-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-and-actions-backend.md)
  - [`2026-11-25-w2-gravity-mcp-server-and-validate.md`](../../tasks/archive/2026-11-25-w2-gravity-mcp-server-and-validate.md)
  - [`2026-11-25-w2-gravity-metrics-retire-mcp.md`](../../tasks/archive/2026-11-25-w2-gravity-metrics-retire-mcp.md)
  - [`2026-11-25-w3-gravity-ui-design-system-and-live.md`](../../tasks/archive/2026-11-25-w3-gravity-ui-design-system-and-live.md)
  - [`2026-11-25-w4-gravity-ui-metrics-redesign-and-app.md`](../../tasks/archive/2026-11-25-w4-gravity-ui-metrics-redesign-and-app.md)

---

## 1. Problème & Critères de succès
L'observabilité actuelle souffre de quatre défauts majeurs :
1. **Fragmentation :** deux MCP Apps coexistent (`open_gravity_dashboard` dans `gravity` et `open_metrics_dashboard` dans `gravity-metrics`), avec duplication et onglet Metrics Core pauvre.
2. **Focus coût `$` hors-sujet :** les KPIs, graphiques, tris par défaut et le toggle `2026/2027` mettent en avant le coût financier (`$`) plutôt que le **coût technique réel des agents** (tokens utiles, cache hit, pression contexte, effort, thinking, compactions, latence, gaspillages/erreurs).
3. **Absence de suivi temps réel :** aucun cockpit live de la session courante ni des agents actifs (`/swarm`, sous-agents natifs, `run_workflow`).
4. **Bug dossiers `/swarm` & UX pénible :** `collector.py` attribue 100 % des workers `/swarm` et sous-agents au `root_workspace` (`gravity-studio`) ; côté UI, les tableaux 10 colonnes débordent en panneau latéral (`aux_pane`) et le rendu `innerHTML` perd scroll et focus.

**Critères de succès mesurables :**
- Une seule MCP App unifiée `open_gravity_dashboard` (`gravity_dashboard`) à 4 onglets : **En direct** (`live`, défaut) | **Métriques** (`metrics`) | **Atelier** (`architect`) | **Système** (`overview`).
- Suppression complète du serveur MCP et UI de `gravity-metrics` (`config/module.json` → `"ui.mode": "none"`, `"target": "gravity"`), `/gravity-metrics` ouvrant `open_gravity_dashboard` sur `view="metrics"`.
- Actions de session (Enregistrer, Mettre à jour, Éditer, Ignorer/Restaurer, Supprimer) utilisables en 1 clic partout (panneau latéral et vue `global`) via délégation CLI DIP.
- Répartition par dossier / workspace attribuant chaque agent/worker `/swarm` à son dépôt canonique (normalisation des worktrees) avec distinction **Atelier (orchestration)** vs **Dépôts code cibles**.
- UI 100 % DOM pur (`zéro innerHTML`, `zéro http(s)://`, `zéro window.confirm|alert|prompt`), responsive `aux_pane` (1 colonne sans scroll horizontal) et `global` (Maître/Détail 2 colonnes), `< 200 KiB`, 100 % tests/validateurs verts sur `gravity` et `gravity-metrics`.

---

## 2. Capacités existantes vérifiées
- `gravity` Core possède déjà l'architecture MCP App (`server.py`, `widget_html.py`, `ui/{styles,views_js,app_js}.py`) sans `innerHTML` (74 Ko / 200 KiB) et la découverte DIP par `modules.json` (`plugin_dir`).
- `gravity-metrics` possède déjà `store.update_session_metadata()`, `lifecycle.ignore_session()` / `unignore_session()`, et l'architecture de collecte `collector.py` (mais dépassant `PY_ERROR_LINES = 1500` à `3 626 L` → toute nouvelle logique doit être extraite dans de petits sous-modules).
- Antigravity écrit en temps réel `brain/<cid>/.system_generated/{logs/transcript.jsonl, subagents/*.json, swarm/{members,plan,board}.json, tasks/task-*.log}`.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Unification Core + délégation CLI DIP + sous-modules SRP** | 1 seule MCP App, 0 import croisé, actions fluides en vue `global` et `aux_pane`, sous-modules `< 800 L`, rétrocompatibilité `history.jsonl` | Ajout sous-commandes `--json` dans `gravity-metrics/cli.py` et nouveau provider live RO dans `gravity` | **Retenue** |
| B. Dashboard Core 100 % RO + `sendMessage` | Moins de code côté Core | Casse les actions en vue `global` (pas de capacité `message`) | Rejetée |
| C. Conserver deux MCP Apps séparées | Zéro retrait MCP dans `gravity-metrics` | Maintient la fragmentation et la dette `innerHTML` | Rejetée |

---

## 4. Architecture retenue
### 4.1 Contrat `gravity-metrics` (Moteur & CLI)
- **`workspace_resolver.py` :** résolution dépôt canonique par priorité : (1) `bridge_workspace`, (2) fichiers édités (`edit_file`/`write_file`) + `git -C`/`cd` dans `run_command`, (3) `read_file` hors `specs/`/`tasks/` de `root_workspace` (reviewers RO), (4) `workspaceUris` distinct de `root_workspace`, (5) repli `root_workspace`. Normalisation des worktrees (`gravity-worktrees/<repo>-wN`, `.gemini/antigravity/worktrees/<repo>-*`, `.worktrees/<repo>-*` → `<repo>`). Distinction `workspace_kind` (`"atelier"` vs `"code"`).
- **`technical_signals.py` :** extraction des 3 nouveaux signaux depuis `PLANNER_RESPONSE` et `created_at` sans alourdir `collector.py` :
  - `thinking_calls`, `thinking_chars`, `thinking_est_tokens`
  - `compaction_count` (chute contexte `ctx[n] < 0.55 * ctx[n-1]` avec `ctx[n-1] > 40_000` ou `/compact` dans `USER_INPUT`)
  - `latency_p50_ms`, `latency_p95_ms`, `latency_avg_ms`
- **`history.py` :** conservation intégrale des champs existants lus par `../gravity-workflow/plugin/observability/metrics_signals.py` (`status`, `project`, `ended_at`, `error_rate_pct`, `cache_hit_rate_pct`, `max_context_tokens`, `duplicate_spawns`, `rewind_calls`, `interrupted_agents`, `cost_usd`, `cost_output_usd`) + ajout optionnel des champs techniques (`thinking_est_tokens`, `compaction_count`, `latency_p95_ms`, `workspace_details`).
- **`cli.py` :** support `--json` sur toutes les commandes + ajout `update-meta` (`--label`, `--project`, `--note`), `ignore`, `unignore` (délégation directe à `store.update_session_metadata` et `lifecycle.{ignore,unignore}_session`).
- **Retrait MCP :** suppression `plugin/mcp_config.json` et `plugin/mcp/` ; `module.json` → `"ui": {"mode": "none", "target": "gravity"}` ; `pre_invocation_metrics.py` → handoff vers `open_gravity_dashboard` (`gravity_dashboard`, `view="metrics"`).

### 4.2 Contrat `gravity` Core (Providers Live/Actions, MCP & UI)
- **`live_provider.py` :** scan RO incrémental par `(path, inode, size)` (`seek(last_offset)`) de `~/.gemini/antigravity/brain/*/.system_generated/` (`transcript.jsonl`, `subagents/*.json`, `swarm/{members,plan,board}.json`, `tasks/task-*.log`) + `$GRAVITY_METRICS_HOME/{session_meta.json,active_captures.json}` + fusion état `workflow` (`workflow_provider.py`). Retourne `{unchanged: true}` si `since_signature` identique.
- **`metrics_actions.py` :** résout `<metrics_plugin_dir>/scripts/cli.py` via `modules.json` (`plugin_dir`, zéro import Python), exécute en `subprocess.run` sans shell (`record`, `update`, `update-meta`, `ignore`, `unignore`, `remove`) avec `--json` et timeout borné.
- **`metrics_provider.py` + `metrics_audits.py` :** enrichissement technique (agrégation `thinking`, `compaction`, latences, `by_workspace` normalisé `atelier` vs `code`), lecture d'audit RO (`read_audit_ro`) confinée aux racines `audits/agents/`.
- **Serveur MCP (`tools_schema.py` + `server.py`) :**
  - `VALID_VIEWS = ("live", "metrics", "architect", "overview", "workflow")` (défaut `"live"` ; `"workflow"` redirige sur `"live"`).
  - Outils `app`-only ajoutés à `EXPECTED_MCP_TOOLS` : `gravity_get_live_session`, `gravity_metrics_action`, `gravity_read_audit` (tous validés par `validate.py --strict`).
- **UI adaptative (`styles.py`, `charts_js.py`, `live_views_js.py`, `metrics_views_js.py`, `views_js.py`, `app_js.py`) :**
  - Header épuré (zéro toggle `2026/2027`, statut Live + Pause/Play + fraîcheur).
  - **En direct :** sélecteur session active, bandeau santé technique + progression workflow, cartes agents groupées (`Actifs` / `En attente` / `Terminés`) avec modèle, dépôt canonique (`atelier`/`code`), tâche `plan.json` + dernier outil, jauge contexte (`>128k` alerte, `>200k` critique), panneau dépliable `Activité récente` (`tool_calls` + `swarm/board.jsonl`), boutons `Enregistrer`/`Mettre à jour`.
  - **Métriques :** 3 sous-vues (`Vue d'ensemble technique` | `Sessions` [bandeau À enregistrer + Comparateur A/B + fiche détail Synthèse/Agents/Diagnostic + `$` uniquement en note discrète secondaire] | `Audits Agents`).
  - Responsive `aux_pane` (1 colonne fluide, zéro scroll horizontal) et `global` (2 colonnes Maître/Détail), patch DOM ciblé conservant scroll/focus, `< 200 KiB`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md) et [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) :
  - 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF, branche `dev`.
  - Respect seuils `audit_ecosystem.py` : `PY_WARN_LINES = 800`, `PY_ERROR_LINES = 1500` (sous-modules `live_provider.py`, `metrics_actions.py`, `tools_schema.py`, `workspace_resolver.py`, `technical_signals.py` tous `< 500 L` ; `collector.py` réduit ou stable sans gonflement).
  - `gravity-metrics/plugin/rules/AGENTS.md <= 600` o (avertissement) / `<= 1 000` o (erreur) ; `SKILL.md <= 6 000` o ; `gravity/plugin/scripts/validate.py` `MCP_HTML_MAX_BYTES = 200 KiB`, zéro `innerHTML`/`http(s)://`/`window.confirm|alert|prompt`.
  - Rétrocompatibilité `history.jsonl` garantie pour `gravity-workflow/plugin/observability/metrics_signals.py`.

---

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-metrics-technical-and-cli.md`](../../tasks/archive/2026-11-25-w1-gravity-metrics-technical-and-cli.md) — *Vague 1 (`gravity-metrics`) — Correctif dossiers `/swarm`, signaux techniques et CLI `--json` complet.*
2. [`2026-11-25-w1-gravity-live-and-actions-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-and-actions-backend.md) — *Vague 1 (`gravity`) — Provider temps réel incrémental `brain/`, délégation CLI DIP et métriques techniques.*
3. [`2026-11-25-w2-gravity-mcp-server-and-validate.md`](../../tasks/archive/2026-11-25-w2-gravity-mcp-server-and-validate.md) — *Vague 2 (`gravity`) — Extension outils MCP (`live`, `actions`, `read_audit`), budget trajectoire et `validate.py`.*
4. [`2026-11-25-w2-gravity-metrics-retire-mcp.md`](../../tasks/archive/2026-11-25-w2-gravity-metrics-retire-mcp.md) — *Vague 2 (`gravity-metrics`) — Retrait serveur MCP/UI, bascule hook/docs vers `open_gravity_dashboard`.*
5. [`2026-11-25-w3-gravity-ui-design-system-and-live.md`](../../tasks/archive/2026-11-25-w3-gravity-ui-design-system-and-live.md) — *Vague 3 (`gravity`) — Design system adaptatif CSS, composants SVG/DOM et vue Cockpit `En direct`.*
6. [`2026-11-25-w4-gravity-ui-metrics-redesign-and-app.md`](../../tasks/archive/2026-11-25-w4-gravity-ui-metrics-redesign-and-app.md) — *Vague 4 (`gravity`) — Refonte sous-vues `Métriques` (Vue technique, Sessions/Comparateur A/B, Audits) et contrôleur `app_js.py`.*
