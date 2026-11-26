# Task — `gravity` : `generic_provider`, `live_provider` (`_shared.transcript_reader`), `live_progress` & MCP `server.py`

- **Task ID :** `TASK-CORE-01b`
- **Spec ID :** `SPEC-CORE-01`
- **Spec source :** `specs/2026-11-26-spec-core-01-dashboard-spi-and-ui.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `7`
- **Nom de vague :** `M4 Gravity — Live Provider & MCP Server`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w6-gravity-dashboard-spi-core`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Adapter `generic_provider.py` pour relayer les vues génériques/`SPI-1` sans couplage interne, porter `live_provider.py` de `dev` en l'appuyant sur `_shared.transcript_reader` (en supprimant `_is_bridge_child_transcript` et `_BRIDGE_SNIFF_CACHE`), extraire `live_progress.py` (progression structurée sans `"0/8"`), isoler les schémas MCP dans `mcp/tools_schema.py`, et mettre à jour `mcp/server.py` (`SPI-1` dispatch, retrait `_handle_get_bridge_state` et `"0/8"` -> `"0/0"`).

## Décisions figées
- Décision 1 : `live_provider.py` délègue la lecture incrémentale JSONL et la normalisation worktree à `_shared.transcript_reader`.
- Décision 2 : `mcp/server.py` reste `< 600` L grâce à `mcp/tools_schema.py` et route les outils compagnons via `providers/spi.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/generic_provider.py` *(code, 1/5)*
  - `plugin/dashboard/providers/live_provider.py` *(code, 2/5)*
  - `plugin/dashboard/providers/live_progress.py` *(code, 3/5)*
  - `plugin/mcp/tools_schema.py` *(code, 4/5)*
  - `plugin/mcp/server.py` *(code, 5/5)*
  - `tests/test_mcp_server.py`, `tests/test_live_and_metrics_actions.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** suppression de `bridge_provider.py` (`TASK-CORE-01c`), `architect_provider.py` (`TASK-CORE-02a`), `metrics_provider.py` (`TASK-CORE-02b`), `workflow_provider.py` (`TASK-CORE-04`).

## Ancres exactes
- `plugin/dashboard/providers/generic_provider.py::get_module_info (~L45-L121)` — *relayer vues génériques / `SPI-1` sans couplage interne*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L1-L600)` — *new file sur `refonte/socle` : portage `[dev] ~L56-L670` appuyé sur `_shared.transcript_reader`, sans logique `bridge`*
- `plugin/dashboard/providers/live_progress.py::build_live_progress (~L1-L220)` — *new file : agrégation progression réelle `waves`/`tasks` (`"0/0"` par défaut)*
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L1-L285)` — *new file sur `refonte/socle` : portage `[dev] ~L8-L285` (10 outils MCP App sans référence `gravity-studio`/`bridge`)*
- `plugin/mcp/server.py::handle_jsonrpc_message (~L145-L700)` — *router `tools/call` sur `spi.py` + `live_provider`, retirer `_handle_get_bridge_state (~L505)` et `"0/8"` (`~L452`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 600` L par module, JSON-RPC `-32602` sur paramètres invalides.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `generic_provider.py`, `live_provider.py`, `live_progress.py`, `tools_schema.py` et `server.py` chacun `< 600` L.
- [ ] `0` occurrence `"0/8"` ou `bridge` actif dans `server.py` et `live_provider.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_mcp_server.py tests/test_live_and_metrics_actions.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés/supprimés, résultats tests MCP/live et confirmation `CHANGELOG.md`.
