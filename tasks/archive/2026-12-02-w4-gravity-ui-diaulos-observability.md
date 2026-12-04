# Task — `gravity` : Observabilité Diaulos dans le Dashboard `Session` Live & `Historique`

- **Task ID :** `TASK-DIA-03`
- **Spec ID :** `SPEC-DIA-01`
- **Spec source :** `specs/2026-12-02-diaulos-observability.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `4`
- **Nom de vague :** `Dashboard Observabilité Diaulos`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-gravity-diaulos-shared-reader`, `2026-12-02-w3-metrics-diaulos-peer-metrics`, `2026-12-02-w3-gravity-ui-reliability-and-continuous`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Finaliser la chaîne d'observabilité Diaulos dans le Dashboard unifié : fusionner côté `live_provider.py` les compteurs transcript en direct avec l'état RO de `_shared/diaulos_reader.py`, et afficher conditionnellement l'encart **« Pairs Diaulos »** (`Session` Live) ainsi que la distinction `Tours humain` vs `Échanges pairs` (`Historique`), sans aucun encombrement visuel quand Diaulos n'est pas utilisé.

## Décisions figées
- L'encart **« Pairs Diaulos »** en `Session` Live est rendu **uniquement** lorsque `diaulos.available || peer_turns_total > 0` (`0` bruit visuel sur les sessions solo).
- Afficher les pairs actifs/distants, les compteurs `in`/`out`, et le badge d'avertissement **`Réponse attendue`** lorsque `pending_reply === true`.
- En `Historique` (`metrics_views_js.py`), distinguer `Tours humain` vs `Échanges pairs` et le détail par pair lorsque `peer_turns > 0`.
- `0` corps de message exposé, `0` `innerHTML`, budget HTML `<= 145 000 B`, `live_provider.py < 800 L`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `tests/test_live_diaulos_merge.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `shared/gravity_shared/diaulos_reader.py` *(Vague 1)*, `plugin/mcp/server.py`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::build_live_session_payload (~L293-L325)` — *fusionner les compteurs Diaulos du transcript live avec `_shared/diaulos_reader.py` (`peers/`, `inbox/`) sans corps de message*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L241-L295)` — *rendre l'encart conditionnel « Pairs Diaulos » et le badge `Réponse attendue`*
- `plugin/mcp/ui/metrics_views_js.py::renderMetrics (~L269-L330)` — *afficher `Tours humain` vs `Échanges pairs` et détail des pairs dans l'Historique*
- `tests/test_live_diaulos_merge.py` & `tests/test_ui_live_and_charts.py` — *tests fusion live + `~/.agent-bridge` absent/présent, badge `Réponse attendue`, masquage quand inactif, budget HTML `<= 145 000 B`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `0` écriture dans `~/.agent-bridge`, `0` `innerHTML`, HTML `<= 145 000 B`, `live_provider.py < 800 L`.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Quand `diaulos.available` est faux et `peer_turns_total == 0`, l'UI reste strictement inchangée (`0` encart Diaulos).
- [ ] Quand Diaulos est actif ou observé dans le transcript, l'encart affiche pairs, compteurs `in`/`out` et le badge `Réponse attendue` si `pending_reply` est vrai.
- [ ] HTML généré `<= 145 000 B`, `node --check` RC=0, tous tests passants.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
