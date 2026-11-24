# Providers Bridge RO & Architect (Lot 2)

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-gravity-dashboard-mcp-app.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Le socle Dashboard MCP App **Lot 1A + 1B** (`0f4cda5`, `968502a`) expose déjà `Core / Doctor`, `Workflow Live`, `Metrics` RO et les cartes génériques OCP. Ce **Lot 2** côté **`gravity`** ajoute les 2 providers dédiés lecture seule restants (**`Bridge`** sur `bridge.db` SQLite WAL `?mode=ro`, et **`Architect`** sur l'atelier Hot/Cold + `audits/code/`), leurs outils MCP `visibility: ["app"]` et leurs vues HTML/SVG sans `innerHTML`.

## Décisions figées
- **100 % stdlib Python 3.10+ & 100 % lecture seule :** zéro import inter-plugins ; zéro création/écriture/lock sur `bridge.db` ou les dossiers d'atelier.
- **`bridge.db` strictement `?mode=ro` :** ouverture via `sqlite3.connect(f"{db_path.resolve().as_uri()}?mode=ro", uri=True, timeout=1.0)` + `PRAGMA query_only = ON`, uniquement si `db_path.is_file()`, avec gestion tolérante `sqlite3.Error`.
- **Séparation `audits/code/` vs `audits/agents/` :** `architect_provider` lit **exclusivement** `audits/code/` (jamais `audits/agents/`), en excluant `_*` (`_TEMPLATE.md`) et en isolant `README.md` dans `index_audit`.
- **Sécurité frontend stricte :** zéro `innerHTML`, zéro URL `http(s)://`, zéro `window.confirm`/`alert`/`prompt`, `since_signature` sur les 2 nouveaux outils, chaque `CallToolResult <= 450_000` octets.

## Périmètre
- **Inclus :**
  1. **`plugin/dashboard/providers/bridge_provider.py`** (`get_bridge_state`) :
     - Signature : `get_bridge_state(since_signature: str = "", status: str = "", limit: int = 50, *, gravity_home: Optional[Path] = None, bridge_home: Optional[Path] = None, db_path: Optional[Path] = None) -> dict[str, Any]`.
     - Résolution RO : `db_path` > `<bridge_home>/bridge.db` > `<resolve_module_home("bridge", env_override="GRAVITY_BRIDGE_HOME", gravity_home=gravity_home)>/bridge.db`.
     - `stat_token` sur `bridge.db`, `bridge.db-wal`, `bridge.db-shm` + filtres (`status`, `limit` borné `1..200`) pour `since_signature`.
     - Requêtes RO sur `workspaces`, `threads`, `messages` (compte messages / non-lus par fil, **aperçu tronqué <= 160 car. uniquement — jamais tout le `body` brut**) et `jobs` (`direction = 'outbound' | 'callback'`, statuts `queued`/`claimed`/`dispatched`/`completed`/`failed`/`cancelled`).
     - KPIs : `workspaces_count`, `online_count`, `offline_count`, `unlinked_count` (`sidecar_last_seen_at` UTC `<= 45s` = `online`, sinon `offline` ; sans `sidecar_id` = `unlinked`), `threads_open`, `threads_done`, `notify_caller_threads`, `jobs_by_status`, `outbound_jobs`, `callback_jobs`. Si `bridge.db` absent → `available: False`, valeurs vides propres sans exception.
  2. **`plugin/dashboard/providers/architect_provider.py`** (`get_architect_state`) :
     - Signature : `get_architect_state(since_signature: str = "", *, gravity_home: Optional[Path] = None, bridge_home: Optional[Path] = None, architect_home: Optional[Path] = None, architect_workspace: Optional[Path] = None) -> dict[str, Any]`.
     - Découverte RO du dossier atelier : `architect_workspace` > `$GRAVITY_ARCHITECT_WORKSPACE` > `architect_home`/`$GRAVITY_ARCHITECT_HOME` (si contient `ECOSYSTEM.md`/`projects.json`) > scan RO des `workspaces.canonical_path` dans `bridge.db` (`?mode=ro`) possédant `ECOSYSTEM.md` + `projects.json` > repli RO vers `resolve_module_home("architect", ...)` sans écriture.
     - Lit RO : `ECOSYSTEM.md` (existence, taille en octets, URI, statut/lignes alertes résumées), `tracking/snapshots/delta.md` (date, statut éditorial, URI), `projects.json` (dépôts suivis + versions), inventaire léger `specs/` (actives hors `archive/` et `_*`), `handoffs/` (en attente hors `archive/` et `_*`), et **`audits/code/*.md`** (`audit_id`, `title`, `verdict`, `verdict_tone`, `date`, `size_bytes`, `excerpt`, `uri` ; `README.md` séparé en `index_audit` ; exclusion stricte `audits/agents/` et `_*`).
     - Fast-path `since_signature` et budget payload `< 450_000` octets.
  3. **Intégration OCP & MCP :**
     - `plugin/dashboard/providers/__init__.py` : `DEDICATED_PROVIDERS = ("core", "workflow", "metrics", "bridge", "architect")` + labels (`"bridge": "Bridge"`, `"architect": "Architect"`) dans `build_dashboard_tabs()`.
     - `plugin/dashboard/api.py` : exporter `get_bridge_state`, `get_architect_state`, enrichir `build_initial_summary`.
     - `plugin/mcp/server.py` : ajouter `"bridge"` et `"architect"` à `VALID_VIEWS`, précharger léger si `view == "bridge"` / `"architect"` (dans le plafond `450_000` o), et ajouter les 2 outils `visibility: ["app"]` : `gravity_get_bridge_state` et `gravity_get_architect_state`.
     - `plugin/mcp/ui/` (`views_js.py`, `app_js.py`, `styles.py`) : ajouter les 2 vues dédiées `Bridge` (sidecars online/offline/unlinked, fils `open`/`done`, indicateur `notify_caller` & `callback` jobs) et `Architect` (atelier, delta éditorial, dépôts suivis, specs/handoffs actifs, audits code + ouverture `.md` via `toggle-aux-pane`) — **0 `innerHTML`**, **0 URL externe**.
  4. **Tests, CHANGELOG & docs :**
     - `tests/test_dashboard_providers.py` : tests isolés `TemporaryDirectory` pour `bridge_provider` (mini `bridge.db` WAL avec `workspaces`/`threads`/`messages`/`jobs`, absence DB, `since_signature`, aperçu borné) et `architect_provider` (mini atelier avec `ECOSYSTEM.md`, `delta.md`, `projects.json`, `specs/`, `handoffs/`, `audits/code/` + `audits/agents/` ignoré).
     - `tests/test_mcp_server.py` : tests `gravity_get_bridge_state`, `gravity_get_architect_state`, `open_gravity_dashboard({"view": "bridge"})` / `{"view": "architect"}`.
     - `CHANGELOG.md` (`## [Unreleased]`), `docs/architecture.md`, `docs/roadmap.md`.

- **Exclu :**
  - NE PAS modifier `plugin/plugin.json` (`0.2.0`), ni toucher aux autres dépôts (`gravity-workflow` retirera son sidecar `4789` dans un lot séparé).
  - NE PAS faire de `git commit` ni `git push`.

## Fichiers probables
- `plugin/dashboard/providers/bridge_provider.py` — *création*
- `plugin/dashboard/providers/architect_provider.py` — *création*
- `plugin/dashboard/providers/__init__.py`, `plugin/dashboard/api.py` — *enregistrement `bridge` & `architect`*
- `plugin/mcp/server.py`, `plugin/mcp/ui/{views_js,app_js,styles}.py` — *outils MCP `app`-only & 2 vues UI sans `innerHTML`*
- `tests/test_dashboard_providers.py`, `tests/test_mcp_server.py` — *tests isolés*
- `docs/architecture.md`, `docs/roadmap.md`, `CHANGELOG.md` — *mise à jour*

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % stdlib Python 3.10+ ; UTF-8 sans BOM ; LF strict ; `plugin/rules/AGENTS.md <= 600 o` ; `plugin/skills/gravity/SKILL.md <= 6 000 o` ; `AGENTS.md <= 2 500 o` ; `"command": "python3"` conservé ; 0 `innerHTML` ; 0 `http(s)://`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → 0 erreur, 0 avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-d1ad64` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `526d4ac` poussé sur `origin/dev` (`feat(dashboard): add read-only Bridge SQLite and Architect providers and UI (Lot 2)`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` **`52/52` OK**, HTML `84 316 o` (`0` `innerHTML`, `0` URL externe), 17/17 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity,gravity-architect` OK (`core/modules.json` `5/5 valid`).
