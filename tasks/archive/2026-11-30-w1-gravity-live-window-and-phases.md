# Task — `gravity` : Fenêtrage `start_step` & ventilation 4 phases Live

- **Task ID :** `TASK-UX-10`
- **Spec ID :** `SPEC-UX-03`
- **Spec source :** `specs/2026-11-30-session-capture-and-live-phases.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fiabilisation capture & phases live`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Le Cockpit Live de `gravity` lit actuellement `transcript.jsonl` depuis le step `0` et attribue 100 % des tokens du coordinateur (`root`) à la seule `current_phase`, ce qui démarre une nouvelle capture sur une conversation réutilisée directement en `Validation` avec les anciens workers et laisse `Conception`/`Planification` à `0`. Cette tâche isole strictement la fenêtre `[start_step..]` d'après `active_captures.json`, durcit la détection Conception/Planification avec garde-fou anti-saut Validation, et ventile incrémentalement les tokens et durées du coordinateur sur les 4 phases via un module pur `live_phases.py`.

## Décisions figées
- Décision 1 : Extraire le domaine pur de classification et ventilation par step dans `plugin/dashboard/providers/live_phases.py` (`< 220 L`) afin de garder `live_provider.py` et `live_progress.py` sous `800 L`.
- Décision 2 : Respecter strictement `start_step` et `started_at` d'`active_captures.json` dans `live_provider.py` et `discover_live_tree`, en incluant `start_step` dans `sig_parts` et en isolant `detail_slug`/`recorded`/`swarm_title`/`goal_title` de toute session archivée précédente.
- Décision 3 : Conserver la rétrocompatibilité totale de `build_live_phases` et `resolve_session_phases` lorsque `root_phase_metrics` n'est pas fourni (`None`).

## Périmètre (`3` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_phases.py` *(code, nouveau module pur `< 220 L`)*
  - `plugin/dashboard/providers/live_provider.py` *(code, `< 800 L`)*
  - `plugin/dashboard/providers/live_progress.py` *(code, `< 800 L`)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*`, `plugin/dashboard/api.py`, `shared/gravity_shared/*`, `plugin/scripts/validate.py`.

## Ancres exactes
- `plugin/dashboard/providers/live_phases.py::classify_write_phase (~L1-L220)` *(nouveau)* — helpers purs : `classify_write_phase`, `classify_tool_phase`, `classify_user_input_phase`, `update_root_phase_acc` (ventilation incrémentale par step avec garde-fou anti-saut Validation : ne passe `validation` que si `production` atteinte ou `--ack-editorial`), `apply_phase_buckets`.
- `plugin/dashboard/providers/live_provider.py::_new_transcript_acc (~L144-L155)` & `_apply_transcript_obj (~L237-L283)` — déléguer la classification phase à `live_phases`, accumuler `phase_metrics` par phase pour le root (`tokens`, `useful_tokens`, `llm_calls`, `duration_s` capé à `120s` par delta).
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L661-L777)` — lire `window_start_step` / `window_started_at` depuis `sel_cap`, fenêtrer la lecture du transcript racine sur `step_index >= window_start_step` (sans casser le cache incrémental quand `window_start_step == 0`), inclure `window_start_step` dans `sig_parts`, isoler `detail_slug`/`recorded`/`swarm_title`/`goal_title` de toute session archivée précédente quand `sel_cap` ouvre une nouvelle fenêtre, et passer `window_start_step`/`window_started_at` à `discover_live_tree` et `root_phase_metrics` à `resolve_session_phases`.
- `plugin/dashboard/providers/live_progress.py::_discover_node_children (~L280-L319)` & `discover_live_tree (~L322-L393)` — extraire `spawnStepIndex` des fichiers `subagents/*.json` et filtrer les enfants directs antérieurs à `window_start_step` / `window_started_at`.
- `plugin/dashboard/providers/live_progress.py::build_live_phases (~L572-L643)` & `resolve_session_phases (~L645-L654)` — accepter `root_phase_metrics: Optional[dict[str, dict[str, Any]]] = None` ; ventiler `tokens`/`useful_tokens`/`duration_s`/`agents` du root par phase quand fourni (repli 100 % rétrocompatible sinon).
- `tests/test_live_phases.py (~L241-L262)` — adapter l'assertion `st1` sur la ventilation par step du root (`conception` + `planification` non nuls, `sum(useful_tokens) == summary.useful_tokens`) et ajouter les tests dédiés : (1) nouvelle capture `start_step > 0` sur conversation déjà archivée (démarrage en `conception`, anciens workers exclus, `detail_slug` isolé, signature invalidée), (2) `/gravity-architect <instruction libre>` + `exit_plan_mode` + `validate.py` en diagnostic ne saute PAS en `validation`, (3) ventilation des 4 phases conserve les tokens Conception/Planification une fois en Production/Validation.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé dans les manifests.
- `live_phases.py < 220 L`, `live_provider.py < 800 L`, `live_progress.py < 800 L`, payload MCP `<= 450 KB`.
- Git & versioning réservés au chef d'orchestre uniquement (zéro `git commit`/`push`/`tag` dans le worktree).

## Critères d'acceptation & Vérifications obligatoires
- [x] `AC-1` : Capture active fenêtrée sur `start_step` (`live_provider.py` + `discover_live_tree`), signature invalidée sur `start_step`, et isolement complet d'une session archivée précédente sur la même conversation.
- [x] `AC-2` : Détection Conception (`/gravity-architect <instruction libre>`, `/gravity-workflow <instruction>`, `/grill-me`, `ask_question`, `specs/`) et Planification (`exit_plan_mode`, `update_steps`, `tasks/`, `waves.py`, `/plan`), avec garde-fou anti-saut Validation.
- [x] `AC-3` : Ventilation par step du coordinateur via `live_phases.py`, `sum(useful_tokens) == summary.useful_tokens`, et rétrocompatibilité `root_phase_metrics=None`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [x] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
