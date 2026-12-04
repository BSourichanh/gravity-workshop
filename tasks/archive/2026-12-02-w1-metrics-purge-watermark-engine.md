# Task — `gravity-metrics` : Moteur de purge, watermark `cleared_before` et anti-résurrection

- **Task ID :** `TASK-UX-19`
- **Spec ID :** `SPEC-UX-08`
- **Spec source :** `specs/2026-12-02-dashboard-metrics-purge.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Purge Engine & Live Watermark Filter`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Implémenter dans le cœur stockage de `gravity-metrics` :
1. La persistance atomique et verrouillée de `<store_dir>/purge_state.json` (`cleared_before`, `cleared_before_epoch`, `suppressed_cids` plafonné à `500`).
2. La fonction `apply_purge(scope, *, store_dir=None, brain_dir=None, now_epoch=None)` gérant 4 portées (`history`, `pending`, `ignored`, `all`), le nettoyage confiné de `reports/*.{json,md,html}` et `$GRAVITY_HOME/signals/session-metrics/*.json` (sans toucher `gravity_shared/` ni `~/.gemini/antigravity/brain/`).
3. L'anti-résurrection sur `apply_remove` (enregistrer le `cid` dans `suppressed_cids` + rafraîchir/supprimer le signal projet correspondant), la levée de suppression sur `apply_record`/`start_capture`/`unignore`, et le filtrage de `list_pending_sessions` via `cleared_before_epoch` et `suppressed_cids`.

## Décisions figées
- `purge_state.json` vit directement sous `<store_dir>` (`$GRAVITY_METRICS_HOME/purge_state.json`) avec verrou `purge_state.lock` (`state_file_lock` + `_atomic_write_json`), schéma `{"schema_version": 1, "cleared_before": "<ISO-UTC>|null", "cleared_before_epoch": <float>|null, "suppressed_cids": {cid: <float>}, "updated_at": "<ISO-UTC>"}`.
- Comparaison haute précision via `float` epoch (`cleared_before_epoch` avec fallback parsing ISO `cleared_before` si absent) : une session non active (`cap_entry is None and last_status != "RUNNING"`) est masquée si `max(mtime, last_ts_epoch) <= cutoff` et réapparaît dès que `max(mtime, last_ts_epoch) > cutoff`.
- Portées `apply_purge` (*fail-closed* si `scope` invalide) :
  - `history` : enregistre les `conversation_id` existants de `history.jsonl` dans `suppressed_cids` (`now_epoch`), vide `data/history.jsonl`, purge `reports/*.{json,md,html}`, régénère `METRICS.md`, purge `$GRAVITY_HOME/signals/session-metrics/*.json` (`_signal_bus.resolve_signals_dir`, `SLUG_RE`, `_path_safety`, `_file_lock`).
  - `pending` : supprime de `active_captures.json` les captures orphelines (`brain/<cid>` absent) et non-running (`last_status != "RUNNING"`), puis pose `cleared_before`/`cleared_before_epoch = now_epoch` (en élaguant les `suppressed_cids <= now_epoch`).
  - `ignored` : enregistre les `cid` ignorés dans `suppressed_cids` (`now_epoch`) puis vide `ignored.json`.
  - `all` : exécute `history` + vide `active_captures.json`, `ignored.json`, `session_meta.json` + pose `cleared_before`/`cleared_before_epoch = now_epoch` et `suppressed_cids = {}`.
- Ne jamais modifier `gravity_shared/` ni écrire dans `~/.gemini/antigravity/brain/`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/lifecycle.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `plugin/metrics/milestone_analyzer.py` *(code)*
  - `tests/test_purge_and_watermark.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/scripts/dashboard_provider.py`, `plugin/scripts/cli.py`, `plugin/config/module.json` *(couverts par `TASK-UX-21` en Vague 2)*, `plugin/_shared/`.

## Ancres exactes
- `plugin/metrics/lifecycle.py::state_file_lock (~L29-L51)` — *ajouter `PURGE_STATE_FILENAME = "purge_state.json"`, `load_purge_state`, `save_purge_state`, `record_suppressed_cid`, `record_suppressed_cids`, `clear_suppressed_cid`, et helpers atomiques `clear_active_captures`, `clear_ignored_sessions`, `clear_session_meta` + appel `clear_suppressed_cid` dans `start_capture` (`~L191-L259`) et `unignore_session` (`~L262-L320`).*
- `plugin/metrics/store.py::purge_session_details (~L150-L177)` & `apply_remove (~L576-L694)` — *ajouter `_purge_all_reports`, `_purge_session_signals`, `_refresh_or_remove_project_signal`, `PURGE_SCOPES = ("history", "pending", "ignored", "all")`, `apply_purge(...)`, l'anti-résurrection `record_suppressed_cid` + nettoyage signal projet dans `apply_remove`, et `clear_suppressed_cid` dans `apply_record`.*
- `plugin/metrics/milestone_analyzer.py::list_pending_sessions (~L635-L795)` — *charger `load_purge_state(eff_store)` et filtrer les candidats non actifs contre `cleared_before_epoch` et `suppressed_cids` (maintenir strictement `< 800 L`).*
- `tests/test_purge_and_watermark.py` — *couvrir les 4 portées `apply_purge`, `scope` invalide fail-closed, purge signaux confinée anti-symlink, anti-résurrection `apply_remove` avec `brain/<cid>` intact, réapparition post-purge (`mtime > cleared_before_epoch`), et `start_capture`/`apply_record`/`unignore` levant la suppression.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/_shared/` intact (`SHA-256`), confinement `_path_safety` + anti-symlink/jonction, verrous fail-closed `_file_lock`, `milestone_analyzer.py < 800 L`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `purge_state.json` atomique + verrouillé, cap `500` sur `suppressed_cids`, `brain/` strictement RO.
- [ ] `apply_purge` couvre `history`, `pending`, `ignored`, `all` et rejette tout `scope` invalide (fail-closed).
- [ ] `apply_remove` empêche la résurrection dans `list_pending_sessions` quand `brain/<cid>` existe encore et met à jour/supprime le signal projet.
- [ ] `list_pending_sessions` masque les sessions `<= cleared_before_epoch` / supprimées et conserve les sessions actives ou modifiées strictement après la purge.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `milestone_analyzer.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
