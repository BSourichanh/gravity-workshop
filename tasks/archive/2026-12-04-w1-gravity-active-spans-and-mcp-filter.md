# Task — `gravity` : `active_spans` multi-span & propagation `workspace`/`repo` MCP

- **Task ID :** `TASK-UX-34`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Backend Auto-Record, Spans & Filtres`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Préparer la couche données et MCP côté `gravity` : exposer les intervalles actifs discontinus (`active_spans`) de chaque agent pour le mini-Gantt multi-span, et propager les nouveaux filtres `workspace` et `repo` sur l'outil `gravity_get_metrics_state`.

## Décisions figées
- Décision 1 : Ajouter `compact_active_spans(intervals, *, origin_s, max_spans=24)` dans `plugin/dashboard/providers/live_phases.py` (afin de maintenir `live_provider.py` strictement `< 800 L`), retournant au plus `24` paires `[round(start_s, 1), round(end_s, 1)]` relatives au début de session.
- Décision 2 : `live_provider.py` émet `"active_spans"` sur chaque entrée agent retournée par `get_live_session_state`.
- Décision 3 : `plugin/dashboard/api.py::get_metrics_state`, `plugin/mcp/server.py::_handle_get_metrics_state` et `plugin/mcp/tools_schema.py` propagent les paramètres optionnels `workspace` et `repo` sans modifier la liste des 11 noms d'outils (`EXPECTED_MCP_TOOLS`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_phases.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/mcp/tools_schema.py` *(code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/validate.py`, `plugin/mcp/widget_html.py`, `plugin/mcp/ui/*` (Vagues 2 et 3).

## Ancres exactes
- `plugin/dashboard/providers/live_phases.py (~L640-L665)` — *ajouter `compact_active_spans(intervals, *, origin_s, max_spans=24)` avec fusion des plus petits écarts si `> 24` segments*
- `plugin/dashboard/providers/live_provider.py::_build_agent_entry (~L293-L320)` & `get_live_session_state (~L570-L795)` — *émettre `active_spans` sur chaque agent en restant strictement `< 800 L`*
- `plugin/dashboard/api.py::get_metrics_state (~L67-L100)` — *accepter `workspace: str = ""` et `repo: str = ""` et les passer dans `params`*
- `plugin/mcp/server.py::_handle_get_metrics_state (~L330-L355)` — *propager `workspace` et `repo` vers `api.get_metrics_state`*
- `plugin/mcp/tools_schema.py (~L135-L160)` — *ajouter propriétés optionnelles `workspace` et `repo` dans `inputSchema` de `gravity_get_metrics_state`*
- `tests/test_live_phases.py` — *tests unitaires `compact_active_spans` (tri, clamp à 0, fusion au-delà de 24 segments) et exposition `active_spans` dans `live_provider`*
- `tests/test_mcp_server.py` — *tests schéma et propagation `workspace`/`repo` sur `gravity_get_metrics_state`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, chaque `.py < 800 L` (`live_provider.py` est à `796 L` : rester strictement `< 800 L`), UTF-8 sans BOM, LF, `"python3"`, `_shared/` intact (`SPI-4`), `EXPECTED_MCP_TOOLS` intact (`11` outils).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `active_spans` exposé par agent via `compact_active_spans` (`<= 24` segments) et `live_provider.py < 800 L` (`AC-3`).
- [ ] `workspace` et `repo` déclarés dans `tools_schema.py` et propagés de `server.py` vers `api.get_metrics_state` (`AC-2`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes final de `live_provider.py` (`< 800 L`), résumé des tests ajoutés/passés et résultat exact des vérifications.
