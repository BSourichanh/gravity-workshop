# Task — `gravity` : UI Dashboard 100 % Efficacité Token & `Autocompacts`

- **Task ID :** `TASK-UX-11-W3B`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-5`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `3`
- **Nom de vague :** `Provider Cache, CLI & UI Efficacité Token`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w2-gravity-live-fixes`, `2026-12-03-w2-metrics-token-efficiency-engine`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Refondre les vues UI du Dashboard (`live_views_js.py`, `metrics_views_js.py`, `charts_js.py`) pour mettre **100 % l'Efficacité Token et les `Autocompacts` au premier plan** (Live, Métriques, Comparateur), reléguer l'USD exclusivement dans un `<details>` replié du Slide-Over, afficher le bandeau séparé **« Sessions actives »** en tête de Métriques, et respecter strictement le budget bundle HTML `<= 145 000 B`.

## Décisions figées
- Décision 1 : **100 % Efficacité Token au premier plan** : valeur principale = **Rendement productif (`%` nouveaux tokens hors plomberie)**, sous-ligne = **`Tok/mut.` · `Bascules & Spikes > 30k`**. Aucune mention USD en Live, cartes session ni comparateur ; USD conservé uniquement dans un bloc `<details>` replié en bas du Slide-Over.
- Décision 2 : Badge **`Autocompacts : N`** avec seuils **`warn >= 1`** et **`error >= 3`**, accompagné de `/compact : M` (neutre/info) et de la sparkline `context_series` + `% >= 250k` dans `Cache & Contexte`.
- Décision 3 : Afficher le bandeau **« Sessions actives »** séparément en haut de l'onglet Métriques (distinct des KPIs archivés) et les erreurs ventilées `API 503 · Hooks · Outils` en Live ; respecter `len(render_dashboard_html().encode("utf-8")) <= 145_000`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/*` (Vague 2), `plugin/mcp/widget_html.py`, `plugin/mcp/server.py`.

## Ancres exactes
- `plugin/mcp/ui/live_views_js.py::_fillLiveSelect (~L82-L108)` — *rendre la liste dédupliquée proprement sans doublons archivés*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L284-L356)` — *tuile `Cache & Contexte` (`Autocompacts : N` warn/error, `/compact : M`, sparkline `context_series`, `% >= 250k`), tuile `Efficacité Token` (`Rendement productif %`, `Tok/mut.`, `Bascules & Spikes > 30k`, `Racine %`, erreurs `503 / Hooks / Outils`), alerte compaction si `lastCtx >= 250_000` ou `auto_compact_count >= 1`, `0` USD*
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsOverview (~L90-L127)` — *remplacer les KPIs USD principaux par Rendement productif %, `Tok/mut.`, `Bascules & Spikes > 30k` et `Autocompacts` + bandeau séparé `Sessions actives`*
- `plugin/mcp/ui/metrics_views_js.py::_renderComparatorPanel (~L128-L165)` — *comparer `Efficacité %`, `Tok/mut.` et `Autocompacts` au premier plan (`0` USD)*
- `plugin/mcp/ui/metrics_views_js.py::_populateSessionSlideOver (~L166-L291)` — *afficher `Autocompacts` / `/compact` et `Efficacité Token` au premier plan ; reléguer le détail USD dans un `<details>` replié*
- `plugin/mcp/ui/metrics_views_js.py::_renderSessionCard (~L292-L350)` — *carte session centrée efficacité token + badge `Autocompacts` (`0` USD)*
- `plugin/mcp/ui/metrics_views_js.py::_renderPendingBanner (~L351-L390)` — *intégrer l'affichage clair des sessions actives*
- `plugin/mcp/ui/charts_js.py::renderMetricKpiCard (~L113-L119)` — *supporter badge secondaire compact (`warn`/`error`) si nécessaire sous contrainte taille minimale*
- `tests/test_ui_live_and_charts.py (~L160-L1020)` — *ajouter assertions Node/DOM pour `Autocompacts` warn/error, `Efficacité Token`, `0` USD hors `<details>` Slide-Over, bandeau `Sessions actives` et budget `<= 145 000 B`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 0 `innerHTML`, 100 % DOM API (`el`/`svgEl`), `render_dashboard_html() <= 145 000 B`, tout `.py < 800 L`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Live, Métriques et Comparateur affichent 100 % Efficacité Token + `Autocompacts` (`warn >= 1` / `error >= 3`) + `/compact` neutre ; USD uniquement dans `<details>` du Slide-Over (`AC-1`, `AC-2`, `AC-5`).
- [ ] `render_dashboard_html()` strictement `<= 145 000 B` et suite `test_ui_live_and_charts.py` verte (`AC-5`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests DOM/Node ajoutés/passés et résultat exact des vérifications.
