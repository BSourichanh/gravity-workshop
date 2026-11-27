# Task — `gravity` : Refonte UI/UX Cockpit (`< 150 KiB`, stepper 4 phases, hiérarchie & modèle, 4 axes tokens, diff audits)

- **Task ID :** `TASK-UX-06`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `3`
- **Nom de vague :** `Refonte UI/UX Dashboard MCP App`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w2-metrics-auto-close-and-analytics`, `2026-11-27-w2-gravity-live-phases`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Intégrer la refonte UI/UX inspirée Linear/Vercel/Langfuse dans la MCP App `gravity` : stepper interactif des 4 phases en `Session Live` (filtrant l'arbre d'agents en préservant les ancêtres), hiérarchie récursive adaptative (cartes imbriquées dans `.tree-children` reliées par rails CSS continus courbes `.tree-branch`, sans glyphes ASCII ni suffixes `·N1/N2`, pliage avec compteur `+N`) et badge **modèle utilisé** visible directement sur chaque ligne d'agent, mise en avant des **tokens et tokens moyens** dans les KPIs, sélecteur **4 axes** (`Par type d'agent`, `Par phase`, `Par type de session`, `Par modèle`) et **Comparateur d'Audits A vs B** côte à côte (incluant mix modèles) dans `Historique / Métriques`, tout en factorisant/compactant les styles et scripts pour rester strictement **sous `150 KiB` (`153 600` octets)** et sans aucune violation CSP (`0` `innerHTML`, `0` URL `http://`/`https://`).

## Décisions figées
- Pur DOM uniquement (`el`, `svgEl`, `clearNode`) ; zéro `innerHTML`, zéro `http://`/`https://`, zéro `window.confirm`/`alert`/`prompt`.
- Ajouter le stepper 4 phases cliquable + badge session unifiée / auto-clôture dans `live_views_js.py`, avec filtrage par phase/recherche `/` qui **préserve les ancêtres** (atténués s'ils ne matchent pas directement) et barre d'actions Tout déplier/replier.
- Refondre `charts_js.py::renderAgentTree` en DOM récursif imbriqué (`.tree-children` / `.tree-branch` avec rails CSS continus courbes, cartes indentées qui s'adaptent à la profondeur, 0 glyphe ASCII `├─`/`└─` ni suffixe `·N1/N2`), afficher le **modèle utilisé** (badge court lisible + nom complet en `title`) dans l'en-tête de chaque agent (Live & détail Historique) et un compteur `+N` lorsque des sous-arbres sont repliés.
- Refondre `metrics_views_js.py` en mettant les tokens et moyennes en priorité : carte sélecteur **4 axes** (`agent_type`, `phase`, `session_mode`, `model`) + modèle principal sur les sessions + comparateur d'audits A vs B côte à côte (avec comparaison `primary_models`) + compactage des redondances pour libérer de la marge sous `153 600` octets.
- Améliorer `styles.py` (densité Linear, bordures fines `1px`, `tabular-nums`, stepper, rails CSS continus courbes `.tree-children`/`.tree-branch`, différenciation subtile par profondeur, badge modèle, barres comparatives) et `app_js.py` (raccourci clavier `/` vers la recherche et persistance de l'axe/phase sélectionné).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `mcp/widget_html.py`, `mcp/server.py`, `scripts/validate.py` (`MCP_HTML_MAX_BYTES` reste `150 * 1024`).

## Ancres exactes
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L5-L126)` — *styles stepper 4 phases, rails CSS continus `.tree-children`/`.tree-branch`, badge modèle, `tabular-nums`, barres comparatives audits & compaction CSS*
- `plugin/mcp/ui/charts_js.py::renderMetricKpiCard (~L85-L91)` — *helpers compacts `tabular-nums` et barre comparative A/B réutilisable*
- `plugin/mcp/ui/charts_js.py::renderAgentTree (~L130-L160)` — *DOM récursif imbriqué adaptatif (`.tree-children`/`.tree-branch`, 0 glyphe ASCII), badge modèle utilisé (`resolveAgentModel`), compteur `+N` replié et préservation des ancêtres sous filtre*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L119-L165)` — *stepper 4 phases cliquable, filtre arbre d'agents avec ancêtres conservés, KPIs tokens/moyenne*
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsOverview (~L99-L154)` — *KPIs tokens/moyennes + tableau 4 axes (`agent`, `phase`, `mode`, `model`)*
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsAudits (~L564-L599)` — *comparateur d'audits A vs B côte à côte sur `linked_metrics` (`primary_models`) + compaction JS*
- `plugin/mcp/ui/app_js.py::renderActiveView (~L210-L223)` — *état UI `livePhaseFilter`, `metricsAxis`, `auditCompareA/B` et raccourci `/` recherche*
- `tests/test_ui_live_and_charts.py` — *assertions budget `< 153 600` o, `0` `innerHTML`, stepper 4 phases, badge modèle & imbrication `.tree-children`/`.tree-branch` dans `renderAgentTree`, 4 axes & comparateur audits*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- `len(render_dashboard_html().encode("utf-8")) < 153_600` (`150 KiB` strict).
- Zéro occurrence dans le HTML rendu de `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt`.
- Thème clair/sombre SEP-1865 intact (`--g-*` vars uniquement).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `render_dashboard_html()` reste strictement `< 153 600` octets et sans aucune chaîne interdite CSP.
- [ ] `Session Live` affiche et filtre par les 4 phases (ancêtres conservés), montre l'imbrication récursive adaptative (`.tree-children`/`.tree-branch`, compteur `+N` replié) et le modèle sur chaque agent ; `Métriques` affiche les 4 axes (`agent`, `phase`, `mode`, `model`) et le comparateur d'audits A vs B.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
