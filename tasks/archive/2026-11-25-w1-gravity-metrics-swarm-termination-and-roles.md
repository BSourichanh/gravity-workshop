# Task — `gravity-metrics` : Terminaison propre `/swarm`, classification `reviewer` et worktrees `SessionStart`

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-audit-05-remediation.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Lors de l'audit `#05` (`b5f1b011-e0cf-45fa-9a37-91eedf399800`), `4/4` workers `/swarm` ayant livré `[done]` sur le board via `post_message` + `swarm_wait` ont été marqués à tort `INTERRUPTED` (`$2.0366`), et `Swarm Worker (dip-reviewer)` a été classé `build` au lieu de `verification` (`verification_to_build_cost_ratio = 0.0`). De plus, le repli Linux Snap des worktrees (`~/gravity-worktrees` / `GRAVITY_WORKTREE_BASE`) doit être ignoré par `SessionStart` pour éviter de polluer `session_meta.json`.

## Décisions figées
- Décision 1 : Dans `parse_agent_transcript`, suivre les steps `GENERIC` consécutifs postérieurs à `last_planner_resp` (`trailing_after_planner`, tous `status == "DONE"` et sans erreur shell) afin de valider la terminaison propre quand `last_planner_resp` invoque `finish` ou un outil terminal `/swarm` (`post_message` / `swarm_wait`), même avec `2` steps `GENERIC` finaux et même si `subagent_state == "SUBAGENT_STATE_KILLED"` après livraison complète.
- Décision 2 : Propager `subagent_state=node.get("subagent_state")` depuis `collect_run_metrics` vers `parse_agent_transcript` en gardant une valeur par défaut `None` rétrocompatible.
- Décision 3 : Dans `classify_agent`, évaluer le motif `reviewer|challenger|auditor` **avant** `worker|builder` afin que `Swarm Worker (dip-reviewer)` retourne `"verification"`.
- Décision 4 : Dans `_is_subagent_worktree`, reconnaître aussi `"/gravity-worktrees/"` et `"/worktrees/"` sur POSIX (en plus de `"/.gemini/antigravity/worktrees/"`).
- Décision 5 : Mettre à jour l'entrée `[Unreleased]` du changelog du dépôt en worktree (non-code).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus (`3` fichiers code + tests + changelog du dépôt) :**
  - `plugin/metrics/collector.py`
  - `plugin/metrics/pricing.py`
  - `plugin/hooks/session_start_metrics.py`
  - `tests/test_workflow_precision_v043.py`, `tests/test_metrics.py`, `tests/test_closure_and_pending_hygiene.py`
- **Exclu :** `plugin/skills/gravity-metrics/SKILL.md`, `plugin/mcp/`, `bridge.db`.

## Ancres exactes
- `plugin/metrics/collector.py::_has_finish_tool_call (~L1770-L1780)` — *généraliser ou compléter par `_has_clean_terminal_tool_call` (`finish`, `post_message`, `swarm_wait`)*
- `plugin/metrics/collector.py::parse_agent_transcript (~L2011-L2136, ~L2228-L2266)` — *accepter paramètre optionnel `subagent_state=None`, suivre `trailing_after_planner` (`GENERIC` `DONE` sans code shell != 0) et couvrir `PLANNER_RESPONSE(post_message/swarm_wait)` -> `N×GENERIC(DONE)`*
- `plugin/metrics/collector.py::collect_run_metrics (~L2858-L2871)` — *passer `subagent_state=node.get("subagent_state")`*
- `plugin/metrics/pricing.py::classify_agent (~L177-L196)` — *placer `reviewer|challenger|auditor` avant `worker|builder`*
- `plugin/hooks/session_start_metrics.py::_is_subagent_worktree (~L15-L19)` — *ignorer `/gravity-worktrees/` et `/worktrees/` sur POSIX*
- `tests/test_workflow_precision_v043.py::test_clean_termination_with_finish_and_mixed_tree (~L320-L483)` — *ajouter cas worker `/swarm` (`post_message` + `swarm_wait` -> `2× GENERIC DONE`, `SUBAGENT_STATE_KILLED`) -> `clean_termination=True` et cas réel interrompu -> `False`*
- `tests/test_metrics.py::TestCoreAndParsing.test_classify_agent_prioritizes_type_name (~L86-L97)` — *tester `classify_agent("worker", "Swarm Worker (dip-reviewer)") == "verification"`*
- `tests/test_closure_and_pending_hygiene.py::test_session_start_ignores_subagent_worktrees (~L271-L315)` — *couvrir `~/gravity-worktrees/...` et `.../worktrees/...` sur POSIX*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, encodage UTF-8 LF sans BOM, `0` fichier dans le workspace cible.
- Ne pas casser les cas existants `test_clean_termination_with_finish_and_mixed_tree` et `test_bridge_v030.py`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Worker `/swarm` terminé par `post_message`/`swarm_wait` + `2× GENERIC DONE` (même `SUBAGENT_STATE_KILLED`) a `clean_termination == True`.
- [ ] `Swarm Worker (dip-reviewer)` est classé `"verification"` et `Swarm Worker (core-builder)` reste `"build"`.
- [ ] `session_start_metrics.py` ignore `/gravity-worktrees/` et `/worktrees/`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, le résumé des tests ajoutés/passés, le résultat exact des vérifications (`validate.py --strict`, `unittest`) et la confirmation de l'entrée `CHANGELOG.md`.
