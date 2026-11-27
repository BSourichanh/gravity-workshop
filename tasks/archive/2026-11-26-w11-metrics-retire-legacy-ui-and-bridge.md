# Task — `gravity-metrics` : Retrait serveur MCP legacy lot 2 (`ui/*`, `mcp_config.json`) & `bridge_links.py`

- **Task ID :** `TASK-MET-03c`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `ba976f8`)*
- **Vague :** `11`
- **Nom de vague :** `M5 Metrics — Retire Legacy UI & Bridge`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w10-metrics-retire-legacy-mcp-core`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Achever la suppression des reliquats hérités de `main` dans `gravity-metrics` : retirer les 3 derniers fichiers UI (`plugin/mcp/ui/{charts,markdown_view,styles}.py`), `plugin/mcp_config.json` et `plugin/metrics/bridge_links.py` (`575` L), nettoyer les derniers tests obsolètes liés à `bridge_links`, et vérifier `validate.py --strict` + `100 %` de la suite unitaire.

## Décisions figées
- Décision 1 : Plus aucun fichier sous `plugin/mcp/`, ni `plugin/mcp_config.json`, ni `plugin/metrics/bridge_links.py`.
- Décision 2 : Vérifier `plugin/scripts/validate.py --strict` et l'ensemble des tests `gravity-metrics` à l'issue du retrait.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/charts.py` *(code supprimé, 1/5)*
  - `plugin/mcp/ui/markdown_view.py` *(code supprimé, 2/5)*
  - `plugin/mcp/ui/styles.py` *(code supprimé, 3/5)*
  - `plugin/mcp_config.json` *(code/config JSON supprimé, 4/5)*
  - `plugin/metrics/bridge_links.py` *(code supprimé, 5/5)*
  - `tests/test_metrics.py`, `tests/test_bridge_v030.py`, `tests/test_workflow_and_pending_v042.py` *(tests nettoyés de `bridge_links` / `mcp`, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** fichiers de `gravity`, `gravity-workflow`, `gravity-architect`, `gravity-workshop` ; suppression `plugin/hooks/hook_runtime.py` (`TASK-MET-03d`).

## Ancres exactes
- `plugin/mcp/ui/charts.py::CHARTS_JS (~L4-L218)` — *suppression finale du module UI hérité de `main`*
- `plugin/mcp/ui/markdown_view.py::MARKDOWN_VIEW_JS (~L4-L221)` — *suppression finale du module UI hérité de `main`*
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L4-L825)` — *suppression finale du module CSS hérité de `main`*
- `plugin/mcp_config.json::mcpServers (~L1-L15)` — *suppression du manifeste MCP autonome*
- `plugin/metrics/bridge_links.py::discover_bridge_links (~L1-L575)` — *suppression du module legacy `bridge_links.py`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 750` L sur tous les modules `plugin/*.py`, `validate.py --strict` vert.

## Critères d'acceptation & Vérifications obligatoires
- [x] `plugin/mcp/`, `plugin/mcp_config.json` et `plugin/metrics/bridge_links.py` totalement supprimés.
- [x] `100 %` des tests `gravity-metrics` et `validate.py --strict` passent avec 0 référence `gravity-studio`/`bridge_links` (hors alias historique `*-studio` documenté dans `workspace_resolver.py`).
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir confirmation de suppression complète, résultat `unittest` 100 % + `validate --strict` et confirmation `CHANGELOG.md`.
