# Task — `gravity` : Caches Live, `include_pending=False` SPI & Bootstrap MCP

- **Task ID :** `TASK-AUD-10`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `2`
- **Nom de vague :** `Caches Live, Bootstrap MCP & Lecteur Architect`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Accélérer et sécuriser les providers Dashboard et le bootstrap MCP (`CODE-04-3`, `CODE-04-5`, `CODE-04-8`) : cacher `transcript_has_gravity_cmd_after`, protéger tous les caches de `live_provider.py` sous `_CACHE_LOCK` (en restant `< 800 L`), passer `include_pending: bool = False` par SPI dans `api.py::get_metrics_state`, et ajouter `workspace`/`repo` optionnels sur `open_gravity_dashboard` (en nettoyant `VALID_METRICS_SUBS`).

## Décisions figées
- Décision 1 : Dans `live_sessions.py::transcript_has_gravity_cmd_after`, ajouter un cache LRU borné (verrouillé) indexé par `(resolved_path_or_str, st_ino, st_size, st_mtime_ns, after_step, after_epoch)`.
- Décision 2 : Dans `live_provider.py`, protéger les 8 caches mutables et `_CACHE_STATS` sous `_CACHE_LOCK` via des helpers compacts sans dépasser `798 L` (objectif `<= 785 L`).
- Décision 3 : Dans `api.py::get_metrics_state`, ajouter `include_pending: bool = False` et transmettre `"include_pending": bool(include_pending)` dans `params` SPI.
- Décision 4 : Dans `server.py` (`VALID_METRICS_SUBS`, `_handle_open_gravity_dashboard`) et `tools_schema.py`, retirer `"pending"`/`"compare"` de `VALID_METRICS_SUBS`, accepter `workspace`/`repo` optionnels sur `open_gravity_dashboard`, les propager à `get_metrics_state` et inclure `initial_workspace`/`initial_repo` dans `structuredContent`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_sessions.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/mcp/tools_schema.py` *(code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/mcp/widget_html.py`, `plugin/mcp/ui/*` *(traités en `W3`)*.

## Ancres exactes
- `plugin/dashboard/providers/live_sessions.py::transcript_has_gravity_cmd_after (~L57-L95)` — *cache LRU borné verrouillé par `(ino, size, mtime_ns, after_step, after_epoch)`*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L49-L144, ~L322-L505, ~L570-L795)` — *protéger tous les caches et `_CACHE_STATS` sous `_CACHE_LOCK`, rester `<= 785 L`*
- `plugin/dashboard/api.py::get_metrics_state (~L68-L102)` — *ajouter `include_pending: bool = False` et propager `"include_pending"` dans `params` SPI*
- `plugin/mcp/server.py::_handle_open_gravity_dashboard (~L38, ~L194-L299)` — *retirer `pending`/`compare` de `VALID_METRICS_SUBS`, propager `workspace`/`repo` et émettre `initial_workspace`/`initial_repo`*
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L47)` — *retirer `pending`/`compare` et documenter `workspace`/`repo` optionnels sur `open_gravity_dashboard`*
- `tests/test_dashboard_providers.py` — *tester cache `transcript_has_gravity_cmd_after`, thread-safety caches Live et `include_pending=False` SPI*
- `tests/test_mcp_server.py` — *tester `open_gravity_dashboard` avec `workspace`/`repo`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, zéro `shell=True`, `live_provider.py < 800 L` (visé `<= 785 L`), `server.py < 800 L`, `EXPECTED_MCP_TOOLS` intact (`11` outils), UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `transcript_has_gravity_cmd_after` réutilise le cache sur fichier inchangé et tous les caches de `live_provider.py` passent sous `_CACHE_LOCK`.
- [ ] `api.get_metrics_state()` transmet `include_pending=False` par défaut et `open_gravity_dashboard` propage `workspace`/`repo`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_provider.py` et `server.py`, résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
