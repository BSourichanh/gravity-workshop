# Task — `gravity` : Shell, Design System, Responsive `760px` & Refonte `Session`

- **Task ID :** `TASK-UX-24`
- **Spec ID :** `SPEC-UX-09`
- **Spec source :** `specs/2026-12-02-dashboard-ergonomics-and-visual-hierarchy.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle UI, Design System & Cockpit Session`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Poser le nouveau langage visuel ergonomique du Dashboard MCP Gravity (pour `aux_pane` étroit et `global` pleine page) et désencombrer la vue par défaut `Session` : topbar épurée avec badges de signal discrets, échelle typographique et surfaces hiérarchisées (fin du *box-in-box*), vrais sous-onglets segmentés distincts des boutons `.btn`, seuil responsive unifié `760 px`, fusion des en-têtes `Session` + 4 KPIs + stepper 4 phases en 1 ligne + inspecteur agent en slide-over en mode compact + fix du bug `[object Object]`.

## Décisions figées
- **Format dual (`aux_pane` + `global`) :** seuil responsive unique **`760 px`** synchronisé entre `app_js.py::updateLayoutMode` (`w < 760 ? "compact" : "wide"`) et `styles.py` (`@container app (min-width:760px)`), supprimant la zone morte `680–859 px`.
- **Topbar & badges :** retirer le chemin `~/.gemini/gravity · N mod.` de `.brand-sub` ; ajouter des badges discrets sur onglets via `.tab-badge` / `.tab-dot` (`pending > 0` sur `Historique`, erreurs live sur `Session`, pastille santé sur `Système`) — **ne jamais réintroduire `.tab-count`** (`dead_css`) ; stabiliser la largeur du bouton `Rafraîchir` (`min-width`) ; ajouter un indicateur visuel de débordement sur `.nav-main`.
- **Hiérarchie visuelle :** échelle typographique distincte (`11 px` méta, `12.5–13 px` corps, `14–15 px` titres vue/section, `18–20 px` KPI), aplatir le *box-in-box* (bordures réduites, séparateurs fins `1 px`), distinguer visuellement `.subtabs` / `.axis-tabs` (contrôle segmenté ou onglets soulignés) des `.btn` d'action ; ne plus masquer `.kpi-sub` en compact (grille `2×2` lisible).
- **Vue `Session` :**
  - Fusionner `g-live-toolbar` et l'en-tête `session-bar` en 1 barre claire ; supprimer le bouton redondant `Projets`.
  - Réduire de 6 à **4 KPIs synthétiques** (`Tokens`, `Cache & Contexte`, `Agents`, `Durée`), tous lisibles avec `.kpi-sub` en `2×2` compact.
  - Compacter `Cycle 4 Phases` en **stepper inline 1 ligne** intégré au bloc Workflow (au lieu de 4 grosses cartes + double panneau).
  - Supprimer le doublon `renderWorkspaceBreakdown` dans l'inspecteur (conservé dans l'accordéon `Répartition technique & dépôts`).
  - Clic toggle sur `.tree-row` en mode large (recliquer désélectionne → flux global) ; en mode `compact` (`aux_pane`), cliquer un agent ouvre l'inspecteur dans `#g-slideover`.
  - Corriger le bug `[object Object]` dans `_renderEventFilterBar` (`el("div", "event-filters", null, {role:"group", "aria-label":"Filtrer les événements"})`) et ajouter un CTA cliquable *Ouvrir l'Historique* dans l'état vide.
- **Budget HTML :** assouplir le plafond de test dans `tests/test_ui_live_and_charts.py` de `135000` à **`145000` octets** (toujours strictement `< 150 KiB` = `153 600 B`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/widget_html.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/metrics_views_js.py`, `plugin/mcp/ui/views_js.py`, `plugin/mcp/ui/charts_js.py` *(couverts par `TASK-UX-25` en Vague 2)*, `plugin/dashboard/*`, `plugin/mcp/server.py`, `plugin/_shared/`.

## Ancres exactes
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L5-L144)` — *tokens thème (`~L6-L7`), topbar/tabs + `.tab-badge`/`.tab-dot` + largeur stable `Rafraîchir` (`~L16-L30`), sous-onglets segmentés, hiérarchie typo & surfaces aplaties, KPIs `2×2` sans `display:none` sur `.kpi-sub` (`~L52-L58`), stepper 1-ligne & `.tbl-responsive` compact, `@container app (min-width:760px)` (`~L136-L142`)*
- `plugin/mcp/ui/app_js.py::updateLayoutMode (~L36-L41)` — *seuil unique `760px` (`w < 760 ? "compact" : "wide"`)*
- `plugin/mcp/ui/app_js.py::loadMetricsState (~L155-L157)` — *rafraîchir les badges d'en-tête (`renderHeader()` ou MAJ légère) après chargement `metrics`/`live`/`architect`*
- `plugin/mcp/ui/app_js.py::renderHeader (~L250-L274)` — *retirer chemin filesystem de `.brand-sub`, afficher badges discrets `pending` (`Historique`), erreurs (`Session`), pastille santé (`Système`)*
- `plugin/mcp/ui/app_js.py::renderSlideOver (~L279-L294)` & `CLICK_HANDLERS (~L322-L364)` — *mode slide-over pour l'inspecteur agent `Session` en mode `compact`, clic toggle agent, CTA `open-history` en état vide, debounce générique pour `data-global-search="1"`*
- `plugin/mcp/ui/live_views_js.py::_renderPhaseStepper (~L21-L45)` — *stepper 4 phases compact 1 ligne*
- `plugin/mcp/ui/live_views_js.py::_renderLiveToolbar (~L99-L115)` & `_renderLiveWorkflowBlock (~L116-L152)` — *fusion toolbar + header session, suppression bouton `Projets`, intégration stepper/workflow*
- `plugin/mcp/ui/live_views_js.py::_renderEventFilterBar (~L157-L165)` — *fix `[object Object]` (`null` en 3e arg de `el()`)*
- `plugin/mcp/ui/live_views_js.py::_renderLiveInspector (~L178-L206)` & `renderLiveView (~L207-L284)` — *4 KPIs synthétiques, suppression doublon `renderWorkspaceBreakdown`, support rendu inspecteur en slide-over compact, état vide avec CTA*
- `plugin/mcp/widget_html.py::render_dashboard_html (~L584-L623)` & `_JS_TESTED_SYMBOLS (~L42-L50)` — *alignement docstring `<= 145 000 B` (`< 150 KiB`) et maintien intact des 24 symboles testés*
- `tests/test_ui_live_and_charts.py::test_html_budget_and_security_invariants (~L803-L836)` & `_ASSERTIONS_JS (~L114-L788)` — *plafond `145000`, mise à jour assertions CSS/DOM Shell & `Session`, non-régression `[object Object]`, badges onglets, 4 KPIs, slide-over compact, toggle agent*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, UTF-8 sans BOM, LF, zéro dépendance front externe.
- Sécurité statique stricte : `0` `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `eval(`, `new Function`, `http://`, `https://`, `window.confirm/alert/prompt`, `on*=`.
- Contraste WCAG AA (`>= 4.5:1`, `#94a3b8` dark / `#5f6368` light), `@media (prefers-reduced-motion: reduce)`, support thèmes clair & sombre via `--color-*`.
- Plafonds lignes respectés (`live_views_js.py < 600`, `charts_js.py < 600`, `metrics_views_js.py < 800`, `views_js.py < 800`, `0` fichier `plugin/` `> 800 L`), HTML final `<= 145 000 B` (`< 153 600 B`), 24 `_JS_TESTED_SYMBOLS` intacts, `.tab-count` absent (`dead_css`).
- Ne pas exécuter `git commit`/`git push` depuis le worktree (réservé au chef d'orchestre en Phase 4).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Topbar sans chemin filesystem, badges discrets fonctionnels sur `Session` / `Historique` / `Système` rafraîchis sur tous les canaux, largeur stable sur `Rafraîchir`, sous-onglets segmentés distincts des `.btn`, échelle typo et surfaces aplaties.
- [ ] Seuil responsive unique `760 px` synchronisé JS/CSS, `.kpi-sub` visible en compact `2×2`.
- [ ] Vue `Session` fusionnée (4 KPIs, stepper 4 phases 1 ligne intégré workflow, zéro doublon `renderWorkspaceBreakdown`, zéro bouton redondant `Projets`, bug `[object Object]` corrigé, toggle agent en large, slide-over inspecteur en compact, CTA état vide).
- [ ] HTML généré `<= 145 000 B` (`< 153 600 B`), `node --check` RC=0, `tests/test_ui_live_and_charts.py` mis à jour et 100 % PASS.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets du HTML généré (`render_dashboard_html()`), résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
