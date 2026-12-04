# Task — `gravity` : Budget HTML (`<= 135 KiB`), fix P0 navigateur, fiabilité, WCAG AA & UX Live

- **Task ID :** `TASK-UX-13`
- **Spec ID :** `SPEC-UX-04`
- **Spec source :** `specs/2026-11-30-dashboard-ui-reliability-a11y-ux.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `2`
- **Nom de vague :** `Socle UI, Budget HTML, A11y & Live`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-30-w1-gravity-dashboard-backend-perf-and-p0`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Le HTML rendu par `render_dashboard_html()` atteint `151 615 / 153 600 o` (`98,71 %`), `live_views_js.py:193` contient un bug P0 (`Array.isArray(container.children)` toujours `false` en navigateur réel, masqué par le mock Node `children: []`), `app_js.py` souffre de failles P1 (`ev.source`, `CSS.escape`, `res.isError`, `pendingRpc` sans timeout, `auditData` stale, double listeners globaux) et le CSS échoue au contraste WCAG AA sur `--g-fg-dim`. Cette tâche débloque le budget HTML (`<= 135 KiB`), corrige le P0/P1, pose les helpers partagés dans `charts_js.py` et améliore la vue Live + l'accessibilité.

## Décisions figées
- Décision 1 : Ajouter une minification CSS/JS 100 % stdlib sûre dans `widget_html.py` (préservant chaînes littérales et regex, zéro dépendance externe) et supprimer le CSS/JS mort afin d'obtenir `render_dashboard_html() <= 135 000 B`.
- Décision 2 : Mettre à jour le mock DOM dans `tests/test_ui_live_and_charts.py` pour exposer une `HTMLCollection` itérable où `Array.isArray(node.children) === false`, et remplacer les 4 assertions sur classes CSS mortes (`L482-488`).
- Décision 3 : Centraliser les helpers réutilisables (`_kvList`, `_wsKind`, `_kpiCard`) dans `charts_js.py` pour éviter la duplication dans `views_js.py` et `metrics_views_js.py` (Vague 3).

## Périmètre (`5` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/mcp/widget_html.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/metrics_views_js.py`, `plugin/mcp/ui/views_js.py`, `plugin/scripts/validate.py`, `plugin/mcp/server.py`.

## Ancres exactes
- `plugin/mcp/widget_html.py::render_dashboard_html (~L1-L54)` — ajouter minifieur CSS/JS stdlib préservant littéraux et vérifier que le HTML reste `<= 135 000 B` sans `innerHTML`/`http://`/`https://`.
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L1-L138)` — relever `--g-fg-dim` (`#94a3b8` dark / `#5f6368` light) pour WCAG AA `>= 4.5:1`, passer `#g-toast-slot` en overlay flottant bottom-right (`0` CLS), ajouter `@media (prefers-reduced-motion: reduce)`, styles badges/timeline/filtre Live et supprimer les sélecteurs morts (`.agent-done-fold`, `.agent-group*`, `.badge-atelier`, `.badge-code`, `.clickable`, `.svg-box`, `.tab-count`, `.split.with-drawer`).
- `plugin/mcp/ui/app_js.py::restoreFocusAndScroll (~L1-L328)` — check `ev.source` sur `postMessage`, `CSS.escape()` + `try/catch`, `res.isError` + bouton réessayer dans `loadChannelState`, timeout `pendingRpc`, reset `auditData = null` dans `openAuditReader`, cleanup timers/`ResizeObserver` sur `ui/resource-teardown`, retrait `state.workflow` et `eventsOpen` morts, un seul dispatch global `click`/`keydown` (garde `Ctrl`/`Cmd`/`Alt`/`isContentEditable` sur `/`), focus trap + `aria-labelledby` + restauration focus slide-over, navigation `tablist`/`tabpanel` clavier + `aria-live="polite"` + état `busy` sur refresh, version dynamique et préservation focus/scroll sur fast-path Live.
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L12-L260)` — fix P0 `Array.from(container.children)` (`L193`), fix phases 0-token affichant `"0%"` sans barre `"3%"` (`L35-L39`), horodatage `HH:MM:SS` + filtres événements (`Tous`/`Outils`/`Board`/`Erreurs`), bandeau statut Workflow visible même lorsque `stage === "idle"`, pill `Archive RO` si archivé, passe unique `buildAgentHierarchy` + `filterAgentHierarchy`.
- `plugin/mcp/ui/charts_js.py::renderAgentTree (~L18-L207)` — support `Enter`/`Space` sur `.tree-row` sans imbriquer `<button>` dans `role="button"`, allégement badges `.tree-row`, exclusion `"unknown"` dans `resolveAgentModel`, fix `fmtRelativeTime("")`, et export helpers partagés (`_kvList`, `_wsKind`).
- `tests/test_ui_live_and_charts.py (~L38, ~L470-L565)` — durcir le mock `children` (`Array.isArray === false`), remplacer les 4 assertions CSS mortes, et couvrir les nouveaux comportements (`HTMLCollection`, `res.isError`, `CSS.escape`, `ev.source`, teardown, clavier `.tree-row`, phases 0-token).
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, ES6 pur DOM (`0` `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`eval`/`new Function`/`http://`/`https://`), `node --check` RC=0, HTML rendu `<= 135 000 B` (`< 153 600 B`), UTF-8/LF.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : HTML rendu `<= 135 000 B`, P0 `HTMLCollection` corrigé + mock durci, `ev.source`/`CSS.escape`/`res.isError`/timeout RPC/teardown/0-token corrigés.
- [ ] `AC-2` : WCAG AA `--g-fg-dim`, toasts flottants `aria-live`, focus trap slide-over, clavier `.tree-row` & `tablist`.
- [ ] `AC-3` (Live) : `HH:MM:SS` + filtres événements, badges `.tree-row` allégés, bandeau Workflow même `idle`, pill `Archive RO`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest tests/test_ui_live_and_charts.py tests/test_mcp_server.py tests/test_validate.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
