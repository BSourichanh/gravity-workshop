# Task — `gravity` : Refonte `Historique` (3 onglets, sparkline, `A`/`B`, purge) & `Projets`/`Système`

- **Task ID :** `TASK-UX-25`
- **Spec ID :** `SPEC-UX-09`
- **Spec source :** `specs/2026-12-02-dashboard-ergonomics-and-visual-hierarchy.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `Vues Historique, Projets & Système`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-gravity-ui-shell-design-system-and-session`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Appliquer le nouveau design system posé en Vague 1 (`TASK-UX-24`) aux vues `Historique`, `Projets` et `Système` afin de supprimer les écrans interminables, les contrôles opaques, le jargon technique brut et les débordements horizontaux en `aux_pane`.

## Décisions figées
- **Vue `Historique` (`metrics_views_js.py`) :**
  - Remplacer les 2 sous-onglets (`Sessions` / `Synthèse & Audits` + 3e état caché) par **3 sous-onglets segmentés propres** : `Sessions` · `Synthèse` · `Audits`.
  - **Synthèse :** corriger le sparkline de `Moy. tokens / session` (`_recTot` au lieu de `r.llm_calls`) et supprimer le KPI redondant `Moy. utiles / session` (4 KPIs synthétiques propres).
  - **Audits :** replier le comparateur d'audits par défaut dans un `<details>` (ou toggle explicite).
  - **Sessions :** épurer `_renderSessionCard` (titre, statut, 3–4 métriques clés, CTA clairs) ; **masquer les boutons `A` / `B` hors mode `Comparer`** ; quand le mode `Comparer` est actif, afficher `A` / `B` avec `title` + `aria-label` explicites et scroller automatiquement vers le comparateur lors d'une sélection.
  - **Action destructive :** déplacer `Vider les données` hors de la barre de filtres principale vers une action secondaire discrète (pied de vue ou zone d'en-tête séparée des filtres).
  - **Slide-over session :** supprimer le `position:sticky; maxHeight:42vh` bloquant (`_renderSessionInspector`) et le remplacer par un bandeau résumé compact non-bloquant au-dessus de l'arbre d'agents.
- **Vues `Projets` & `Système` (`views_js.py` + `charts_js.py`) :**
  - **Projets :** supprimer le bouton redondant `Historique` ; brancher `#g-arch-q` sur le raccourci `/` (`data-global-search="1"`, `.kbd-hint`) avec debounce `200 ms` ; humaniser les cartes projets (versions/statuts lisibles, détails techniques Git/chemin/taille en tooltip ou bloc `<details>` au lieu des pilules brutes `main:`/`dev:`/`rel:`/`inst:`/`WIP:`) ; adapter les tables `Specs` et `Audits Code` en cartes empilées en mode `compact` (`.tbl-responsive` posé en Vague 1).
  - **Système :** remplacer le jargon brut (`doctor: OK`, `ui:core`, `home:ok`, `top_entries`, `source: registry`) par des libellés humains clairs (détails techniques en tooltip/dépliable), rendre la table legacy responsive en compact, et ajouter des CTA cliquables dans les alertes/warnings et états vides (ex. *Rafraîchir le diagnostic*, *Ouvrir l'Historique*, *Voir le module*).
  - **Helpers partagés (`charts_js.py`) :** factoriser si utile le rendu d'empty state avec CTA et alléger les abréviations cryptiques (`ut.`, `ag.`, `out.`) tout en préservant les 24 `_JS_TESTED_SYMBOLS`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(complément `[Unreleased]` produit en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/styles.py`, `plugin/mcp/ui/app_js.py`, `plugin/mcp/ui/live_views_js.py`, `plugin/mcp/widget_html.py` *(déjà livrés en Vague 1)*, `plugin/dashboard/*`, `plugin/mcp/server.py`, `plugin/_shared/`.

## Ancres exactes
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsOverview (~L82-L102)` — *fix sparkline `Moy. tokens / session` (`_recTot`) + suppression KPI doublon `Moy. utiles / session`*
- `plugin/mcp/ui/metrics_views_js.py::_renderSessionInspector (~L126-L150)` & `_populateSessionSlideOver (~L151-L208)` — *remplacement `sticky 42vh` par bandeau résumé compact non-bloquant*
- `plugin/mcp/ui/metrics_views_js.py::_renderSessionCard (~L263-L294)` & `_renderMetricsSessions (~L322-L346)` — *cartes allégées, `A`/`B` conditionnels au mode `Comparer` + `title`/`aria-label` + auto-scroll comparateur*
- `plugin/mcp/ui/metrics_views_js.py::_renderAuditComparator (~L348-L372)` & `_renderMetricsAudits (~L373-L396)` — *comparateur d'audits replié par défaut (`<details>`)*
- `plugin/mcp/ui/metrics_views_js.py::renderMetricsContent (~L397-L405)` & `renderMetricsUnifiedView (~L406-L429)` — *3 sous-onglets segmentés `Sessions` / `Synthèse` / `Audits`, déplacement `Vider les données` hors barre de filtres*
- `plugin/mcp/ui/views_js.py::_makeTable (~L36-L40)` — *support attributs `data-label` + classe `.tbl-responsive` pour cartes empilées en compact*
- `plugin/mcp/ui/views_js.py::renderOverviewView (~L48-L86)` & `renderModuleView (~L88-L105)` — *libellés humains `Système`, table legacy responsive, CTA cliquables sur alertes et états vides*
- `plugin/mcp/ui/views_js.py::_renderProjectCards (~L106-L125)` & `renderArchitectView (~L150-L195)` — *cartes projets humanisées, suppression bouton `Historique`, recherche `#g-arch-q` reliée à `/` (`data-global-search="1"`, `.kbd-hint`, debounce `200 ms`), tables `Specs`/`Audits Code` responsives*
- `plugin/mcp/ui/charts_js.py::renderMetricKpiCard (~L100-L106)` & `renderAgentTree (~L170-L215)` — *libellés lisibles sans jargon cryptique et helper partagé si nécessaire*
- `tests/test_ui_live_and_charts.py::_ASSERTIONS_JS (~L114-L788)` & `test_js_syntax_and_dom_renderers (~L870-L948)` — *tests DOM Node `Historique` (3 sous-onglets, sparkline `_recTot`, `A`/`B` conditionnels, audits repliés, purge hors filtres, slide-over non-sticky) + `Projets`/`Système` (`/` + debounce, tables compactes, libellés humanisés, CTA) + budget `<= 145 000 B`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, UTF-8 sans BOM, LF, zéro dépendance front externe.
- Sécurité statique stricte : `0` `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `eval(`, `new Function`, `http://`, `https://`, `window.confirm/alert/prompt`, `on*=`.
- Plafonds lignes respectés (`charts_js.py < 600`, `live_views_js.py < 600`, `metrics_views_js.py < 800`, `views_js.py < 800`, `0` fichier `plugin/` `> 800 L`), HTML final `<= 145 000 B` (`< 153 600 B`), 24 `_JS_TESTED_SYMBOLS` intacts.
- Ne pas exécuter `git commit`/`git push` depuis le worktree (réservé au chef d'orchestre en Phase 4).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `Historique` expose 3 sous-onglets segmentés (`Sessions`, `Synthèse`, `Audits`), sparkline `Moy. tokens / session` corrigé (`_recTot`), 4 KPIs sans doublon, comparateur d'audits replié par défaut, `A`/`B` affichés uniquement en mode `Comparer` (accessibles + scroll), `Vider les données` isolé hors filtres, slide-over sans `sticky 42vh`.
- [ ] `Projets` et `Système` humanisés (zéro pilule brute `rel:`/`inst:`/`top_entries`/`ui:core`/`home:ok` en surface), bouton redondant `Historique` retiré, `#g-arch-q` branché sur `/` avec debounce, tables multi-colonnes rendues en cartes empilées en `compact`, CTA cliquables dans alertes et états vides.
- [ ] HTML généré `<= 145 000 B` (`< 153 600 B`), `node --check` RC=0, suite `tests/test_ui_live_and_charts.py` 100 % PASS.
- [ ] Entrée `[Unreleased]` complétée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets du HTML généré (`render_dashboard_html()`), résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
