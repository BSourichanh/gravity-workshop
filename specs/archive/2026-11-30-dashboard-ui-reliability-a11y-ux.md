# Fiabilisation, budget HTML, accessibilité & UX du Dashboard Gravity

- **Spec ID :** `SPEC-UX-04`
- **Date :** 2026-11-30
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`
- **Projets impactés :** `gravity`
- **Tasks :** [`2026-11-30-w2-gravity-ui-stability-budget-and-a11y.md`](../tasks/2026-11-30-w2-gravity-ui-stability-budget-and-a11y.md) · [`2026-11-30-w3-gravity-ui-views-and-validator.md`](../tasks/2026-11-30-w3-gravity-ui-views-and-validator.md)

---

## 1. Problème & Critères de succès

L'UI MCP du dashboard Gravity (`plugin/mcp/widget_html.py` + `plugin/mcp/ui/*`) présente un **bug P0 en navigateur réel**, un plafond critique de taille HTML (**151 615 / 153 600 o**, soit `98,71 %`, `1 985 o` restants), plusieurs failles de robustesse/sécurité JS et des lacunes d'accessibilité et d'ergonomie.

- **`AC-1` (Déblocage budget HTML, P0 navigateur, fiabilité & sécurité statique) :**
  - `render_dashboard_html()` intègre une minification CSS/JS 100 % stdlib dans `widget_html.py` + factorisation des helpers JS dupliqués + suppression du CSS/JS mort afin d'abaisser le HTML rendu à **`<= 135 000` octets** (`>= 18 KiB` de marge sous `153 600 B`).
  - Correction P0 dans `live_views_js.py:193` (`Array.from(container.children)` au lieu de `Array.isArray(container.children)`) et durcissement du mock Node dans `tests/test_ui_live_and_charts.py` (`Array.isArray(node.children) === false`).
  - Correction dans `app_js.py` : validation `ev.source` sur `postMessage`, `CSS.escape()` + `try/catch` dans `restoreFocusAndScroll`, prise en charge `res.isError` avec bouton réessayer dans `loadChannelState`, timeout RPC pour débloquer `state.inflight`, reset `auditData = null` dans `openAuditReader`, cleanup des timers & `ResizeObserver` sur `ui/resource-teardown`, un seul dispatch global `click`/`keydown`, et préservation focus/scroll sur le fast-path Live.
  - Correction `live_views_js.py:35-39` (phases 0-token affichant `"0%"` sans barre colorée `"3%"`) et `views_js.py:48` (`doc.warnings` affiché même si `ov.warnings` est `[]`).
  - `plugin/scripts/validate.py` étend le scan statique HTML (`outerHTML`, `insertAdjacentHTML`, `document.write`, `eval(`, `new Function`, `javascript:`, `on*=`), ajoute `"export"`/`"import"` à `SKILL_REQUIRED_SUBCOMMANDS`, et vérifie `visibility: ["app"]` sur tous les outils internes (`gravity_metrics_action`, `gravity_read_audit`, `gravity_get_*`).
- **`AC-2` (Accessibilité WCAG AA & ergonomie transverse) :**
  - Contraste `--g-fg-dim` porté à `>= 4.5:1` (`#94a3b8` en thème sombre, `#5f6368` en thème clair), support `@media (prefers-reduced-motion: reduce)`, et écoute dynamique `prefers-color-scheme`.
  - Toasts flottants en bas à droite (`position: fixed`, `role="status"`, `aria-live="polite"`) supprimant tout décalage de mise en page (CLS).
  - Slide-over modale accessible : `aria-labelledby`, focus initial, piège de focus `Tab`/`Shift+Tab`, restauration du focus sur le déclencheur à la fermeture.
  - Navigation clavier complète : `Enter`/`Space` sur `.tree-row` sans imbriquer un `<button>` dans `role="button"`, `role="tablist"` unifié avec navigation flèches `ArrowLeft`/`ArrowRight`/`Home`/`End`, `aria-label` sur champs de recherche/édition, et indicateur `busy`/chargement sur `Rafraîchir` et sélecteurs.
- **`AC-3` (Améliorations UX des 4 vues) :**
  - **Live (`Session`) :** horodatage `HH:MM:SS` sur les événements + filtres par type (`Tous`/`Outils`/`Board`/`Erreurs`), badges `.tree-row` allégés, bandeau statut Workflow visible même lorsque `stage === "idle"`, et badge `Archive RO` clair hors session active.
  - **Metrics (`Historique`) :** inspecteur `#g-session-inspector` sticky/visible avant l'arbre dans le slide-over, consommation réelle de `by_workspace` et des KPIs de pression contexte (zéro `llm_calls * 1000`), sparkline KPI #2 distinct (`llm_calls`), comparateur A/B coloré, CTA `"Réinitialiser les filtres"`, et lecteur d'audit Markdown pure-DOM (titres, listes, blocs code sans `innerHTML`).
  - **Architect (`Projets`) & Overview (`Système`) :** filtre rapide + barres d'avancement par vague + jauge budget `ECOSYSTEM.md` dans `views_js.py` ; affichage des erreurs `m.errors` inline sur modules invalides, formatage lisible de `info.ui`, et clic module routé proprement.

## 2. Capacités existantes vérifiées
- Le moteur DOM pur sans dépendance externe (`plugin/mcp/ui/*.py`), le contrôleur RPC (`app_js.py`), la suite `node --check` + tests DOM Node (`tests/test_ui_live_and_charts.py`) et `validate.py` existent déjà.
- Aucun framework front-end tiers n'est autorisé ; tout reste 100 % HTML5/CSS3/ES6 pur DOM sous `150 KiB`.

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Minifieur stdlib + dédoublonnage en 2 vagues (`W2` socle/a11y, `W3` vues/validateur)** | Regagne `>= 18 KiB` dès `W2`, garde les `.py` lisibles, zéro collision et respecte `<= 5` fichiers/task | Requiert mise à jour de 4 assertions CSS mortes dans `test_ui_live_and_charts.py` | **Retenue** |
| **B — Ajouter les améliorations sans minifier ni dédoubler** | Zéro refacto | Impossible : dépasse immédiatement le plafond `153 600 B` (seulement `1 985 B` libres) | Rejetée |

## 4. Architecture retenue
- **Vague 2 (`TASK-UX-13`, dépend de `TASK-AUD-01`) :** libère le budget dans `widget_html.py`, pose les helpers partagés dans `charts_js.py`, corrige les bugs P0/P1 dans `app_js.py` & `live_views_js.py`, et applique les correctifs contraste/a11y/toasts dans `styles.py` + améliorations Live.
- **Vague 3 (`TASK-UX-14`, dépend de `TASK-UX-13` et `TASK-AUD-02`) :** consomme `by_workspace` et les KPIs de pression contexte livrés par `TASK-AUD-02` dans `metrics_views_js.py`, enrichit `views_js.py` (`Architect` + `Overview`), et durcit `validate.py`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) et [`docs/architecture/module-registry-and-ui.md`](../docs/architecture/module-registry-and-ui.md).
- Invariants : `0` `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`eval`/`new Function`/`http://`/`https://`, HTML rendu `<= 135 000 B` (`< 153 600 B`), `node --check` RC=0, Python 3.10+ stdlib, UTF-8/LF.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-13` | `2` | `gravity` | [`2026-11-30-w2-gravity-ui-stability-budget-and-a11y.md`](../tasks/2026-11-30-w2-gravity-ui-stability-budget-and-a11y.md) | Budget HTML (`<= 135 KiB`), fix P0 `HTMLCollection`, fiabilité RPC/focus, WCAG AA & UX Live |
| `TASK-UX-14` | `3` | `gravity` | [`2026-11-30-w3-gravity-ui-views-and-validator.md`](../tasks/2026-11-30-w3-gravity-ui-views-and-validator.md) | UX Metrics (`by_workspace`, inspecteur sticky, A/B, lecteur MD), UX Projets/Système & `validate.py` |
