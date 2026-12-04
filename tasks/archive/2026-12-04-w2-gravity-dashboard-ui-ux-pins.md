# Task — `gravity` : Corrections UI `[UX-PIN #2..#7]`, CSS, Tests & CHANGELOG

- **Task ID :** `TASK-CORE-02`
- **Spec ID :** `SPEC-CORE-03`
- **Spec source :** `specs/archive/2026-12-04-gravity-dashboard-ux-pin-cleanup.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`, `AC-7`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `2`
- **Nom de vague :** `Dashboard UI UX-PIN Cleanup`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-dashboard-tabs-and-full-live`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Appliquer dans l'interface Web MCP App du Gravity Dashboard tous les retraits et ajustements visuels validés sur les `[UX-PIN #2..#7]`, sans casser le pur DOM (`0` `innerHTML`/`eval`), la lisibilité (`font-size >= 12px`) ni les garde-fous de taille HTML (`< 512 Ko`).

## Décisions figées
- Décision 1 (`AC-2`) : Retirer `"Fraîcheur : "` dans `_syncLiveToolbar` (`live_views_js.py`) et `freshnessTimer` (`app_js.py`) pour afficher directement `fmtRelativeTime(...)`.
- Décision 2 (`AC-3`) : Retirer `#g-live-action` (`Enregistrer` / `Mettre à jour`) dans `live_views_js.py` et supprimer le handler mort `live-metrics-action` dans `app_js.py`.
- Décision 3 (`AC-4`) : Mettre `state.liveUi.fullConversation: true` par défaut (y compris dans `_resetLiveUi`), retirer le bandeau `hidden_subagents_count` (`"+N sous-agents hors fenêtre"` / `"Vue complète"`) dans `live_views_js.py` et retirer `toggle-live-full` dans `app_js.py`.
- Décision 4 (`AC-5`) : Retirer le bandeau `.compact-tip` (`"Compaction recommandée..."`) dans `live_views_js.py` et supprimer `.compact-tip` de `styles.py`.
- Décision 5 (`AC-6`) : Retirer la boucle `alts.slice(0,6).forEach(...)` affichant `eco.alerts` + `delta.hygiene_alerts` dans `renderArchitectView` (`views_js.py`).
- Décision 6 (`AC-7`) : Rendre `#g-refresh-btn` discret avec le symbole `"↻"` (`"…"` pendant le chargement), `title="Rafraîchir l'onglet courant"`, `aria-label="Rafraîchir l'onglet courant"`, style compact dans `styles.py`, et le masquer automatiquement dans `renderHeader()` lorsque l'onglet actif est de type `live` ou `workflow`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** autres fichiers JS/Python hors liste.

## Ancres exactes
- `plugin/mcp/ui/app_js.py::state (~L7)` — *`fullConversation:true`*
- `plugin/mcp/ui/app_js.py::syncBusyUi (~L30-L35)` — *texte `…` / `↻` sur `#g-refresh-btn`*
- `plugin/mcp/ui/app_js.py::renderHeader (~L318-L348)` — *création bouton `↻` + masquage dynamique si onglet actif `live`/`workflow`*
- `plugin/mcp/ui/app_js.py::_resetLiveUi (~L426)` — *`fullConversation=true`*
- `plugin/mcp/ui/app_js.py::CLICK_HANDLERS (~L445-L446)` — *retrait `live-metrics-action` & `toggle-live-full`*
- `plugin/mcp/ui/app_js.py::freshnessTimer (~L561)` — *retrait préfixe `"Fraîcheur : "`*
- `plugin/mcp/ui/live_views_js.py::_syncLiveToolbar (~L102-L118)` — *retrait préfixe `"Fraîcheur : "` & retrait bloc `aBtn`*
- `plugin/mcp/ui/live_views_js.py::_renderLiveToolbar (~L131-L143)` — *retrait bouton `aBtn`*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L250-L274)` — *retrait bandeaux `hidSub`/`full_conversation` et `.compact-tip`*
- `plugin/mcp/ui/views_js.py::renderArchitectView (~L201-L210)` — *retrait affichage `alts` (`eco.alerts` + `delta.hygiene_alerts`)*
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L35, ~L150)` — *style `#g-refresh-btn` compact et retrait `.compact-tip`*
- `tests/test_ui_live_and_charts.py` — *mise à jour assertions et couverture complète AC-2..AC-7 + `node --check`*
- `CHANGELOG.md` — *entrée `[Unreleased]` couvrant `[TASK-CORE-01]` et `[TASK-CORE-02]`*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Zéro `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `eval(`, `new Function`.
- `font-size >= 12px` sur tout `WIDGET_CSS`, HTML généré `< 512 Ko`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Tous les critères `AC-2..AC-7` implémentés et couverts par `tests/test_ui_live_and_charts.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (couvrant `[TASK-CORE-01]` et `[TASK-CORE-02]`).
- [ ] Commandes passées avec 0 erreur (avec `node` dans `PATH`) :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
