# Task — `gravity` : UX sélecteur `<optgroup>`, anti-fermeture, slide-over fiable & pagination

- **Task ID :** `TASK-UX-09`
- **Spec ID :** `SPEC-UX-02`
- **Spec source :** `specs/2026-11-27-dashboard-session-selection.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `3`
- **Nom de vague :** `UI/UX Sélection de Sessions (< 150 KiB)`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w2-gravity-live-session-selection`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Livrer les améliorations UX et correctifs UI de sélection de sessions dans la MCP App `gravity` : sélecteur Live regroupé par `<optgroup>` avec libellés lisibles, bouton retour « Session courante », stabilisation DOM anti-fermeture au polling 2 s, état exact des sessions archivées/purgées (`Archive seule — transcript purgé`) avec auto-pause du polling, fiabilisation du tiroir latéral Historique (reset `sessionDetail`, mise à jour `sessionTarget` après `update-meta`, `update` avec `label`/`detail_slug`, message `history_fallback`), pagination `X / Y` + « Charger plus » jusqu'à `500` + bannière `truncated`, et passerelle « Ouvrir cockpit » depuis l'Historique — le tout sous `150 KiB` (`153 600` octets).

## Décisions figées
- Pur DOM uniquement (`el`, `svgEl`, `clearNode`) : zéro `innerHTML`, zéro `http://`/`https://`, zéro `window.confirm`/`alert`/`prompt`.
- Compacter `plugin/mcp/ui/views_js.py` (actuellement `24 283 B` indenté) sans aucune régression fonctionnelle pour dégager ~5–6 KiB de marge sous `153 600` octets avant d'ajouter la nouvelle logique UI.
- Dans `live_views_js.py` :
  - Regrouper `#g-live-session` en `<optgroup>` (`Actives`, `Récentes`, `Archivées récentes`), formater chaque option `<label> · <projet> · <date/relatif>`, assurer qu'une seule `<option>` porte `selected`, et afficher un bouton compact « Session courante » (`data-action="live-reset-session"`) dès que `ui.selectedSessionId` est non vide.
  - Si `sel.archived` ou `sel.archive_only`, afficher un badge neutre/info `Archivée` (ou `Archive seule — transcript purgé`), `live-dot idle` et le bouton `Mettre à jour` (au lieu de `Non enregistrée` / `Enregistrer`).
- Dans `app_js.py` :
  - Ne pas détruire/reconstruire `<select id="g-live-session">` pendant le polling si la liste d'options (signature/IDs) n'a pas changé ou si le `<select>` a le focus (`document.activeElement === byId("g-live-session")`).
  - Mettre en pause automatique le polling 2 s quand la session Live affichée est `archived` ou `archive_only` (ne poller que les sessions live actives).
  - Réinitialiser `state.sessionDetail = null` au début de `openSessionDetail(target)` ; après `update-meta` réussi, mettre à jour `state.sessionTarget = sc.record.detail_slug || state.sessionTarget` avant de recharger le détail.
  - Supporter `state.metricsLimit` (incrément `+100` plafonné à `500` via action `metrics-load-more`) et la passerelle `open-live-session` depuis les cartes et le tiroir Historique.
- Dans `metrics_views_js.py` :
  - Ajouter le bouton compact « Ouvrir cockpit » sur `_renderSessionCard` et `_populateSessionSlideOver`.
  - Transmettre `label`/`detail_slug` sur l'action `update`, afficher un message explicatif lorsque `det.source === "history_fallback"` / `det.summary_only`, et afficher `records.length / total_matching`, la bannière `truncated` et le bouton « Charger plus ».

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/widget_html.py`, `plugin/mcp/server.py`, `plugin/dashboard/*` (traités en Vague 2).

## Ancres exactes
- `plugin/mcp/ui/views_js.py::VIEWS_JS (~L5-L527)` — *compaction JS sans changer le comportement pour libérer ~5–6 KiB sous `< 150 KiB`*
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L5-L134)` — *styles compacts bandeau `archive-only`, bouton retour session, pagination*
- `plugin/mcp/ui/live_views_js.py::_renderLiveToolbar (~L43-L66)` — *`<optgroup>` Actives/Récentes/Archivées, libellés label·projet·date, bouton « Session courante »*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L142-L199)` — *badge `Archivée` / bandeau `Archive seule — transcript purgé`, `live-dot idle`, bouton `Mettre à jour`*
- `plugin/mcp/ui/metrics_views_js.py::_populateSessionSlideOver (~L150-L203)` — *bouton « Ouvrir cockpit », notice `history_fallback`, `update` avec `label`/`detail_slug`*
- `plugin/mcp/ui/metrics_views_js.py::_renderSessionCard (~L225-L253)` — *bouton « Ouvrir cockpit » sur la carte*
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsSessions (~L281-L295)` — *compteur `X / Y`, bannière `truncated` et bouton « Charger plus »*
- `plugin/mcp/ui/app_js.py::openSessionDetail (~L131-L135)` — *reset `state.sessionDetail = null` avant fetch*
- `plugin/mcp/ui/app_js.py::dispatchMetricsCliAction (~L141-L160)` — *mise à jour `state.sessionTarget` après `update-meta`*
- `plugin/mcp/ui/app_js.py::renderActiveView (~L211-L223)` — *anti-destruction `<select id="g-live-session">` si focus ou options inchangées + auto-pause polling sur session archivée/purgée + actions `live-reset-session`, `open-live-session`, `metrics-load-more`*
- `tests/test_ui_live_and_charts.py` — *assertions budget `< 153 600` o, `0` `innerHTML`, `<optgroup>`, bandeau `archive-only`, bouton retour, pagination & passerelle cockpit*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- `len(render_dashboard_html().encode("utf-8")) < 153_600` (`150 KiB` strict).
- Zéro occurrence dans le HTML rendu de `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt`.
- Thème clair/sombre SEP-1865 intact (`--g-*` vars uniquement).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `render_dashboard_html()` reste strictement `< 153 600` octets et sans chaîne interdite CSP.
- [ ] `#g-live-session` regroupe les sessions en `<optgroup>`, affiche label·projet·date et bouton « Session courante », et gère proprement `archived` / `archive_only` sans polling actif ni destruction du `<select>` ouvert.
- [ ] `openSessionDetail` réinitialise le détail précédent, `update-meta` suit le nouveau `detail_slug`, l'Historique affiche `X / Y` + « Charger plus » et permet d'ouvrir toute session dans le cockpit Live.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
