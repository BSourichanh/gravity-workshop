# Task — `gravity` : Vues UI modulaires (`charts`, `live`, `metrics` < 800 L) & retrait `metrics_provider`

- **Task ID :** `TASK-CORE-02b`
- **Spec ID :** `SPEC-CORE-01`
- **Spec source :** `specs/2026-11-26-spec-core-01-dashboard-spi-and-ui.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `9`
- **Nom de vague :** `M4 Gravity — Dashboard UI Views`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w8-gravity-dashboard-ui-base`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Porter et adapter les sous-modules UI modulaires de `dev` (`mcp/ui/__init__.py`, `charts_js.py`, `live_views_js.py`, `metrics_views_js.py` en ciblant `< 800` L), avec rendu de la progression structurée `live_progress`, zéro `innerHTML`, zéro référence active `gravity-studio`, et supprimer le fournisseur couplé legacy `metrics_provider.py`.

## Décisions figées
- Décision 1 : Scinder ou alléger `metrics_views_js.py` (`866` L sur `dev`) pour viser `< 800` L tout en conservant l'intégralité des onglets/graphes pure-DOM.
- Décision 2 : Aucune référence active à `gravity-studio` ou anciens mocks `"0/8"`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/__init__.py` *(code, 1/5)*
  - `plugin/mcp/ui/charts_js.py` *(code, 2/5)*
  - `plugin/mcp/ui/live_views_js.py` *(code, 3/5)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code, 4/5)*
  - `plugin/dashboard/providers/metrics_provider.py` *(code supprimé, 5/5)*
  - `tests/test_ui_live_and_charts.py`, `tests/test_metrics_provider_pending.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** retrait final de `workflow_provider.py` (`TASK-CORE-04`).

## Ancres exactes
- `plugin/mcp/ui/__init__.py::build_ui_bundle (~L1-L25)` — *exporter `CHARTS_JS`, `LIVE_VIEWS_JS`, `METRICS_VIEWS_JS`, `VIEWS_JS`, `APP_JS`, `DASHBOARD_CSS`*
- `plugin/mcp/ui/charts_js.py::CHARTS_JS (~L1-L161)` — *new file sur `refonte/socle` : portage `[dev] ~L1-L161` (SVG pure-DOM)*
- `plugin/mcp/ui/live_views_js.py::LIVE_VIEWS_JS (~L1-L180)` — *new file sur `refonte/socle` : portage `[dev] ~L1-L145` + progression structurée `live_progress`*
- `plugin/mcp/ui/metrics_views_js.py::METRICS_VIEWS_JS (~L1-L780)` — *new file sur `refonte/socle` : portage `[dev] ~L1-L866` allégé `< 800` L sans `gravity-studio`*
- `plugin/dashboard/providers/metrics_provider.py::get_metrics_state (~L1-L755)` — *suppression du provider couplé legacy (remplacé par `SPI-1`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 800` L cible, `0` `innerHTML`, `< 150` KiB total HTML.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `metrics_provider.py` supprimé ; tous les modules UI pure-DOM testés et `< 150` KiB cumulés.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_ui_live_and_charts.py tests/test_mcp_server.py
  ```

## Retour attendu pour l'atelier
Fournir lignes par module UI, résultats tests `test_ui_live_and_charts.py` et confirmation `CHANGELOG.md`.
