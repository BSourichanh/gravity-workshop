# Task — `gravity` : Propagation `brain_dir`, UI orphelins/suppression pending & refresh résilient

- **Task ID :** `TASK-GRV-06b`
- **Spec ID :** `SPEC-MET-06`
- **Spec source :** `specs/2026-11-27-dashboard-delete-missing-metrics.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`, `AC-6`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `cf48974`)*
- **Vague :** `1`
- **Nom de vague :** `Socle Metrics & UI Dashboard`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Mettre à jour la façade `dashboard/api.py`, le serveur MCP et l'interface web (`metrics_views_js.py`, `app_js.py`) dans `gravity` afin que :
1. `brain_dir` soit transmis à `get_metrics_state` pour permettre le filtrage réel des sessions en attente et la détection d'orphelins sans transcript.
2. Les cartes `À enregistrer` et `Ignorées` (`_renderPendingCard`) affichent un badge `Transcript absent` (et désactivent `Enregistrer`) si `brain_exists === false || orphan === true`, et proposent un bouton `Supprimer` avec confirmation inline (`renderInlineConfirm`).
3. Le slide-over d'une session déjà archivée ne propose plus `Ignorer` (source de résurrection fantôme), et `dispatchMetricsCliAction` rafraîchit proprement l'état après `remove` (y compris sur erreur d'état obsolète).

## Décisions figées
- Décision 1 : Dans `run_metrics_cli_action`, si `target` contient des caractères rejetés par `_SAFE_TARGET_RE` (ex. espace dans un label), replier sur `conversation_id` ou `slug` valide plutôt que d'échouer prématurément.
- Décision 2 : Dans `_renderPendingCard`, autoriser `Supprimer` (`ask-remove-session` + confirmation inline `renderInlineConfirm`) lorsque `item.brain_exists === false || item.orphan === true || isIgnored || item.active_capture`.
- Décision 3 : Zéro `innerHTML`, DOM pur uniquement, taille bundle UI `< 150 KiB`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/api.py` *(code, 1/4)*
  - `plugin/mcp/server.py` *(code, 2/4)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code, 3/4)*
  - `plugin/mcp/ui/app_js.py` *(code, 4/4)*
  - `tests/test_metrics_provider_pending.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** modification de `../gravity-metrics`.

## Ancres exactes
- `plugin/dashboard/api.py::get_metrics_state (~L58-L90)` — *accepter `brain_dir: Optional[Path] = None` et le transmettre dans `ctx` à `invoke_dashboard_provider`*
- `plugin/dashboard/api.py::run_metrics_cli_action (~L134-L191)` — *replier sur `conversation_id` ou `slug` passant `_SAFE_TARGET_RE` si `target` est invalide*
- `plugin/mcp/server.py::_handle_get_metrics_state (~L301-L325)` — *passer `brain_dir=ctx.get("brain_dir")` à `api.get_metrics_state`*
- `plugin/mcp/ui/metrics_views_js.py::_populateSessionSlideOver (~L263-L300)` — *retirer le bouton `Ignorer` pour les sessions déjà archivées*
- `plugin/mcp/ui/metrics_views_js.py::_renderPendingCard (~L476-L494)` — *badge `Transcript absent` + désactivation `Enregistrer` si `brain_exists === false || orphan === true`, ajout bouton `Supprimer` (`ask-remove-session`) + `renderInlineConfirm` in-place*
- `plugin/mcp/ui/app_js.py::dispatchMetricsCliAction (~L140-L154)` & `plugin/mcp/ui/app_js.py::CLICK_HANDLERS (~L242-L245)` — *fermer/rafraîchir après `remove` (même sur état obsolète) et supporter la confirmation inline sur les cartes pending/ignored*
- `tests/test_metrics_provider_pending.py` — *couvrir `brain_dir` dans `ctx` côté MCP/API*
- `tests/test_live_and_metrics_actions.py` — *couvrir le repli de cible sur `conversation_id` / `slug` dans `run_metrics_cli_action`*
- `tests/test_ui_live_and_charts.py` — *couvrir le rendu DOM `Transcript absent` / `Supprimer`, confirmation inline, masquage `Ignorer` et rafraîchissement*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `main`, 100 % stdlib Python 3.10+, zéro `innerHTML`, bundle UI `< 150 KiB`, `_shared/` synchronisé (`sync_shared.py --check`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_metrics_state` propage `brain_dir` via `ctx` vers le provider SPI-1.
- [ ] Les cartes pending/ignored orphelines affichent `Transcript absent`, désactivent `Enregistrer` et permettent `Supprimer` avec confirmation inline ; les sessions archivées ne montrent plus `Ignorer`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
