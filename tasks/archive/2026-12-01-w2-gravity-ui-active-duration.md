# Task — `gravity` : UI Durée Active & Mural Secondaire

- **Task ID :** `TASK-MET-06`
- **Spec ID :** `SPEC-MET-07`
- **Spec source :** `specs/archive/2026-12-01-active-agent-duration.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `2`
- **Nom de vague :** `UI Durée Active & Mural Secondaire`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-01-w1-gravity-live-active-duration`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Adapter l'interface MCP (`charts_js.py`, `live_views_js.py`, `metrics_views_js.py`) pour afficher la **durée active en principal** et le **temps mural en secondaire discret** lorsque l'écart `wall - active >= 5s`, avec repli transparent sur `wall_clock_s` / `lifespan_s` pour l'historique existant — le tout en restant strictement sous le budget HTML `135 000 B`.

## Décisions figées
- Décision 1 : Conserver le positionnement du mini-Gantt (`renderTimelineBar`) sur `started_at` / `last_ts`, et afficher `active_s` comme durée de barre avec tooltip `"Actif : X · Mural : Y"` si `wall - dur >= 5`.
- Décision 2 : Centraliser un helper compact `fmtActWall(act, wall)` (ou équivalent court dans `CHARTS_JS` déjà chargé en premier) pour limiter le delta d'octets HTML (`render_dashboard_html() <= 135 000 B`, marge actuelle `212 B`).
- Décision 3 : Sur les archives legacy sans `active_s`, ne jamais afficher `0s` : basculer sur `wall_clock_s` / `lifespan_s` sans mention murale redondante (`wall - act < 5`).

## Périmètre (`3` fichiers code `<= 5`)
- **Inclus :**
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** fichiers providers Python (déjà traités en Vague 1 `TASK-MET-05`), `widget_html.py`, `shared/gravity_shared/`.

## Ancres exactes
- `plugin/mcp/ui/charts_js.py::CHARTS_JS (~L5-L212)` — *dans `_agDur` (~L123) prioriser `active_s` -> `duration_s` -> `lifespan_s` ; ajouter helper compact `fmtDurPair(act,wall)` (retourne `fmtDuration(act)` ou `fmtDuration(act)+" (mural "+fmtDuration(wall)+")"` si `wall-act>=5`) ; dans `renderTimelineBar` (~L155-L165) afficher tooltip `"Actif : " + fmtDuration(dur) + (wall - dur >= 5 ? " · Mural : " + fmtDuration(wall) : "")`*
- `plugin/mcp/ui/live_views_js.py::LIVE_VIEWS_JS (~L5-L285)` — *dans `_renderLiveInspector` (~L200) utiliser `fmtDurPair(_agDur(ag), ag.lifespan_s)` ; dans le KPI `Durée` (~L261) afficher `fmtDuration(sum.active_s!=null?sum.active_s:(sum.duration_s||0))` (+ info mural discret en sous-titre si `sum.wall_clock_s - act >= 5` ou dans `fmtDurPair`)*
- `plugin/mcp/ui/metrics_views_js.py::METRICS_VIEWS_JS (~L5-L424)` — *dans `_renderSessionInspector` (~L144-L146), `_populateSessionSlideOver` (~L204) et les cartes sessions (~L270), prioriser `active_s` avec repli `wall_clock_s`/`lifespan_s` sur archives legacy et mural discret via `fmtDurPair` ; micro-factoriser si besoin pour garder `render_dashboard_html() <= 135 000 B`*
- `tests/test_ui_live_and_charts.py` — *tester rendu actif + mural discret (tooltip Gantt, inspecteur Live, KPI Live, inspecteur/slide-over/cartes Metrics), repli legacy sans `active_s`, et assertion `html_bytes <= 135000`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, zéro `innerHTML` côté JS (DOM pur).
- Budget HTML strict : `len(render_dashboard_html().encode("utf-8")) <= 135_000`.
- Zéro modification dans `_shared/` ; `sync_shared.py --check --repos gravity` et `validate.py --strict` passants.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Actif en principal et mural en secondaire discret si écart `>= 5s`, avec repli automatique sur `wall_clock_s`/`lifespan_s` pour l'historique existant (`AC-3`).
- [ ] Bundle HTML strictement `<= 135 000 B` (`AC-4`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
