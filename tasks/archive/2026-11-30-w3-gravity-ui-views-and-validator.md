# Task — `gravity` : Enrichissement UI Metrics/Projets/Système & garde-fous `validate.py`

- **Task ID :** `TASK-UX-14`
- **Spec ID :** `SPEC-UX-04`
- **Spec source :** `specs/2026-11-30-dashboard-ui-reliability-a11y-ux.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `3`
- **Nom de vague :** `Enrichissement Vues Metrics, Projets, Système & Validateur`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-30-w2-gravity-ui-stability-budget-and-a11y`, `2026-11-30-w1-metrics-spi-contract-audit-and-hooks`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Une fois le contrat backend `by_workspace` / KPIs contexte livré (`TASK-AUD-02`) et le budget HTML / socle A11y posé (`TASK-UX-13`), cette tâche modernise `metrics_views_js.py` (zéro faux `llm_calls * 1000`, inspecteur sticky dans slide-over, comparateur A/B coloré, lecteur Markdown pure-DOM, suppression des doubles listeners globaux), `views_js.py` (`doc.warnings`, filtres/barres Projets, erreurs `m.errors` & `info.ui` Système), et étend les garde-fous statiques de `plugin/scripts/validate.py`.

## Décisions figées
- Décision 1 : Consommer exclusivement les données réelles `by_workspace` / `by_project.useful_tokens` / `kpis.max_context_tokens` (plus aucun calcul synthétique `llm_calls * 1000`).
- Décision 2 : Supprimer les écouteurs globaux dupliqués de `metrics_views_js.py:386-395` et router toutes les actions via le contrôleur unique `app_js.py`.
- Décision 3 : Conserver le HTML final `<= 135 000 B` (et strictement `< 153 600 B`) sans `innerHTML` (lecteur Markdown en pur DOM `createElement`/`textContent`).

## Périmètre (`3` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/scripts/validate.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `tests/test_validate.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/app_js.py`, `plugin/mcp/ui/styles.py`, `plugin/mcp/widget_html.py`.

## Ancres exactes
- `plugin/mcp/ui/metrics_views_js.py::renderMetricsView (~L8-L396)` — utiliser `_kvList`/`_wsKind` de `charts_js.py`, supprimer la fabrication `llm_calls * 1000` (`L95`), différencier la sparkline KPI #2 (`llm_calls`), rendre `#g-session-inspector` sticky avant l'arbre dans le slide-over (`L192-L193`), colorer le comparateur A/B (`L112-L125`), ajouter `"Réinitialiser les filtres"`, corriger `Toutes (total_matching)` (`L295`), ajouter `aria-label` sur `#g-metrics-q` et les champs d'édition, ajouter lecteur Markdown pure-DOM (`#`, `-`, fenced code) pour `auditData` (`L219`), et supprimer les listeners `document` dupliqués (`L386-L395`).
- `plugin/mcp/ui/views_js.py::renderOverviewView (~L23-L176)` — corriger `ov.warnings || doc.warnings` (`L48`) pour afficher `doc.warnings` si `ov.warnings` est `[]`, afficher `m.errors` inline sur modules invalides, formater `info.ui` lisiblement (`L82`), router le clic sur module sans onglet vers l'inspection module, fixer multi-`<option selected>` sur `#g-arch-ws` (`L139`), et ajouter filtre rapide + barres d'avancement `.wave-group` (`L118`) + jauge budget `ECOSYSTEM.md` (`L153`).
- `plugin/scripts/validate.py::SKILL_REQUIRED_SUBCOMMANDS (~L73-L81)` & `_run_mcp_dry_run (~L248-L275)` — ajouter `"export"` et `"import"` à `SKILL_REQUIRED_SUBCOMMANDS`, vérifier `visibility == ["app"]` sur tous les outils internes (`gravity_metrics_action`, `gravity_read_audit`, `gravity_get_*`), et étendre le scan HTML pour bloquer `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval(`, `new Function`, `javascript:`, `on*=`.
- `tests/test_ui_live_and_charts.py` — tests du lecteur Markdown pure-DOM, `doc.warnings` avec `ov.warnings=[]`, `by_workspace` réel.
- `tests/test_validate.py` — tests rejets `export`/`import`, `visibility: ["app"]` et XSS étendu (`outerHTML`/`eval`/`javascript:`).
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, ES6 pur DOM (`0` `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`eval`/`new Function`/`http://`/`https://`), `node --check` RC=0, HTML rendu `<= 135 000 B`, UTF-8/LF.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : `validate.py` couvre `export`/`import`, `visibility: ["app"]` complet et scan XSS élargi ; HTML `<= 135 000 B`.
- [ ] `AC-2` & `AC-3` : `metrics_views_js.py` et `views_js.py` livrent toutes les améliorations UX Metrics/Projets/Système sans régression ni fabrication de tokens.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
