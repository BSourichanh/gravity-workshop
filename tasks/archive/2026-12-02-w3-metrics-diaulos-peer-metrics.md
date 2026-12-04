# Task — `gravity-metrics` : Séparation `user_turns` vs `peer_turns` & métriques Diaulos

- **Task ID :** `TASK-DIA-02`
- **Spec ID :** `SPEC-DIA-01`
- **Spec source :** `specs/2026-12-02-diaulos-observability.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `3`
- **Nom de vague :** `Métriques Diaulos & UI Fiabilité`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-gravity-diaulos-shared-reader`, `2026-12-02-w2-metrics-continuous-activity-mode`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger le biais de comptage des tours humains lors des sessions co-dev Diaulos : séparer les vrais messages humains (`user_turns`) des messages injectés `<bridge-message from="...">` (`peer_turns_in`), corréler les appels sortants `bridge.py send <dest>` (`peer_turns_out`), calculer `pending_reply` / `pending_peers` et `bridge_interruptions`, sans jamais stocker le contenu textuel des messages.

## Décisions figées
- Isoler l'extraction/corrélation Diaulos dans `plugin/metrics/diaulos_metrics.py` pour garder `transcript_index.py` et `dashboard_provider.py` strictement `< 800 L`.
- Normaliser chaque pair selon `kind` (`claude|agy|vibe|remote|ext`) et `address`, avec `in_count`, `out_count`, `last_in_ts`, `last_out_ts`.
- `pending_reply` vaut `True` lorsqu'au moins un pair a `last_in_ts > last_out_ts` (ou n'a jamais reçu de réponse après un message entrant).
- Rétrocompatibilité totale avec les entrées existantes de `history.jsonl` (valeurs par défaut si le champ `diaulos` est absent) et **0 corps de message stocké**.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/diaulos_metrics.py` *(code, nouveau module)*
  - `plugin/metrics/transcript_index.py` *(code)*
  - `plugin/metrics/collector.py` *(code)*
  - `plugin/metrics/markdown_report.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_diaulos_metrics.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/metrics/{store,lifecycle,milestone_analyzer,continuous_phases}.py`, `../gravity/*`.

## Ancres exactes
- `plugin/metrics/transcript_index.py::_get_transcript_index (~L274-L405)` — *classer `<bridge-message from="...">` hors `user_turns` et tracer `bridge.py send` via `diaulos_metrics.py` (garder `< 800 L`)*
- `plugin/metrics/collector.py::collect_run_metrics (~L143)` & payload `(~L543)` — *attacher le bloc optionnel `diaulos` (`user_turns`, `peer_turns_in`, `peer_turns_out`, `pending_reply`, `pending_peers`, `bridge_interruptions`, `peers`)*
- `plugin/metrics/markdown_report.py::render_session_detail_markdown (~L390-L500)` — *afficher `Tours humain` vs `Échanges pairs` et le tableau des pairs lorsque `peer_turns > 0` (`0` corps de message)*
- `plugin/scripts/dashboard_provider.py::build_metrics_payload (~L580+)` — *relayer le bloc `diaulos` dans les vues Historique et Détail session (`< 800 L`)*
- `tests/test_diaulos_metrics.py` — *couverture unitaire (transcript mixte humain + bridge, `pending_reply` vrai/faux, interruptions `[plan review due]`, compatibilité `history.jsonl` legacy, absence totale de corps de message)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"`, tous fichiers `< 800 L`, `0` corps de message ni secret persisté.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `user_turns` ne compte plus les messages `<bridge-message>` ; `peer_turns_in` et `peer_turns_out` sont exacts par pair.
- [ ] `pending_reply` passe à `False` dès qu'un `bridge.py send` postérieur répond au pair concerné.
- [ ] Aucun texte de message Diaulos n'apparaît dans `history.jsonl`, la payload SPI ou `reports/*.md`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes des fichiers édités (`< 800`), résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
