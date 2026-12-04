# Task — `gravity` : Durcissement filtrage Gravity-only en Live

- **Task ID :** `TASK-UX-16`
- **Spec ID :** `SPEC-UX-06`
- **Spec source :** `specs/archive/2026-12-01-dashboard-gravity-only-hardening.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-5`, `AC-6`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Durcissement Gravity-only Dashboard`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Suite à `SPEC-UX-05`, plusieurs failles persistent dans `../gravity/plugin/dashboard/providers/live_sessions.py` et `live_provider.py` : (1) les sous-agents contournent `child_cids` via `candidates_by_cid` et `recent_arch_entries` dans `archived_roots` ; (2) les parents non-Gravity court-circuitent la collecte des enfants ; (3) les entrées archivées non-Gravity (`window_mode="full_conversation"`, `user_inputs=0` ou sans `"gravity"` dans `features_used`) remontent sans contrôle ; (4) les commandes consultatives `/gravity-architect` et `/gravity-workflow` matchent encore ; (5) une conversation archivée réutilisée par un tour non-Gravity re-bascule en `Récentes` ; (6) lorsque `selected is None`, `live_provider.py` appelle le SPI `workflow` avec `ws=""`, remontant le workspace le plus récent (même non-Gravity).

## Décisions figées
- Décision 1 (`AC-1`) : Dans `is_gravity_session_prompt`, exclure `/gravity-architect` nu et ses sous-commandes consultatives `{"init", "add", "sync", "status", "archive", "audit", "help"}`, ainsi que `/gravity-workflow` nu et ses sous-commandes consultatives `{"status", "evals", "init", "help"}` (même précédées de préfixes `{"evo", "quick", "standard", "deep", "--no-verify", "unsafe", "slow", "fast"}`). Préserver `True` pour `/gravity-workflow quick|standard|deep|evo` sans autre token, `/gravity-bridge*` et `/gravity init`.
- Décision 2 (`AC-2`) : Dans `discover_brain_sessions`, collecter `strong_ids` (`subagents/` + `swarm/members.json`) avant les skips `within_48h`/`is_gravity`, construire `candidates_by_cid` depuis `roots` (non `candidates`), ignorer `rcid in child_cids` dans `recent_arch_entries`, et filtrer `recent_arch_entries` / `is_known_gravity` via `is_archived_record_gravity(rec)` (rétro-compatible si métadonnées absentes).
- Décision 3 (`AC-3`) : Ajouter `transcript_has_gravity_cmd_after(path, *, after_epoch=None, after_step=None)` et l'utiliser uniquement si `rcid not in active_captures` et `hist[0] == "archived"` avec `mtime_ns / 1e9 > hist[1] + 60.0` ; ne jamais modifier la structure ou le court-circuit de `_GRAVITY_SESSION_CACHE` dans `live_provider.py`.
- Décision 4 (`AC-5`) : Dans `live_provider.py::get_live_session_state`, si `selected is None`, définir `allow_wf_state = bool(ws.strip())`, sans modifier le cas `selected is not None` (`effective_ws == ""`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_sessions.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/live_progress.py` (`796 L`), `shared/gravity_shared/`, `plugin/mcp/ui/*`.

## Ancres exactes
- `plugin/dashboard/providers/live_sessions.py::is_gravity_session_prompt (~L20-L38)` — *exclure `/gravity-architect` nu + consultatifs (`init|add|sync|status|archive|audit|help`) et `/gravity-workflow` nu + préfixes + consultatifs (`status|evals|init|help`), préserver `/gravity-workflow quick|standard|deep|evo`, `/gravity-bridge*`, `/gravity init`*
- `plugin/dashboard/providers/live_sessions.py::is_candidate_archived (~L70-L85)` — *ajouter `is_archived_record_gravity(rec)` (`False` si `user_inputs == 0` ou si `features_used` liste explicite sans `"gravity"` et `window_mode != "gravity_session"`, `True` si absent) et `transcript_has_gravity_cmd_after(path, *, after_epoch=None, after_step=None)` (symlink-safe, vérifiant `step_index > after_step` ou `created_at > after_epoch`)*
- `plugin/dashboard/providers/live_sessions.py::discover_brain_sessions (~L205-L267)` — *collecter `child_cids`/`strong_child_cids`/`edges` avant les skips `within_48h`/`is_gravity`, filtrer `recent_arch_entries` et `is_known_gravity` via `is_archived_record_gravity` + `rcid not in child_cids`, construire `candidates_by_cid` depuis `roots`, et maintenir `archived=True` si réouverte après archive sans commande Gravity post-archive*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L581-L596)` — *fixer `allow_wf_state = bool(ws.strip())` quand `selected is None`, sans altérer `_GRAVITY_SESSION_CACHE` ni le cas `selected is not None`*
- `tests/test_live_and_metrics_actions.py (~L1250-L1410)` — *tester exclusions consultatives `/gravity-architect` & `/gravity-workflow`, préservation `/gravity-workflow quick`, non-réinjection d'un sous-agent dans `archived_roots`, filtrage `is_archived_record_gravity` (`user_inputs=0` / sans `"gravity"`), et conservation en `archived` lors d'un tour non-Gravity post-archive (tout en préservant `test_gravity_only_live_filtering_prompt_classifier_cache_and_explicit_hit`)*
- `tests/test_dashboard_providers.py (~L894-L950)` — *tester que `selected is None` + `ws == ""` n'appelle pas le SPI `workflow`, tout en préservant `test_live_meta_and_workflow_ttl_and_since_signature_cache` (`selected is not None`)*
- `CHANGELOG.md` — *entrée `Fixed` sous `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L`, 0 modification de `live_progress.py`, `_shared/` ou `mcp/ui/*`, lecture seule stricte sur `brain/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : `/gravity-architect` & `/gravity-workflow` consultatifs/nus exclus ; `/gravity-workflow quick|standard|deep|evo`, `/gravity-bridge*` et `/gravity init` préservés.
- [ ] `AC-2` : Sous-agents jamais réinjectés dans `archived_roots`, parents non-Gravity collectent leurs `child_cids`, archives non-Gravity/`0 USER_INPUT` filtrées avec rétro-compatibilité mocks.
- [ ] `AC-3` : Tour non-Gravity post-archive ne remet pas une session archivée dans `Récentes` ; `_GRAVITY_SESSION_CACHE` intact.
- [ ] `AC-5` : `selected is None` sans `ws` n'appelle pas le SPI `workflow`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
