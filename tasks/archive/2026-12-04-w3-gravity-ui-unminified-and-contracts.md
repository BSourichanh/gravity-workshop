# Task — `gravity` : Suppression minifieur `widget_html.py` & contrats UI

- **Task ID :** `TASK-AUD-12`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `3`
- **Nom de vague :** `HTML Dashboard Brut & Contrats UI`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w2-gravity-live-cache-and-mcp-bootstrap`, `2026-12-04-w1-metrics-perf-contracts-and-confinement`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Supprimer complètement le minifieur JS/CSS maison de `widget_html.py` (servir le HTML/CSS/JS brut ~194 Ko sur un plafond 512 Ko, `CODE-04-12`) pour éliminer toute divergence entre tests et production, corriger l'affichage `0,0 %` Cache % par dépôt (`CODE-04-4`), fiabiliser la purge `workspace` côté UI (`CODE-04-5`), supprimer les listeners `document` dupliqués dans `metrics_views_js.py` (`CODE-04-12`) et éviter le 2e RPC inutile au bootstrap quand `initial_workspace` est connu (`CODE-04-5`).

## Décisions figées
- Décision 1 : Dans `widget_html.py`, supprimer totalement `_minify_css`, `_minify_js`, `_shorten_css_vars`, les tables de tokens/identifiants et les alias `_D`/`_O`/`_a`/`_fe` ; `render_dashboard_html()` assemble directement `WIDGET_CSS` et `_JS_FRAGMENT_NAMES` avec `APP_VERSION` sous `"use strict";`.
- Décision 2 : Dans `metrics_views_js.py`, lire `p.cache_hit_rate_pct ?? p.avg_cache_hit_rate_pct` dans `_renderAxisAnalytics`, émettre `data-workspace={curWs}` sur le bouton `confirm-metrics-purge`, et supprimer les listeners `document` (`click`/`keydown`) + `_clearMetricsSlideState` qui dupliquent `app_js.py`.
- Décision 3 : Dans `app_js.py`, lire `btn.dataset.workspace || state.metricsWorkspace` lors de la confirmation de purge ; dans `hydrateInitialPayload`, si `initial_workspace` / `filters.workspace` est déjà renseigné (ou `initial_repo`), l'hydrater directement sans relancer `gravity_get_metrics_state`, tout en conservant le rechargement vers `default_workspace` quand `filters.workspace === ""` et `initial_workspace === ""`.
- Décision 4 : Mettre à jour `tests/test_ui_live_and_charts.py` et `tests/test_mcp_server.py` pour vérifier le HTML brut `< 512 * 1024`, `node --check`, l'absence d'alias/minifieur et les nouveaux comportements UI.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/widget_html.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/mcp/server.py`, `plugin/mcp/tools_schema.py` *(traités en `W2`)*.

## Ancres exactes
- `plugin/mcp/widget_html.py::render_dashboard_html (~L1-L692)` — *supprimer le minifieur CSS/JS et servir CSS/JS bruts sous 512 Ko*
- `plugin/mcp/ui/metrics_views_js.py (~L127, ~L354-L358, ~L586-L591)` — *fallback `avg_cache_hit_rate_pct`, `data-workspace` sur purge, suppression listeners `document` dupliqués*
- `plugin/mcp/ui/app_js.py (~L127-L130, ~L268, ~L445)` — *`dataset.workspace` sur purge et gestion `initial_workspace`/`initial_repo` dans `hydrateInitialPayload`*
- `tests/test_ui_live_and_charts.py` — *tester Cache % `avg_cache_hit_rate_pct`, `data-workspace` purge, bootstrap `initial_workspace` et HTML brut `node --check`*
- `tests/test_mcp_server.py` — *vérifier taille HTML brut `< 512 * 1024`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 0 `innerHTML`/`outerHTML`/`eval(`/URL externe, HTML brut `< 512 * 1024`, `node --check` RC=0, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `render_dashboard_html()` sert le HTML/CSS/JS brut (`< 512 Ko`) et passe `node --check` sans minifieur.
- [ ] Cache % par dépôt, purge `data-workspace` et bootstrap `initial_workspace` passent en tests DOM Node.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
