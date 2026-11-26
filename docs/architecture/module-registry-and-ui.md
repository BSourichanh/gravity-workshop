---
id: module-registry-and-ui
layer: warm
domain: architecture
scope: [gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: false
depends_on: [ecosystem-topology]
files:
  - ../gravity/plugin/core/registry.py
  - ../gravity/plugin/mcp/server.py
  - ../gravity/plugin/mcp/widget_html.py
  - ../gravity/plugin/mcp/ui/app_js.py
  - ../gravity/plugin/dashboard/api.py
  - ../gravity/plugin/dashboard/providers/__init__.py
  - ../gravity/plugin/dashboard/providers/spi.py
  - ../gravity/plugin/dashboard/providers/generic_provider.py
---

# Registre des Modules & Cockpit MCP App (`SPI-1` / `SPI-2`)

Architecture de découverte de plugins (`config/module.json` v1) et d'exposition UI unifiée via `gravity`.
**Hors-périmètre :** documentation utilisateur du dashboard (`../gravity/docs/module-contract.md`, `../gravity/docs/architecture.md`).

## Contrat `config/module.json` (v1)

Validé par `../gravity/plugin/core/registry.py::validate_module_contract` lors du scan `discover_modules` sur `~/.gemini/config/plugins/` :

| Champ | Contrainte | Rôle |
|---|---|---|
| `schema_version` | `1` (int exact) | Version du contrat module |
| `id` / `plugin_name` | Slug `^[a-z0-9][a-z0-9_-]*$` / chaîne | Identifiant registre et correspondance `plugin.json:name` |
| `storage` | `{subdir, env_override}` | Sous-dossier `$GRAVITY_HOME/<subdir>` et surcharge env |
| `commands`, `capabilities` | Listes de chaînes non vides | Commandes slash et capacités déclarées |
| `ui` | `{mode, target}` (`core` ou `none` -> `gravity`) | Hôte ou délégation vers le dashboard Core |
| `signals` | `{produces, consumes}` | Contrats `signal_v1` via `_shared.signal_bus` (`SPI-3`) |
| `dashboard` *(opt. `SPI-1`)* | `{provider_script, views[], actions[]}` | Point d'entrée `scripts/dashboard_provider.py` du module |
| `capture_policy` *(opt. `SPI-2`)* | `{commands, exclude_subcommands, consultative_bypass, label_prefix}` | Règles déclaratives lues par `gravity-metrics` |

## Serveur MCP stdio & UI SEP-1865

- **Serveur JSON-RPC 2.0 :** `../gravity/plugin/mcp/server.py` (stdio, 10 outils : `open_gravity_dashboard` visible modèle+app + `9` outils `visibility: ["app"]` à `0` token LLM).
- **Façade lecture seule :** `../gravity/plugin/dashboard/api.py::build_initial_summary` (`0/0` par défaut hors vague active, plafond payload `450_000` B via `providers/__init__.py::enforce_payload_budget`, fast-path `unchanged_response`).
- **UI HTML5 pure DOM :** `../gravity/plugin/mcp/widget_html.py::render_dashboard_html` (`< 150` KiB, zéro `innerHTML`, zéro URL HTTP externe, 4 onglets cœur + onglets OCP modules).

## Routage SPI des providers (`DEC-ARCH-01` M4)
- **État livré M4 (`TASK-CORE-01`) :** `dashboard/providers/spi.py` résout les modules depuis `core/modules.json` et appelle `<plugin_dir>/scripts/dashboard_provider.py` (`shell=False`, timeout `15s`) pour les domaines compagnons (`architect`, `workflow`, `metrics`), ou `generic_provider.py` en repli statique.
- **Actions Metrics (`gravity_metrics_action`) :** validation regex stricte de `target` puis appel `cli.py --json` (`shell=False`, timeout `20s`).
- **Confinement audits (`gravity_read_audit`) :** lecture strictement confinée à `<atelier>/audits/agents/` (zéro symlink/jonction, zéro accès à `audits/code/`).
