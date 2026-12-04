# Refonte ergonomique & hiérarchie visuelle du Dashboard Gravity

- **Spec ID :** `SPEC-UX-09`
- **Date :** 2026-12-02
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity`
- **Tasks :** [`2026-12-02-w1-gravity-ui-shell-design-system-and-session.md`](../tasks/2026-12-02-w1-gravity-ui-shell-design-system-and-session.md) · [`2026-12-02-w2-gravity-ui-history-projects-and-system.md`](../tasks/2026-12-02-w2-gravity-ui-history-projects-and-system.md)

---

## 1. Problème & Critères de succès

Le Dashboard MCP unifié de Gravity (`../gravity/plugin/mcp/widget_html.py` + `plugin/mcp/ui/*`) est fonctionnellement riche, mais souffre d'une ergonomie dégradée dans ses deux modes d'usage (`aux_pane` étroit au quotidien et `global` pleine page pour l'analyse) :

1. **Surcharge *above-the-fold* & redondances :** dans `Session`, 3 en-têtes empilés + 6 KPIs + 4 grosses cartes *Cycle 4 Phases* + bloc *Workflow* consomment ~450–600 px avant l'arbre d'agents ; `renderWorkspaceBreakdown` est dupliqué ; des boutons `Projets` / `Historique` redoublent la topbar.
2. **Hiérarchie visuelle plate & *box-in-box* :** échelle typographique écrasée (`10.5–13 px`), bordures imbriquées sur 3–4 niveaux, sous-onglets stylés comme des boutons d'action (`.btn`), chemin `~/.gemini/gravity` bruyant en topbar, aucun badge de signal sur les onglets, et jargon technique exposé (`top_entries`, `ui:core`, `home:ok`, `rel:`/`inst:`/`WIP:`).
3. **Responsive cassé en panneau latéral (`aux_pane`) :** zone morte entre `680 px` (bascule JS `updateLayoutMode`) et `860 px` (`@container app` CSS) ; `.kpi-sub { display: none }` masque des métriques utiles en compact ; cliquer un agent met à jour l'inspecteur hors écran en bas de page ; l'inspecteur `sticky 42vh` du slide-over `Historique` étouffe l'arbre ; les tables 6 colonnes forcent le scroll horizontal.
4. **Encombrement `Historique` & 2 bugs factuels :** sous-vue *Synthèse & Audits* interminable (comparateur d'audits déplié d'office), cartes sessions saturées (5 boutons dont `A`/`B` opaques), bouton destructif `Vider les données` collé aux filtres ; bug `[object Object]` dans `_renderEventFilterBar` (`live_views_js.py ~L158`) et bug sparkline `Moy. tokens / session` traçant `llm_calls` (`metrics_views_js.py ~L89`).

### Critères d'acceptation mesurables
- **`AC-1` (Shell, Topbar, Design System & Responsive unifié) :**
  - Topbar épurée : suppression du chemin filesystem `~/.gemini/gravity · N mod.` dans `.brand-sub`, ajout de badges discrets sur onglets via `.tab-badge` / `.tab-dot` (`pending > 0` sur `Historique`, erreurs actives sur `Session`, pastille santé sur `Système` — sans réintroduire `.tab-count`), largeur minimale stable sur `Rafraîchir` (zéro saut vers `Chargement…`), indicateur de débordement sur `.nav-main`, et rafraîchissement des badges d'en-tête sur `loadLiveSession`/`loadMetricsState`/`loadArchitectState`.
  - Langage visuel hiérarchisé : échelle typographique distincte (`11 px` méta / `12.5–13 px` corps / `14–15 px` titres de vue & section / `18–20 px` valeurs KPI), réduction du *box-in-box* (surfaces subtiles, séparateurs `1 px`), et vrai pattern **sous-onglets segmentés/soulignés** visuellement distinct des boutons d'action `.btn`.
  - Responsive cohérent `aux_pane` + `global` : seuil unique **`760 px`** synchronisé entre `app_js.py::updateLayoutMode` et `styles.py` (`@container app (min-width:760px)`), fin de la zone morte `680–859 px`, suppression du `display:none` sur `.kpi-sub` en compact (grille `2×2` lisible), et classe utilitaire de transformation table → cartes empilées en compact.
  - Budget HTML assoupli à **`<= 145 000 B`** dans `tests/test_ui_live_and_charts.py` tout en maintenant strictement l'invariant MCP App **`< 150 KiB` (`153 600 B`)**, WCAG AA (`>= 4.5:1`), `prefers-reduced-motion` et `0` `innerHTML`/`eval`/URL externe.
- **`AC-2` (Vue `Session` désencombrée, bug `[object Object]` & inspecteur `aux_pane`) :**
  - Fusion de `g-live-toolbar` et de l'en-tête `session-bar` en une barre unifiée (sélecteur session, recherche `/`, fraîcheur, `Pause`, CTA `Enregistrer/MAJ`), suppression du bouton redondant `Projets`.
  - Passage de 6 à **4 KPIs synthétiques** (`Tokens`, `Cache & Contexte`, `Agents`, `Durée`), tous lisibles avec leurs sous-métriques en grille `2×2` compacte.
  - **Stepper 4 phases compact en 1 ligne** intégré au bandeau Workflow (fin des 4 grosses cartes + double panneau), et suppression du doublon `renderWorkspaceBreakdown` dans l'inspecteur (conservé dans l'accordéon `Répartition technique & dépôts`).
  - Interaction agent fluide : clic toggle sur `.tree-row` en mode large (recliquer désélectionne → retour au flux global) ; en mode compact (`aux_pane`), cliquer un agent ouvre l'inspecteur dans `#g-slideover` (accessible, focus trap, fermeture `Escape`).
  - Correction du bug `[object Object]` dans `_renderEventFilterBar` (`el("div", "event-filters", null, {role:"group", ...})`) et état vide enrichi d'un CTA cliquable (*Ouvrir l'Historique*).
- **`AC-3` (Vue `Historique` restructurée, bug sparkline & actions clarifiées) :**
  - Séparation en **3 sous-onglets segmentés propres** : `Sessions` · `Synthèse` · `Audits` (suppression de la page hybride *Synthèse & Audits* et du 3e état caché).
  - *Synthèse* : correction du sparkline `Moy. tokens / session` (`_recTot` au lieu de `llm_calls`) et suppression du KPI redondant `Moy. utiles / session` (4 KPIs nets).
  - *Audits* : comparateur d'audits **replié par défaut** (`<details>`).
  - *Sessions* : cartes allégées (hiérarchie titre/statut/métriques clés), boutons `A`/`B` (avec `title` et `aria-label` explicites) **affichés uniquement quand le mode `Comparer` est activé** + scroll automatique vers le comparateur ; déplacement de `Vider les données` hors de la barre de filtres vers une action secondaire discrète dédiée (pied/en-tête séparé).
  - Slide-over session : remplacement de l'inspecteur `sticky 42vh` par un bandeau résumé compact non-bloquant au-dessus de l'arbre d'agents.
- **`AC-4` (Vues `Projets` & `Système` humanisées, recherche `/` & tables compactes) :**
  - *Projets* : suppression du bouton redondant `Historique` ; recherche `#g-arch-q` branchée sur `/` (`data-global-search="1"`, `.kbd-hint`, debounce `200 ms`) ; cartes projets lisibles sans empilement de pilules Git brutes (statuts/versions humanisés, détails techniques en tooltip ou bloc dépliable) ; tables `Specs` et `Audits Code` rendues en cartes empilées en mode `compact` (`aux_pane`).
  - *Système* : libellés humains (remplacement de `top_entries`, `ui:core`, `home:ok`, `doctor: OK`), tables legacy responsives, et CTA cliquables dans les alertes/warnings et états vides (ex. *Rafraîchir le diagnostic*, *Ouvrir les modules*).

---

## 2. Capacités existantes vérifiées

- Le contrat MCP SEP-1865 (`plugin/mcp/server.py`, `tools_schema.py`), les 4 providers `SPI-1` (`overview`, `live`, `metrics`, `architect`) et `hydrateInitialPayload` fournissent **déjà toutes les données nécessaires** aux badges d'onglets sans aucune modification backend :
  - Santé système : `state.overview.doctor.status` (`"ok"|"warn"|"error"`), `overview.doctor.warnings`, `overview.warnings`, `overview.doctor.invalid_count`.
  - Sessions en attente : `(state.metrics.pending_sessions || []).length`.
  - Erreurs actives live : `state.live.available && (state.live.summary.error_count || state.live.summary.error_agents)`.
- Le tiroir accessible `#g-slideover` (focus trap, `Escape`, restauration focus), les toasts fixed bas-droite, les variables thème hôte Antigravity (`--color-*`), la minification stdlib (`widget_html.py`) et le harnais Node.js (`tests/test_ui_live_and_charts.py`) existent déjà et sont réutilisés (KISS/DRY).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Passe complète 2 vagues (`W1` Shell/DS/Session, `W2` Historique/Projets/Système) + budget test `<= 145 000 B` (`< 150 KiB`)** | Résout toutes les frictions `aux_pane` + `global`, 0 changement backend/SPI, `<= 4` fichiers code/task, marge octets confortable sans sur-compression fragile | Nécessite mise à jour coordonnée des assertions DOM/CSS et du seuil `135000 -> 145000` dans `test_ui_live_and_charts.py` | **Retenue** |
| **B — Maintenir le plafond strict `<= 135 000 B` (marge actuelle `822 B`)** | Zéro ajustement de constante de test | Contraint à sacrifier des aides ergonomiques (tables compactes, CTA, slide-over compact) ou à obscurcir le JS | Rejetée |
| **C — Refonte partielle (`Session` + 2 bugs uniquement)** | Livraison plus courte | Laisse les frictions majeures d'`Historique`, `Projets`, `Système` et l'incohérence visuelle globale | Rejetée |

---

## 4. Architecture retenue

- **Zero backend change (pure front-end MCP App dans `../gravity/plugin/mcp/`) :** aucune modification des schémas MCP, de `dashboard/api.py` ni des plugins compagnons `SPI-1`.
- **Vague 1 (`TASK-UX-24`, profil `standard`) :** pose le socle ergonomique transversal dans `styles.py`, `app_js.py` (seuil unique `760 px`, topbar/badges live multi-canaux, slide-over inspecteur compact, debounce recherche globale) et refond `live_views_js.py` (`Session` fusionné, 4 KPIs, stepper 1 ligne, fix `[object Object]`, clic toggle + slide-over compact, CTA vide) + mise à jour `widget_html.py` et `tests/test_ui_live_and_charts.py`.
- **Vague 2 (`TASK-UX-25`, profil `quick`, dépend de `TASK-UX-24`) :** refond `metrics_views_js.py` (3 sous-onglets `Sessions`/`Synthèse`/`Audits`, fix sparkline `_recTot`, 4 KPIs, `A`/`B` conditionnels au mode `Comparer`, comparateur audits replié, `Vider les données` isolé des filtres, slide-over sans `sticky 42vh`), `views_js.py` (`Projets` & `Système` humanisés, recherche `/` debounced, tables empilées en compact, CTA alertes/vides) et helpers partagés `charts_js.py` + couverture tests DOM Node dans `tests/test_ui_live_and_charts.py`.
- **Sécurité & budgets :** 0 `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`eval`/`new Function`/`http://`/`https://`/`window.confirm` ; fichiers UI sous plafonds lignes (`charts_js < 600`, `live_views_js < 600`, `metrics_views_js < 800`, `views_js < 800`) ; 24 symboles `_JS_TESTED_SYMBOLS` préservés ; HTML final `<= 145 000 B` (`< 153 600 B`).

---

## 5. Impacts & Invariants vérifiés

- **ROI :** gain ergonomique direct sur les 4 onglets et les 2 modes d'usage (`aux_pane` + `global`), correction de 2 bugs utilisateur visibles, 0 risque de régression backend/SPI.
- **Veille [`IMPACT.md`](../tracking/antigravity/IMPACT.md) :** aligné avec `App v2.35.1–v2.36.0` (ouverture auto dans `aux_pane` et pleine page `global`, variables thème hôte `--color-*`, `visibility: ["app"]` à `0` token LLM).
- **Standard [`repo-standard.md`](../templates/repo-standard.md) & [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) :** branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `sync_shared.py --check`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest` + `node --check`, `CHANGELOG.md` `[Unreleased]` en worktree.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-24` | `1` | `gravity` | [`2026-12-02-w1-gravity-ui-shell-design-system-and-session.md`](../tasks/2026-12-02-w1-gravity-ui-shell-design-system-and-session.md) | Shell/Topbar/Badges, Design System, responsive unique `760px`, refonte `Session` & fix `[object Object]` |
| `TASK-UX-25` | `2` | `gravity` | [`2026-12-02-w2-gravity-ui-history-projects-and-system.md`](../tasks/2026-12-02-w2-gravity-ui-history-projects-and-system.md) | Refonte `Historique` (3 onglets, sparkline, `A`/`B`, purge, slide-over) & `Projets`/`Système` humanisés/compacts |
