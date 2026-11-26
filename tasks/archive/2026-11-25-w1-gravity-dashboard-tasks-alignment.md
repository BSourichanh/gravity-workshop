# Task — `gravity` : Alignement dashboard Core `handoffs/` → `tasks/`

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-module-responsibilities-dip.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Le fournisseur Architect du dashboard Core `gravity` lit encore `handoffs/` et `handoffs/archive/` alors que `gravity-architect` et `gravity/docs/architecture.md` utilisent `tasks/` et `tasks/archive/`. Cette task aligne le fournisseur, l'API, le serveur MCP et la vue UI sur `tasks/` tout en conservant un repli lecture seule legacy sur `handoffs/` si `tasks/` est absent.

## Décisions figées
- `get_architect_state()` scanne `tasks/` et `tasks/archive/` en priorité ; si `tasks/` n'existe pas sur disque, repli lecture seule sur `handoffs/` et `handoffs/archive/`.
- Clés JSON exposées : `"tasks"` et `"archived_tasks_count"` (ainsi que la liste `"tasks"` dans les tuples de troncature de `architect_provider.py` et `mcp/server.py`).
- Conserver intact `EXPECTED_MCP_TOOLS` (`gravity_get_architect_state`) et les fixtures SQLite legacy `bridge.db` (`msg_type='handoff'`) dans les tests.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** 4 fichiers code (`plugin/dashboard/providers/architect_provider.py`, `plugin/dashboard/api.py`, `plugin/mcp/server.py`, `plugin/mcp/ui/views_js.py`) et 1 fichier test (`tests/test_dashboard_providers.py`).
- **Exclu :** `plugin/scripts/validate.py`, `plugin/dashboard/providers/bridge_provider.py` / fixtures `bridge.db`, `plugin/docs/`.

## Ancres exactes
- `plugin/dashboard/providers/architect_provider.py::get_architect_state (~L595-771)` — *lire `tasks/` + `tasks/archive/` en priorité avec fallback RO `handoffs/` si `tasks/` absent ; exposer `"tasks"` et `"archived_tasks_count"` et ajuster les tuples de troncature.*
- `plugin/dashboard/api.py::build_initial_summary (~L105-115)` — *lire `arch.get("tasks")` au lieu de `arch.get("handoffs")` dans le résumé initial.*
- `plugin/mcp/server.py::_handle_get_architect_state (~L186,L328,L565)` — *mettre à jour `_enforce_trajectory_budget` (`"tasks"`), la description de `gravity_get_architect_state` (`_tool_definitions`) et le résumé texte (`data.get("tasks")`).*
- `plugin/mcp/ui/views_js.py::renderArchitectView (~L685,L790-860)` — *mettre à jour `renderArchitectSvgChart` et `renderArchitectView` pour afficher `Tasks` / `arch.tasks` / `arch.archived_tasks_count`.*
- `tests/test_dashboard_providers.py` — *adapter `TestArchitectProvider._write_mini_atelier` et `test_architect_discovery_precedence_and_code_audit_isolation` (`~L768-868`) sur `tasks/` et ajouter un test dédié au fallback RO legacy `handoffs/` (sans modifier les fixtures `bridge.db` aux `~L715,L727`).*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM et fins de ligne LF.
- Zéro modification de `EXPECTED_MCP_TOOLS` ni d'appels externes dans la MCP App.
- Respect des seuils de taille des fichiers MCP UI (éviter tout ajout superflu).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_architect_state()` remonte les fichiers de `tasks/` et le compteur `tasks/archive/` sur un atelier courant, et retombe proprement en RO sur `handoffs/` si `tasks/` est absent.
- [ ] Le résumé API, le serveur MCP et `views_js.py` affichent `tasks` de bout en bout.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests adaptés/ajoutés, résultat exact des 3 vérifications et entrée `CHANGELOG.md` proposée.
