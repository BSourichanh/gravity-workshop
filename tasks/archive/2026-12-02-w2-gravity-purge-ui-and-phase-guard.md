# Task — `gravity` : UI Dashboard « Vider les données », budget HTML `<= 135 ko` & garde-fous `live_progress.py`

- **Task ID :** `TASK-UX-22`
- **Spec ID :** `SPEC-UX-08`
- **Spec source :** `specs/2026-12-02-dashboard-metrics-purge.md`
- **Acceptance Criteria Covered :** `AC-5`, `AC-6`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `SPI/CLI Purge Wiring, Dashboard UI & Phase Guardrails`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-gravity-purge-api-live-filter`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Finaliser le Cockpit Dashboard dans `gravity` avec deux livrables cohérents :
1. **UI « Vider les données » dans l'onglet Historique** : bouton dans l'en-tête ouvrant un panneau/tiroir ciblé (réutilisant `renderSlideOver` + `renderInlineConfirm` et classes CSS existantes) proposant les 4 portées (`Historique & rapports`, `File À enregistrer & orphelines`, `Sessions ignorées`, `Tout réinitialiser`), confirmation inline obligatoire, toast de résultat et invalidation/rafraîchissement de la vue Live ; accompagné d'une micro-factorisation DOM/DRY sûre pour maintenir le bundle HTML strictement **`<= 135 000 B`**.
2. **Correctif saut prématuré en phase `Validation`** dans `live_progress.py` : donner priorité à `type_name in ("research", "explorer") → "conception"` dans `classify_agent_phase`, et bloquer `reached[3]` (`Validation`) dans `build_live_phases` lorsque `Production` (`reached[2]`) n'a jamais été atteinte (hors session archivée/`wf_all_done`).

## Décisions figées
- **Budget HTML strict (`<= 135 000 B`, cible `<= 134 500 B`) :**
  - Dans `widget_html.py::_rewrite_dom_calls` + préambule (`~L296-L360, ~L554`), ajouter des réécritures sûres sans changement de comportement (`_D=document`, `_O=Object`, `_on(el,ev,fn)` pour `.addEventListener(`, `_sa(el,k,v)` pour `.setAttribute(`) afin de regagner `~900 B` minifiés, complétées par une micro-factorisation DRY dans `metrics_views_js.py` et `app_js.py` (`_focus`, `_clearSel`, helpers redondants).
  - Préserver l'intégralité des 24 symboles de `widget_html.py::_JS_TESTED_SYMBOLS` (`~L42-L50`), les sélecteurs CSS testés, et la CSP stricte (0 `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write`/`eval(`/inline `on*=`/`window.confirm|alert|prompt`/`http(s)://`).
- **UI « Vider les données » :**
  - Bouton compact `Vider les données` dans l'en-tête de l'onglet Historique (`metrics_views_js.py::renderMetricsUnifiedView ~L391-L413`).
  - Clic → ouvre `renderSlideOver` listant les 4 portées (`history`, `pending`, `ignored`, `all`) avec description courte et action déclenchant `renderInlineConfirm` (classe `.inline-confirm.danger` + `.btn-danger`), qui appelle `dispatchMetricsCliAction("purge", {scope, confirm: true})`.
  - Dans `app_js.py::dispatchMetricsCliAction (~L188-L208)` : supporter `act === "purge"` avec `scope` et `confirm: true` ; après succès de `purge` ou `remove`, fermer le slide-over, invalider `state.live = null`, réinitialiser `state.liveUi.selectedSessionId = ""` (sur `purge`), et rafraîchir `loadMetricsState(false, false)` + `loadLiveSession(false)` si l'onglet Live est actif ou en arrière-plan.
- **Garde-fous `live_progress.py` (maintenir strictement `< 800 L`, actuellement `796 L`) :**
  - `classify_agent_phase (~L495-L506)` : `if raw_fields[0] in ("research", "explorer"): return "conception"` avant le scan lexical de `role`.
  - `build_live_phases (~L610-L616)` : `if not is_archived and not wf_all_done and not reached[2]: reached[3] = False` avant le calcul de `cur_idx`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/widget_html.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/dashboard/providers/live_progress.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/dashboard/api.py`, `plugin/mcp/server.py`, `plugin/mcp/tools_schema.py`, `plugin/dashboard/providers/{live_provider,live_sessions}.py` *(livrés en Vague 1)*, `shared/gravity_shared/`.

## Ancres exactes
- `plugin/mcp/widget_html.py::_rewrite_dom_calls (~L296-L360)` & `render_dashboard_html (~L541-L580)` — *micro-factorisation sûre `_D`/`_O`/`_on`/`_sa` préservant `_JS_TESTED_SYMBOLS` et la CSP.*
- `plugin/mcp/ui/metrics_views_js.py::renderMetricsUnifiedView (~L382-L415)` — *bouton `Vider les données` + helper de rendu du tiroir 4 portées (`history`, `pending`, `ignored`, `all`) avec `renderInlineConfirm` + micro-nettoyage DRY (`<= 800 L`).*
- `plugin/mcp/ui/app_js.py::dispatchMetricsCliAction (~L188-L208)` & `CLICK_HANDLERS (~L334-L360)` — *handlers `open-metrics-purge`, sélection/confirmation de portée, support `scope`/`confirm` vers `gravity_metrics_action`, invalidation `state.live` + reset `selectedSessionId` sur `purge` + DRY `_focus`/`_clearSel`.*
- `plugin/dashboard/providers/live_progress.py::classify_agent_phase (~L490-L512)` & `build_live_phases (~L576-L641)` — *priorité `type_name in ("research", "explorer") → "conception"` et verrou `not reached[2] → reached[3] = False` (`< 800 L`).*
- `tests/test_ui_live_and_charts.py` — *vérifier la présence du contrôle `open-metrics-purge` / 4 portées dans le HTML, CSP stricte, et `len(html.encode("utf-8")) <= 135000`.*
- `tests/test_live_phases.py` — *tester `classify_agent_phase({"type_name": "research", "role": "Anchor & Budget Verifier"}) == "conception"` et `build_live_phases` bloquant `validation` quand `production` n'est pas atteinte.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, bundle HTML `<= 135 000 B`, `live_progress.py < 800 L`, `metrics_views_js.py <= 800 L`, zéro `innerHTML`/`window.confirm`, UTF-8 sans BOM / LF, `shared/gravity_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Bouton/tiroir « Vider les données » présent dans Historique avec 4 portées, confirmation inline `renderInlineConfirm`, appel `gravity_metrics_action` (`action="purge"`, `scope`, `confirm: true`) et invalidation de `state.live`.
- [ ] Taille exacte de `render_dashboard_html()` strictement `<= 135 000 B` (et CSP 100 % conforme).
- [ ] Un sous-agent `type_name="research"` au rôle `"Anchor & Budget Verifier"` est classé `"conception"`, et `build_live_phases` ne saute jamais en `"validation"` sans `Production` atteinte (hors archive/`wf_all_done`), avec `live_progress.py < 800 L`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, nombre de lignes de `live_progress.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
