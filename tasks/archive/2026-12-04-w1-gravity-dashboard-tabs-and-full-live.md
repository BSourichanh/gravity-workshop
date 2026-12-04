# Task — `gravity` : Onglets sans `mcp-app` générique & `full_conversation=True` par défaut

- **Task ID :** `TASK-CORE-01`
- **Spec ID :** `SPEC-CORE-03`
- **Spec source :** `specs/archive/2026-12-04-gravity-dashboard-ux-pin-cleanup.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-4`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Dashboard Tabs & Full Live Backend`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger deux comportements backend du Gravity Dashboard remontés lors du ciblage UI :
1. (`AC-1`) Empêcher les modules non dédiés en mode `mcp-app` (comme `gravity-ui`) de créer un onglet générique dans la barre principale (`build_dashboard_tabs`), tout en les conservant dans `overview["modules"]` (vue **Système**).
2. (`AC-4`) Activer `full_conversation=True` par défaut côté serveur MCP (`open_gravity_dashboard` et `gravity_get_live_session`) afin d'afficher l'ensemble des sous-agents de la conversation dans l'arbre Live sans fenêtrage `start_step`.

## Décisions figées
- Décision 1 : Dans `build_dashboard_tabs`, un module hors `DEDICATED_PROVIDERS` dont `(raw.get("ui") or {}).get("mode") == "mcp-app"` n'est pas ajouté aux `tabs` génériques. Les autres modules génériques (ex. sans `mcp-app`) restent pris en charge.
- Décision 2 : Dans `plugin/mcp/server.py`, `_handle_open_gravity_dashboard` passe `full_conversation=True` à `api.get_live_session_state(...)` et `_handle_get_live_session` lit `bool(args.get("full_conversation", True))`. Un appel explicite avec `"full_conversation": False` reste honoré.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/__init__.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
- **Exclu :** fichiers UI JS/CSS (`app_js.py`, `live_views_js.py`, `views_js.py`, `styles.py` -> Wave 2) et `CHANGELOG.md` (consolidé en Wave 2).

## Ancres exactes
- `plugin/dashboard/providers/__init__.py::build_dashboard_tabs (~L54-L147)` — *filtrer `ordered_others` si `ui.mode == "mcp-app"`*
- `plugin/mcp/server.py::_handle_open_gravity_dashboard (~L215-L226)` — *passer `full_conversation=True`*
- `plugin/mcp/server.py::_handle_get_live_session (~L416-L430)` — *défaut `args.get("full_conversation", True)`*
- `tests/test_dashboard_providers.py` — *tester exclusion des onglets génériques `mcp-app` + conservation non-`mcp-app`*
- `tests/test_mcp_server.py` — *mettre à jour `full_conversation` par défaut `True` et transition `False -> True`*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Aucune régression sur les tests existants.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `build_dashboard_tabs` exclut les modules non dédiés avec `ui.mode == "mcp-app"` et conserve les autres.
- [ ] `_handle_open_gravity_dashboard` et `_handle_get_live_session` chargent par défaut `full_conversation=True` tout en respectant un `False` explicite.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest tests/test_dashboard_providers.py tests/test_mcp_server.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés et résultat exact des vérifications.
