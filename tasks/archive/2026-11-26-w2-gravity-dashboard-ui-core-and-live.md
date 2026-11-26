# Task — `gravity` : Design system adaptatif, contrôleur anti-race, arbre agents & vue Session

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-26-w1-gravity-dashboard-providers-fix`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-26-gravity-dashboard-ui-redesign-v2.md`
- **Date / Statut :** `2026-11-26` — `done`

---

## Contexte & Objectif
Refondre le socle visuel (`styles.py`), le contrôleur applicatif (`app_js.py`), les composants partagés (`charts_js.py`) et la vue `Session` (`live_views_js.py`) du dashboard MCP App pour résoudre les ruptures de fluidité (verrou polling bloquant les onglets, destruction DOM totale toutes les 2 s, absence d'adaptation `aux_pane`) et remplacer les grilles plates par un vrai composant **Arbre hiérarchique parent → enfants + Mini-frise durée/parallélisme + Inspecteur contextuel**.

## Décisions figées
- Conserver strictement le budget HTML `< 150 KiB` (viser `<= 135 KiB` avant Vague 3), 0 `innerHTML`, 0 URL `http://`/`https://`, 0 `window.confirm|alert|prompt`.
- Topbar compacte sur 1 ligne : onglets principaux à gauche, `Système` discret à droite sans doublon du bouton Rafraîchir.
- Mode `data-layout="compact|wide"` piloté par `applyHostContext` (`displayMode` / `containerDimensions`) + `ResizeObserver` (`compact` si `< 680px` ou `aux_pane`) mettant l'arbre d'agents immédiatement visible en tête de vue `Session`.
- Composant unifié `buildAgentHierarchy` / `renderAgentTree` / `renderTimelineBar` dans `CHARTS_JS` afin d'être réutilisé à l'identique en Vague 3 dans le slide-over Détail Session d'`Historique`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
- **Exclu :** `plugin/mcp/ui/views_js.py`, `plugin/mcp/ui/metrics_views_js.py`, `plugin/dashboard/providers/*`, `tests/test_mcp_server.py`, `CHANGELOG.md`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L1-L726)` — refonte design system moderne adaptatif (IDE/Linear) sur tokens SEP-1865 (`--color-*`, `--font-sans`), topbar 1 ligne (`.topbar`, `.nav-sys`), layout `data-layout="compact|wide"`, `.kpi-strip`, `.tree-row`/`.tree-indent`/`.gantt-mini`, `.inspector-pane`, `.slide-over`, `.proj-grid`, `.wave-group`, tout en conservant les classes utilitaires testées (`@container app`, `.master-detail`, `.agent-card`, `.ctx-gauge`, `.badge-atelier`, `.badge-code`, `.fold-panel`, `.inline-confirm`, `.badge.src-root`).
- `plugin/mcp/ui/charts_js.py::CHARTS_JS (~L1-L322)` — conserver primaires partagées (`fmtTokens`, `fmtDuration`, `fmtPct`, `renderContextGauge`, `renderStackedBars`, `renderWorkspaceBreakdown`, `renderMetricKpiCard`, `resolveAgentModel`, `resolveAgentToolCalls`, `renderSourceBadge`) et ajouter `buildAgentHierarchy`, `renderAgentTree`, `renderTimelineBar` (arbre pliable par `parent_id`/`depth`, connecteurs, barre durée relative `started_at..last_ts`, sélection d'agent).
- `plugin/mcp/ui/live_views_js.py::LIVE_VIEWS_JS (~L1-L417)` — refondre `renderLiveView` : barre session multi-sessions (`sessions[]` avec sélecteur, badge `Atelier`/`Code`, lien `Projets`, badge capture + CTA `Enregistrer/Mettre à jour`), bandeau workflow affiché uniquement si `wf.is_active`, bande KPI 1 ligne (compactée en `aux_pane`), split **Arbre + Mini-frise** / **Inspecteur d'agent** (métriques + erreurs + événements filtrés par `selectedLiveAgentId`, repli sur flux global).
- `plugin/mcp/ui/app_js.py::APP_JS (~L1-L549)` — remplacer `pollInFlight` unique par `state.inflight[channel]` + `state.reqSeq[channel]` ; shell persistant (`.topbar`, `#g-content`, `#g-slideover`) avec patch DOM ciblé (`renderActiveView()` dans `#g-content` + `renderSlideOver()`) ; timer 1 s léger sur `[data-freshness]` sans rebuild DOM ; `applyHostContext` + `ResizeObserver` (`data-layout`) ; fermeture `Esc` sur slide-over ; routeur `CLICK_HANDLERS` unifié (zéro listener orphelin) ; helpers cross-link `navigateTo(view, patch)`.
- `tests/test_ui_live_and_charts.py (~L98-L314)` — mettre à jour les tests DOM Node.js sur `CHARTS_JS` et `LIVE_VIEWS_JS` (arbre hiérarchique, mini-frise, inspecteur filtré, multi-sessions, workflow conditionnel, budget HTML `< 150 KiB`).

## Invariants à respecter
- Branche `dev` ; zéro `git commit`, `git push` ou `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n` ; JS ES2020 vanilla sans dépendance externe.
- Zéro `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt`.
- Préserver les signatures publiques consommées par `views_js.py` et `metrics_views_js.py` pendant la transition jusqu'à la Vague 3.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Changer d'onglet pendant un poll Live charge immédiatement l'onglet cible sans blocage.
- [ ] Le rafraîchissement Live ne détruit pas la topbar ni le scroll/sélection hors zone patchée et met à jour la fraîcheur chaque seconde.
- [ ] La vue `Session` affiche l'arbre hiérarchique parent → enfants, la mini-frise temporelle et l'inspecteur filtré par agent sélectionné, avec mode compact `aux_pane`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `last_verified.patch`, fichiers modifiés, taille HTML générée en octets, résultat exact des 3 vérifications.
