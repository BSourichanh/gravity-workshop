# Task — `gravity` : Serveur MCP, schéma outils & `validate.py`

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-live-and-actions-backend`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Adapter le serveur MCP `gravity_dashboard` pour unifier les vues (`live` par défaut, `metrics`, `architect`, `overview`, avec alias `workflow` -> `live`), exposer les nouveaux outils `app`-only (`gravity_get_live_session`, `gravity_metrics_action`, `gravity_read_audit`), garder `mcp/server.py` sous `800 L` en extrayant les schémas JSON dans `tools_schema.py`, et mettre à jour `validate.py --strict` + tests serveur MCP.

## Décisions figées
- **Vues unifiées :** `VALID_VIEWS = ("live", "metrics", "architect", "overview", "workflow")` ; défaut `"live"` ; `"workflow"` mappé sur l'onglet `"live"` (rétrocompatibilité). `open_gravity_dashboard` accepte en plus `target` (cid/slug) et `metrics_sub` (`overview` | `sessions` | `pending` | `audits` | `compare`) transmis au client.
- **Extraction `tools_schema.py` :** déplacer `build_tool_definitions()` hors de `server.py` pour garder `server.py < 800 L`.
- **Nouveaux outils `visibility: ["app"]` :**
  - `gravity_get_live_session` (`session_id`, `since_signature`, `include_events`)
  - `gravity_metrics_action` (`action`: `record|update|update-meta|ignore|unignore|remove`, `conversation_id`, `slug`, `label`, `project`, `note`, `workspace`)
  - `gravity_read_audit` (`path` confiné aux racines `audits/agents/`)
- **Validation stricte :** mettre à jour `EXPECTED_MCP_TOOLS` (`10` outils) et imposer `visibility == ["app"]` sur tous les outils `gravity_*` (tout sauf `open_gravity_dashboard`).
- **Onglets `providers/__init__.py` :** aligner `build_dashboard_tabs()` sur les 4 onglets `live` (En direct), `metrics` (Métriques), `architect` (Atelier), `overview` (Système).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/tools_schema.py` *(nouveau, code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/dashboard/providers/__init__.py` *(code)*
  - `plugin/scripts/validate.py` *(code)*
  - `tests/test_mcp_server.py` *(test)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `plugin/mcp/ui/*`, `plugin/mcp/widget_html.py`, `../gravity-metrics/*`.

## Ancres exactes
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L1-L220)` — *définitions JSON Schema des 10 outils MCP (`open_gravity_dashboard` + 9 outils `visibility: ["app"]`).*
- `plugin/mcp/server.py::VALID_VIEWS (~L20-L26)` & `_handle_open_gravity_dashboard (~L367-L463)` & `_TOOL_DISPATCH (~L590-L670)` — *défaut `"live"`, redirection `"workflow" -> "live"`, paramètres `target`/`metrics_sub`, dispatch `gravity_get_live_session`, `gravity_metrics_action`, `gravity_read_audit`, budget trajectoire (`< 450_000 B`).*
- `plugin/dashboard/providers/__init__.py::build_dashboard_tabs (~L67-L143)` — *aligner les 4 onglets `live`, `metrics`, `architect`, `overview`.*
- `plugin/scripts/validate.py::EXPECTED_MCP_TOOLS (~L55-L63)` & `_run_mcp_dry_run (~L823-L846)` — *mettre à jour les 10 outils attendus et vérifier `visibility == ["app"]` pour tous les `gravity_*`.*
- `tests/test_mcp_server.py` — *tester `tools/list`, `open_gravity_dashboard` (vues `live`/`metrics`/`workflow` alias), `gravity_get_live_session`, `gravity_metrics_action`, `gravity_read_audit` et garde sécurité.*
- `CHANGELOG.md` — *entrée `[Unreleased]` produite en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- `plugin/mcp/server.py` et `plugin/mcp/tools_schema.py` sous `800 L`.
- `MAX_TRAJECTORY_BYTES = 450_000` respecté sur `open_gravity_dashboard`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `tools/list` expose exactement les 10 outils attendus avec `visibility: ["app"]` sur les 9 outils internes.
- [ ] `open_gravity_dashboard({})` s'ouvre par défaut sur `view="live"` avec payload live + overview + metrics + architect sous `450_000` octets.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fichiers modifiés/créés, nombre de lignes de `server.py`, résultat des tests MCP et des 3 vérifications, confirmation `CHANGELOG.md`.
