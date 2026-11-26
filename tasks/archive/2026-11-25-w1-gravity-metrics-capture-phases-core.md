# Task — `gravity-metrics` : Correctifs noyau capture, anti-fantôme & phases natives R1–R4

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-metrics-lifecycle-record-and-phases.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Corriger les 4 défauts noyau de capture et de détection de phases dans `gravity-metrics` :
- **R1 :** l'auto-start `/gravity-architect` démarre à `max(step_index)+1`, excluant le `USER_INPUT` courant et basculant en `custom` / `2_phases`.
- **R2 :** une session déjà enregistrée avec `start_step` décalé réapparaît en fantôme dans `pending` et risque un doublon au `--update`.
- **R3 :** depuis le retrait de Bridge, les sessions `/swarm` natives et éditions directes restent bloquées en `Conception`.
- **R4 :** la Phase 4 ignore `audit_ecosystem.py`, `ecosystem_install.py`, `git -C ... push`, les `CommandLine` JSON doublement quotées et `cli.py record|archive|add`.

## Décisions figées
- Conserver `status: "archived"` et `archived_at` intacts sur disque (`history.jsonl`, `reports/*.json`).
- Libellé du jalon final : `"Clôture / Enregistrée"`.
- Conserver `next_step_index_in_transcript()` inchangé pour `/gravity-metrics start` manuel ; ajouter `current_turn_start_step_in_transcript()` pour l'auto-start `/gravity-architect`.
- Accepter `record` + alias rétrocompatible `archive` et `--update` + alias `--update-sealed` dans le parseur slash et le hook `PreInvocation`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/metrics/lifecycle.py`, `plugin/hooks/pre_invocation_metrics.py`, `plugin/metrics/collector.py`, `plugin/metrics/history.py`, `plugin/metrics/store.py` + tests `unittest` associés.
- **Exclu :** `cli.py`, `formatters.py`, `markdown_report.py`, `mcp/`, `plugin/rules/AGENTS.md`, `SKILL.md` (vagues 2 et 3), faux positifs `SUBAGENT_STATE_KILLED`, autres dépôts.

## Ancres exactes
- `plugin/metrics/lifecycle.py::next_step_index_in_transcript (~L151-L177)` — *conserver tel quel et ajouter `current_turn_start_step_in_transcript` (scan arrière ignorant `SYSTEM_MESSAGE` finaux pour retourner `step_index` du dernier `USER_INPUT` non suivi d'un `PLANNER_RESPONSE`, repli `next_step_index_in_transcript`).*
- `plugin/hooks/pre_invocation_metrics.py::_maybe_auto_start_architect_capture (~L423-L464)` — *importer et appeler `current_turn_start_step_in_transcript` au lieu de `next_step_index_in_transcript` (`L446`).*
- `plugin/hooks/pre_invocation_metrics.py::_run_metrics_command (~L141-L420)` — *supporter `record` (alias `archive`), propager `update_sealed=bool(parsed.get("update"))` à `archive_conversation`/`record_session_metrics`, adopter le wording « Enregistrer / enregistrée / mise à jour ».*
- `plugin/hooks/pre_invocation_metrics.py::main (~L467-L525)` — *mettre à jour l'aide syntaxe erreur (`record` / `--update`).*
- `plugin/metrics/collector.py::_parse_metrics_flags (~L188-L253)` — *ajouter `--update` / `--update-sealed` (`update: bool`, `has_capture_flags=True`).*
- `plugin/metrics/collector.py::classify_metrics_prompt (~L266-L387)` — *accepter `head in ("record", "archive")` (et `_NON_CAPTURE_METRICS_SUBCOMMANDS`), propager `update` sur `stop`/`record`/`archive`/`capture`.*
- `plugin/metrics/collector.py::_extract_shell_command_str (~L665-L674)` — *désencapsuler proprement les `CommandLine` JSON doublement quotées.*
- `plugin/metrics/collector.py::_get_transcript_index (~L677-L819)` — *étendre `has_push_or_verif` (`audit_ecosystem.py`, `ecosystem_install.py`, regex `git\b.*\bpush\b`) ; ajouter `has_cli_record_or_archive`, `has_swarm_or_subagent_tool`, `has_direct_edit_tool` et `max_step_index`.*
- `plugin/metrics/collector.py::_segment_is_cli_self_archive (~L1721-L1774)` — *accepter sous-commande `record` en plus de `archive` et `add`.*
- `plugin/metrics/collector.py::_compute_session_milestones (~L2348-L2535)` — *activer 4 phases et `Production` via `/swarm`, `subagents` hors `research`/`planner`/`discovery`, `run_workflow` et éditions directes hors docs atelier (`specs/`/`tasks/`/`tracking/`), sans déclencher `Production` sur `research` seul ; détecter Phase 4 via `has_cli_record_or_archive` + `is_architect_archive` ; libellé `"Clôture / Enregistrée"`.*
- `plugin/metrics/collector.py::_load_archived_keys (~L3047-L3068)` — *exposer les fenêtres enregistrées par `conversation_id` pour matching tolérant.*
- `plugin/metrics/collector.py::_compute_pending_milestones (~L3078-L3152)` — *intégrer `subagent_children`, outil `swarm`, éditions directes hors docs atelier et `has_cli_record_or_archive` ; libellé `"Clôture / Enregistrée"`.*
- `plugin/metrics/collector.py::list_pending_sessions (~L3155-L3333)` — *déduplication tolérante `abs(rec_wstep - win_wstep) <= 2` pour éliminer tout fantôme ; découvrir `subagents/*.json` pour `_compute_pending_milestones`.*
- `plugin/metrics/history.py::to_session_record (~L61-L192)` — *conserver `status="archived"` et `archived_at` ; ajouter champs optionnels non-cassants `root_last_step_index` et `root_llm_calls`.*
- `plugin/metrics/history.py::find_archived_session (~L216-L247)` — *ajouter palier tolérant `abs(rec_wstep - window_start_step) <= 2`.*
- `plugin/metrics/history.py::upsert_session (~L284-L306)` — *aligner le remplacement in-place sur le matching tolérant (`abs(r_wstep - new_wstep) <= 2`) pour éviter tout doublon.*
- `plugin/metrics/store.py::record_session_metrics (~L100-L190)` — *préserver `label`/`project`/`note` et éviter les slugs orphelins lors d'une mise à jour ; libellé `"Clôture / Enregistrée"`.*
- `plugin/metrics/store.py::archive_conversation (~L193-L254)` — *lors de `update_sealed=True` sans `active_capture`, réutiliser la fenêtre de l'enregistrement existant (ou ré-ancrer à `<= 2` steps) sans glissement ni doublon.*
- `tests/test_hook.py`, `tests/test_closure_and_pending_hygiene.py`, `tests/test_lifecycle_and_ux_v050.py`, `tests/test_workflow_precision_v043.py`, `tests/test_metrics.py` — *adapter assertions `"Clôture / Archivé"` -> `"Clôture / Enregistrée"` et couvrir R1–R4 + `record`/`--update`.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM, LF strict, zéro fichier écrit dans le workspace cible.
- Validation stricte plugin et `unittest` 100 % verts avant passage à la vague 2.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `current_turn_start_step_in_transcript` capture l'ancre `USER_INPUT` en `PreInvocation` même suivi de `SYSTEM_MESSAGE`.
- [ ] Aucun fantôme dans `list_pending_sessions` et aucun doublon sur `upsert_session` avec écart `<= 2` steps.
- [ ] Progression 4 phases valide sur `/swarm`, `run_workflow`, éditions directes (hors docs atelier) et commandes Phase 4 (`audit_ecosystem.py`, `ecosystem_install.py`, `git -C ... push`, `cli.py record|archive`).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fichiers modifiés, résumé des tests ajoutés/passés et résultat exact des 3 vérifications ci-dessus (`<= 10` lignes).
