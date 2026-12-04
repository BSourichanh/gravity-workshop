# Task — `gravity` : Backend Live Sessions, Collision Archives & Full Toggle

- **Task ID :** `TASK-UX-13`
- **Spec ID :** `SPEC-UX-04`
- **Spec source :** `specs/archive/2026-12-01-dashboard-startup-live-subagents.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `Backend Live Sessions & Full Toggle`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger côté backend `gravity` la découverte et la projection des sessions Live au démarrage d'Antigravity sans casser la fenêtre `start_step` (`SPEC-UX-03`) :
1. Conserver les runs archivés de `recent_archived` ayant un `detail_slug` distinct même si leur `conversation_id` réapparaît dans `seen_live` (`archive_only=True`, `session_key=detail_slug`).
2. Exposer `hidden_subagents_count`, `windowed` et `full_conversation` sur `selected_session`, et supporter `full_conversation=True` sur `gravity_get_live_session` / `api.get_live_session_state`.
3. Étendre l'éligibilité des sessions multi-agents non archivées à `48h` (`LIVE_GRAVITY_RECENT_WINDOW_S`) et prioriser les sessions portant des signaux Gravity dans `recent_roots` avant les sessions nues non suivies.
4. Extraire la logique pure de découverte dans `plugin/dashboard/providers/live_sessions.py` (`<= 260 L`) pour maintenir `live_provider.py <= 650 L`.

## Décisions figées
- Décision 1 : Créer le module pur `plugin/dashboard/providers/live_sessions.py` (`<= 260 L`) et déléguer depuis `live_provider.py` (`<= 650 L`) en gardant `_discover_brain_sessions` comme wrapper rétrocompatible.
- Décision 2 : Conserver `full_conversation=False` par défaut (`SPEC-UX-03` `AC-1` 100 % intact) ; inclure `full_conversation` dans `sig_parts` de `get_live_session_state`.
- Décision 3 : Pour une entrée `archive_only` en collision (`session_key != cid`), appeler `session-detail` avec `target=session_key` (et repli sur `cid`), et maintenir `target=cid` en priorité pour les entrées `archive_only` sans collision afin de préserver la compatibilité des stubs existants.
- Décision 4 : Garder `LIVE_RECENT_WINDOW_S = 6 * 3600` inchangé pour les sessions sans sous-agents/swarm afin de préserver `test_freshness_filtering_archived_via_signal_bus_and_fallback`.

## Périmètre (`5` fichiers code `<= 5`)
- **Inclus :**
  - `plugin/dashboard/providers/live_sessions.py` *(code, nouveau `<= 260 L`)*
  - `plugin/dashboard/providers/live_provider.py` *(code, `<= 650 L`)*
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/mcp/tools_schema.py` *(code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** fichiers UI `plugin/mcp/ui/*` (réservés à `TASK-UX-14`), `gravity-metrics`, `gravity-architect`, `gravity-workflow`, `shared/gravity_shared/`.

## Ancres exactes
- `plugin/dashboard/providers/live_sessions.py::discover_brain_sessions (~L1-L240)` — *nouveau module pur : `LIVE_GRAVITY_RECENT_WINDOW_S = 48 * 3600`, détection multi-agents/signaux Gravity, conservation des archives en collision (`session_key = detail_slug`, `archive_only=True`), tri `recent_roots` + `6h..48h`, `count_hidden_window_children`*
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L504-L590)` — *déléguer vers `live_sessions.discover_brain_sessions` en préservant la signature rétrocompatible*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L593-L790)` — *ajouter `full_conversation: bool = False`, inclure dans `sig_parts`, résoudre `session_key`/`detail_slug`, exposer `hidden_subagents_count`, `windowed`, `full_conversation`, neutraliser `window_start_step`/`window_started_at` si `full_conversation=True`*
- `plugin/dashboard/api.py::get_live_session_state (~L281-L340)` — *accepter et transmettre `full_conversation: bool = False`*
- `plugin/mcp/server.py::_handle_get_live_session (~L396-L419)` — *transmettre `full_conversation=bool(args.get("full_conversation", False))`*
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L69-L95)` — *déclarer la propriété optionnelle booléenne `full_conversation` sur `gravity_get_live_session`*
- `tests/test_live_phases.py` — *tester `hidden_subagents_count`, `full_conversation=True/False` et préservation `test_reused_conversation_start_step_window_and_isolation`*
- `tests/test_live_and_metrics_actions.py` — *tester archive en collision `session_key=detail_slug`, fenêtre `48h` multi-agents, priorisation Gravity `< 6h` et non-régression `test_freshness_filtering_archived_via_signal_bus_and_fallback`*
- `tests/test_mcp_server.py` — *tester transmission `full_conversation` sur `gravity_get_live_session` et schéma MCP*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, UTF-8 sans BOM / LF, zéro symlink suivi.
- `plugin/dashboard/providers/live_sessions.py <= 260 L`, `plugin/dashboard/providers/live_provider.py <= 650 L`, aucun `.py >= 800 L`.
- Zéro modification dans `_shared/` ; `sync_shared.py --check --repos gravity` et `validate.py --strict` passants.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `session_key` permet de conserver et sélectionner les runs archivés sur une conversation réutilisée sans collision (`AC-2`).
- [ ] `hidden_subagents_count`, `windowed` et `full_conversation` fonctionnent avec bascule `full_conversation=True/False` (`AC-3`).
- [ ] Fenêtre `48h` multi-agents non archivés et priorisation Gravity `< 6h` opérationnelles sans régression `6h` sessions simples (`AC-4`).
- [ ] Budgets de lignes (`<= 260 L` / `<= 650 L` / `< 800 L`) respectés (`AC-5`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_sessions.py` et `live_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
