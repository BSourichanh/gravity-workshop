# Task — `gravity` : Bootstrap UI Immédiat, Sélection `session_key` & Bascule Vue Complète

- **Task ID :** `TASK-UX-14`
- **Spec ID :** `SPEC-UX-04`
- **Spec source :** `specs/archive/2026-12-01-dashboard-startup-live-subagents.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-5`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `2`
- **Nom de vague :** `Dashboard UI Bootstrap & Subagent Toggle`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-01-w1-gravity-live-sessions-and-full-toggle`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Finaliser la correction côté UI SEP-1865 de `gravity` pour supprimer le délai au démarrage sans `tool-result`, permettre la sélection des runs archivés sur conversation réutilisée par `session_key`, et exposer la transparence/bascule des sous-agents hors fenêtre tout en restant sous le plafond strict `135 000 B` du bundle HTML (`render_dashboard_html()` actuellement à `134 880 B`, marge `120 B`).

## Décisions figées
- Décision 1 : Dans `app_js.py::initBridge` / `loadOverview`, lorsque `fallbackTimer` déclenche `loadOverview(false)`, la complétion appelle `ensureActiveTabLoaded(false)` si la vue active n'est pas encore chargée (`retry-toast` sur `loadOverview` reste intact).
- Décision 2 : Dans `live_views_js.py::_fillLiveSelect`, identifier les options via `s.session_key || s.conversation_id` (et `sel.session_key || sel.conversation_id` pour `selCid`).
- Décision 3 : Maintenir `state.liveUi.fullConversation` à `false` par défaut, le transmettre dans `loadLiveSession`, le basculer via `CLICK_HANDLERS["toggle-live-full"]` et le réinitialiser à `false` lors d'un changement `g-live-session`, `live-reset-session` ou `open-live-session`.
- Décision 4 (**Invariant critique budget HTML**) : Maintenir `len(render_dashboard_html().encode("utf-8")) <= 135_000` (réutiliser au besoin les alias `_ed`, `_es`, `_eb`, `_a` déjà injectés par `widget_html.py`, ou compacter des libellés redondants dans `live_views_js.py`/`app_js.py`).

## Périmètre (`2` fichiers code `<= 5`)
- **Inclus :**
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/mcp/widget_html.py` (sauf nécessité absolue hors périmètre — privilégier le compactage direct dans `app_js.py`/`live_views_js.py`), autres dépôts `gravity*`.

## Ancres exactes
- `plugin/mcp/ui/app_js.py::loadOverview (~L152-L155)` — *supporter l'enchaînement `ensureActiveTabLoaded(false)` après résolution de `loadOverview(false)` depuis le bootstrap sans `tool-result`*
- `plugin/mcp/ui/app_js.py::initBridge (~L425-L443)` — *ajouter `fullConversation:false` dans `state.liveUi`, déclencher `ensureActiveTabLoaded(false)` après `loadOverview(false)` sur `fallbackTimer`, passer `full_conversation:Boolean(state.liveUi.fullConversation)` dans `loadLiveSession`*
- `plugin/mcp/ui/app_js.py::CLICK_HANDLERS (~L323-L333)` — *ajouter `toggle-live-full`, réinitialiser `fullConversation=false` dans `live-reset-session`, `open-live-session` et sur changement `g-live-session` (`~L390-L393`)*
- `plugin/mcp/ui/live_views_js.py::_fillLiveSelect (~L55-L89)` — *utiliser `s.session_key||s.conversation_id` et `sel.session_key||sel.conversation_id` comme clé de sélection et `_liveSessKey`*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L232-L281)` — *afficher le bandeau/bouton compact `toggle-live-full` quand `sel.hidden_subagents_count>0` (`+N sous-agent(s) hors fenêtre` → `Tout afficher`) ou `sel.full_conversation && sel.start_step>0` (`Vue complète` → `Fenêtre courante`)*
- `tests/test_ui_live_and_charts.py` — *tester bootstrap `fallbackTimer -> loadOverview -> loadLiveSession`, sélection par `session_key`, bandeau `hidden_subagents_count` + clic `toggle-live-full` et maintien `html_bytes <= 135000`*
- `CHANGELOG.md` — *compléter l'entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Zéro `innerHTML`, 100 % DOM pur (`el(...)`, `_ed`, `_es`, `_eb`, `_a`), UTF-8 sans BOM / LF.
- Budget strict : `len(render_dashboard_html().encode("utf-8")) <= 135000` (`validate.py --strict` et `test_ui_live_and_charts.py` ne doivent émettre ni erreur ni avertissement `135000`).
- Aucun test UI existant dans `tests/test_ui_live_and_charts.py` ne doit être relâché.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Bootstrap sans `tool-result` déclenche `loadOverview(false)` puis immédiatement `ensureActiveTabLoaded(false)` (`AC-1`).
- [ ] Sélecteur `g-live-session` sélectionne distinctement les entrées par `session_key || conversation_id` (`AC-2`).
- [ ] Bandeau compact `+N sous-agent(s) hors fenêtre` + bouton `toggle-live-full` fonctionnels avec reset au changement de session (`AC-3`).
- [ ] `render_dashboard_html() <= 135 000 B` avec `0` warning `validate.py --strict` (`AC-5`).
- [ ] Entrée `[Unreleased]` complétée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest tests/test_ui_live_and_charts.py tests/test_mcp_server.py tests/test_validate.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
