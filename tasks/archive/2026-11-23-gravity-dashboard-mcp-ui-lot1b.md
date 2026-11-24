# Handoff — `gravity` : Serveur MCP App stdio, UI HTML/SVG & outillage (Phase 4 — Lot 1B)

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-gravity-dashboard-mcp-app.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Le socle pur stdlib `plugin/dashboard/` (`api.py` + `core_provider`, `generic_provider`, `workflow_provider`, `metrics_provider`) est livré et validé sur `gravity` (`dev`, commit `0f4cda5`). Ce **Lot 1B** raccorde cette façade à une **MCP App native Google Antigravity** (`open_gravity_dashboard`, `ui://gravity/dashboard.html`) en 100 % bibliothèque standard Python 3.10+ et HTML/CSS/JS/SVG vanilla offline, et met à jour l'outillage (`init_env.py --dashboard`, `validate.py`, `install.py`, `/gravity`, docs et tests).

## Décisions figées
- **Coût LLM nul à l'usage interactif (`0` token) :** seul `open_gravity_dashboard` expose `_meta.ui.visibility = ["model", "app"]` (avec `entrypoints`: `aux_pane` + `global`). Tous les outils de lecture (`gravity_get_*`) utilisent `_meta.ui.visibility = ["app"]` + fast-path `since_signature`.
- **Sécurité frontend stricte (CSP & anti-XSS) :** document HTML5 autonome sans CDN ni URL externe (`http://` / `https://` absents), sans `window.confirm`/`alert`/`prompt`, et **zéro `innerHTML` dans tout le JavaScript** (construction DOM 100 % via `document.createElement`, `document.createElementNS`, `textContent` et `setAttribute`).
- **Portabilité `python3` / Windows :** conserver `"command": "python3"` dans `plugin/mcp_config.json` source ; l'adaptation vers `python` ou `py -3` ne s'applique que sur copie stagée/installée via `validate.py --fix-python-cmd` et `install.py`.
- **Budgets D4 :** `plugin/rules/AGENTS.md` doit rester **`<= 600` octets** (zéro frontmatter YAML), `plugin/skills/gravity/SKILL.md <= 6 000` octets (`description <= 160` car.), `AGENTS.md` racine `<= 2 500` octets.

## Périmètre
- **Inclus :**
  1. **`plugin/mcp_config.json`** *(UTF-8 sans BOM, LF)* :
     - Déclare `mcpServers.dashboard` avec `"command": "python3"` et `"args": ["-B", "${PLUGIN_ROOT}/mcp/server.py"]`.
  2. **`plugin/mcp/__init__.py` & `plugin/mcp/server.py`** *(100 % stdlib stdio JSON-RPC 2.0)* :
     - Constantes : `SERVER_NAME = "gravity"`, `SERVER_VERSION` lu depuis `plugin/plugin.json` (repli `"0.2.0"`), `APP_URI = "ui://gravity/dashboard.html"`, `APP_MIME = "text/html;profile=mcp-app"`, `DEFAULT_PROTOCOL_VERSION = "2025-06-18"`, `MAX_TRAJECTORY_BYTES = 450_000`.
     - Méthodes JSON-RPC 2.0 : `initialize`, `ping`, `notifications/initialized` *(notification sans réponse)*, `tools/list`, `tools/call`, `resources/list`, `resources/templates/list`, `resources/read` (`APP_URI`, sinon `-32002`), `prompts/list`.
     - **6 outils MCP exacts :**
       - `open_gravity_dashboard` (`_meta.ui`: `{"resourceUri": APP_URI, "visibility": ["model", "app"]}`, `_meta["com.google.antigravity/ui"]`: `{"entrypoints": [{"type": "aux_pane", "title": "Gravity"}, {"type": "global", "title": "Gravity"}]}`). Paramètres tous optionnels : `view` (`overview|workflow|metrics|module`), `project`, `ws`, `module_id`. Doit fonctionner avec `{}` vide, appeler `dashboard.api.get_overview` + `build_initial_summary` (et précharger `workflow` ou `metrics` selon `view`/onglets dans la limite `<= 450 KiB`), et retourner un `structuredContent` complet + `content` texte concis.
       - `gravity_get_overview` (`visibility: ["app"]`, arg optionnel `since_signature`).
       - `gravity_get_workflow_state` (`visibility: ["app"]`, args optionnels `ws`, `since_signature`).
       - `gravity_get_metrics_state` (`visibility: ["app"]`, args optionnels `project`, `limit`, `q`, `since_signature`).
       - `gravity_get_session_detail` (`visibility: ["app"]`, arg requis `target`).
       - `gravity_get_module_info` (`visibility: ["app"]`, arg requis `module_id`).
     - Exposer une API testable `handle_jsonrpc_message(msg, *, ctx=None)` acceptant `gravity_home`, `plugin_roots`, `home_dir`, `workflow_home`, `metrics_home`, `audits_dirs`, en plus du flux stdio `main()` (respectant `$GRAVITY_HOME`, `$GRAVITY_WORKFLOW_HOME`, `$GRAVITY_METRICS_HOME`, `$GRAVITY_AUDITS_DIR`).
  3. **`plugin/mcp/widget_html.py`** *(+ sous-modules éventuels `plugin/mcp/ui/` pour SRP)* :
     - Fonction `render_dashboard_html() -> str` générant le document HTML5 autonome SEP-1865 (`< 200 KiB`).
     - **Zéro `innerHTML`**, **zéro CDN / URL `http(s)://`**, **zéro `window.confirm`/`alert`/`prompt`**.
     - Thème graphite/zinc sobre calqué sur `gravity-metrics v0.5.0` via variables CSS hôtes Antigravity (`--color-background-*`, `--color-text-*`, `--color-border-*`, `--font-sans`, `--font-mono`), support auto clair/sombre (`prefers-color-scheme: light` + `:root[data-theme="light"]`), police tabulaire `tabular-nums`.
     - Protocole SEP-1865 `postMessage` : listener `"message"` enregistré avant `ui/initialize` (`protocolVersion: "2026-01-26"`), `ui/notifications/initialized`, gestion `host-context-changed`, `tool-input`, `tool-result`, `tool-cancelled`, `ping`, garde-fou `hostCaps.serverTools` (`<= 1` appel polling en vol), `com.google.antigravity/toggle-aux-pane` pour ouverture `.md` (avec repli sur `-32601`).
     - **4 vues dynamiques pilotées par `overview.tabs` :**
       - `Overview / Doctor` : statut `ok|warn|error`, `$GRAVITY_HOME`, grille modules cliquables, notice legacy lecture seule.
       - `Workflow Live` : sélecteur workspace, `stage`/`progress`/`guard_status`, profils (`mode`, `preset_profile`, `suggested_profile`, `caveman`), `role_models`, nœuds `planner/builder/reviewer`, flux `events`, polling `~1 500 ms` via `since_signature` uniquement quand onglet visible et actif, état `idle` propre si indisponible.
       - `Metrics` *(lecture seule)* : filtre `project`, recherche `q`, bascule tarif `2026`/`2027`, cartes KPI, mini-graphique SVG `by_project`, sous-vues **Sessions** (tiroir détail RO `gravity_get_session_detail` + lien `.md`), **Pending / Lifecycle** (`active_captures`, `pending_sessions`, `ignored_sessions` + rappel que `archive`/`remove` restent sous `/gravity-metrics`), **Audits Agents** (`audits` avec badges verdict + lien `index_audit` séparé).
       - `Module OCP générique` : chargement paresseux via `gravity_get_module_info({module_id})`, contrat + `storage` + listing superficiel `top_entries`.
  4. **`plugin/scripts/init_env.py`** : ajouter `--dashboard` (mutuellement exclusif avec `--status`, `--check`, `--migration-plan`), 100 % lecture seule, vérifiant `mcp_config.json`, `mcp/server.py`, `dashboard/api.py`, disponibilité `python3` et onglets découverts via `dashboard.api.get_overview`, avec sorties texte compacte et `--json`.
  5. **`plugin/scripts/validate.py`** :
     - Ajouter `"mcp"` *(et tout sous-module top-level utilisé, ex. `"ui"`, `"widget_html"`, `"server"` — privilégier des imports relatifs/packagés sous `mcp`)* à `ALLOWED_LOCAL_MODULES` et `"mcp"` à `REQUIRED_DIRS`.
     - Ajouter `"dashboard"` aux sous-commandes vérifiées dans `_validate_skills()`.
     - Ajouter `_validate_mcp_config(root, report)` (sans BOM, `mcpServers.dashboard`, `command`, existence `${PLUGIN_ROOT}/mcp/server.py`, `report.info` — jamais `report.warn` — si `"python3"` sous Windows).
     - Ajouter `has_real_python3()`, `fix_python_cmd(plugin_root)` et flag `--fix-python-cmd` (adapte `"python3"` → `"python"` ou `"py"` + `"-3"` dans `mcp_config.json` sur copie Windows).
     - Ajouter `_run_mcp_dry_run(root, report)` (sous-processus stdio isolé sur `TemporaryDirectory` validant `initialize`, `tools/list`, `resources/list`, `resources/read`, `open_gravity_dashboard({})`, `aux_pane` + `global`, `visibility == ["app"]` sur tous les `gravity_get_*`, `mimeType`, absence `innerHTML`/`http(s)://`/`window.confirm` dans HTML, taille `< 450 KiB`).
  6. **`install.py`** :
     - Ajouter `"mcp/server.py"` dans `EXEC_SCRIPTS`.
     - Ajouter `has_real_python3()`, `run_fix_python_cmd(plugin_dir)`, option `--no-fix-python`, adaptation Windows de la copie stagée avant `run_plugin_validation(staged_dir)`, mise à jour `check_environment()` et `print_next_steps()`.
  7. **Skill, règles & docs :**
     - `plugin/skills/gravity/SKILL.md` (`<= 6 000 o`, `description <= 160 car.`) : documenter `/gravity dashboard` (`open_gravity_dashboard`, `0` token LLM interactif, `init_env.py --dashboard`).
     - `plugin/rules/AGENTS.md` : rester strictement **`<= 600` octets** (zéro frontmatter, UTF-8 sans BOM, LF), ajout concis `--dashboard` / `open_gravity_dashboard`.
     - `docs/architecture.md`, `docs/roadmap.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`).
  8. **Tests isolés `TemporaryDirectory` :**
     - `tests/test_mcp_server.py` (création), `tests/test_validate.py`, `tests/test_install.py`, `tests/test_init_env.py`.

- **Exclu (réservé Lot 2 / Release) :**
  - NE PAS modifier `plugin/plugin.json` (`version` reste `"0.2.0"` jusqu'à la release).
  - NE PAS créer `bridge_provider.py` ni `architect_provider.py` (Lot 2).
  - NE PAS toucher aux 4 autres dépôts (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`).
  - NE PAS faire de `git commit` ni `git push` (gérés par `gravity-studio` après vérification indépendante).

## Fichiers probables
- `plugin/mcp_config.json` — *création*
- `plugin/mcp/__init__.py` — *création*
- `plugin/mcp/server.py` — *création*
- `plugin/mcp/widget_html.py` *(et `plugin/mcp/ui/*.py` optionnels)* — *création*
- `plugin/scripts/init_env.py` — *ajout `--dashboard`*
- `plugin/scripts/validate.py` — *ajout validation MCP, `--fix-python-cmd`, dry-run stdio*
- `install.py` — *ajout `mcp/server.py` (`0755`), `--no-fix-python` et adaptation Windows*
- `plugin/skills/gravity/SKILL.md`, `plugin/rules/AGENTS.md` — *ajout `/gravity dashboard` dans le budget D4 `<= 600 o`*
- `docs/architecture.md`, `docs/roadmap.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md` — *mise à jour*
- `tests/test_mcp_server.py` *(création)*, `tests/test_validate.py`, `tests/test_install.py`, `tests/test_init_env.py` — *tests isolés*

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % Python 3.10+ stdlib ; UTF-8 sans BOM ; LF strict ; zéro import inter-plugins ; `"command": "python3"` dans le dépôt source ; zéro `innerHTML` dans le JS ; zéro `http://`/`https://` dans l'HTML généré ; `plugin/rules/AGENTS.md <= 600 o`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `open_gravity_dashboard({})` retourne un payload `< 450 KiB`, les outils `gravity_get_*` ont `visibility: ["app"]`, `render_dashboard_html()` est autonome sans `innerHTML` ni URL externe.
- [x] Commandes passées avec 0 erreur depuis `../gravity` :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-5ac4da` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `968502a` poussé sur `origin/dev` (`feat(mcp): add native Gravity Dashboard MCP App server, UI, and tooling (Lot 1B)`).
- **Vérifications :** `validate.py --strict` `[PASS]` (0 erreur, 0 avertissement), `agy plugin validate ./plugin --strict` `✔ Validation passed` (`mcpServers 1`), `unittest` **`48/48` OK**, HTML `59 794 o` (`0` `innerHTML`, `0` URL externe), `rules/AGENTS.md` `488 o`, `SKILL.md` `2 064 o`.
- **Installation locale :** `ecosystem_install.py --update --modules gravity` OK (`core/modules.json` `5/5 valid`).
