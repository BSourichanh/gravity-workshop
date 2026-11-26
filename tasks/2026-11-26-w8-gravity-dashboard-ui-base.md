# Task — `gravity` : UI pure-DOM socle (`widget_html`, `styles`, `views_js`, `app_js`) & retrait `architect_provider`

- **Task ID :** `TASK-CORE-02a`
- **Spec ID :** `SPEC-CORE-01`
- **Spec source :** `specs/2026-11-26-spec-core-01-dashboard-spi-and-ui.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `8`
- **Nom de vague :** `M4 Gravity — Dashboard UI Base`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w7-gravity-dashboard-live-and-mcp`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Mettre à jour la base UI HTML5 pure-DOM (`mcp/widget_html.py`, `mcp/ui/styles.py`, `mcp/ui/views_js.py`, `mcp/ui/app_js.py`) depuis les améliorations modulaires de `dev` en garantissant `0` `innerHTML`, `0` URL externe, `< 150` KiB, `"0/8"` -> `"0/0"`, et suppression de toute référence active `gravity-studio`/`gravity-bridge`, tout en supprimant le legacy `architect_provider.py`.

## Décisions figées
- Décision 1 : Construction DOM 100 % pure (`document.createElement` / `textContent`), zéro `innerHTML`.
- Décision 2 : Aucune mention active `gravity-studio` ou `gravity-bridge` dans le rendu UI.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/widget_html.py` *(code, 1/5)*
  - `plugin/mcp/ui/styles.py` *(code, 2/5)*
  - `plugin/mcp/ui/views_js.py` *(code, 3/5)*
  - `plugin/mcp/ui/app_js.py` *(code, 4/5)*
  - `plugin/dashboard/providers/architect_provider.py` *(code supprimé, 5/5)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `ui/__init__.py`, `charts_js.py`, `live_views_js.py`, `metrics_views_js.py`, retrait `metrics_provider.py` (`TASK-CORE-02b`).

## Ancres exactes
- `plugin/mcp/widget_html.py::render_dashboard_html (~L8-L42)` — *assembler les bundles modulaires JS/CSS `< 150` KiB (réf. `[dev] ~L10-L44`)*
- `plugin/mcp/ui/styles.py::DASHBOARD_CSS (~L1-L420)` — *aligner le design system compact sur `[dev] ~L1-L126`*
- `plugin/mcp/ui/views_js.py::VIEWS_JS (~L1-L650)` — *réduire sous `< 800` L depuis `[dev] ~L1-L527`, remplacer `"0/8"` (`~L232`) par `"0/0"` et nettoyer `gravity-studio`*
- `plugin/mcp/ui/app_js.py::APP_JS (~L1-L450)` — *aligner l'orchestrateur UI sur `[dev] ~L1-L289` sans `gravity-studio`/`bridge`*
- `plugin/dashboard/providers/architect_provider.py::get_architect_state (~L1-L569)` — *suppression du provider couplé legacy (remplacé par `SPI-1`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, bundle HTML `< 150` KiB, `0` `innerHTML`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `views_js.py` et `app_js.py` `< 600` L chacun ; `architect_provider.py` supprimé.
- [ ] `0` `innerHTML`, `0` `"0/8"`, `0` `gravity-studio`/`gravity-bridge` dans l'UI.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_mcp_server.py
  ```

## Retour attendu pour l'atelier
Fournir taille bundle HTML généré, fichiers modifiés/supprimés, résultat tests et confirmation `CHANGELOG.md`.
