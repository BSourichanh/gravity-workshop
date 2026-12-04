# Task — `gravity-architect` : Isolation projet/`tempdir` pour auto-clôture Metrics

- **Task ID :** `TASK-UX-12`
- **Spec ID :** `SPEC-UX-03`
- **Spec source :** `specs/2026-11-30-session-capture-and-live-phases.md`
- **Acceptance Criteria Covered :** `AC-7`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fiabilisation capture & phases live`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Lors de l'exécution de `tests/test_sync_tracking.py` (ou de toute synchro sur un répertoire temporaire), `sync_tracking.run_sync(..., ack_editorial=True)` sans `gemini_home` appelle `_maybe_close_gravity_metrics` sur le store réel `~/.gemini/gravity/metrics`. Comme `_resolve_metrics_cid` autorise un fallback singleton cross-projet (`len(valid) == 1`), un atelier temporaire `tmp*` peut clôturer prématurément la vraie session active sous un faux projet. De plus, `_is_cid_sealed` lit `history.jsonl` à la racine du store au lieu de `data/history.jsonl`.

## Décisions figées
- Décision 1 : Interdire tout repli cross-projet dans `_resolve_metrics_cid` lorsqu'une capture porte un `project` non vide différent de `workspace_name` (correspondance insensible à la casse ; le repli singleton reste limité aux captures sans `project`).
- Décision 2 : Bloquer en no-op silencieux `_maybe_close_gravity_metrics` lorsque `gemini_home is None` et `concept_root` réside sous `tempfile.gettempdir()` sans override `GRAVITY_METRICS_HOME`/`GRAVITY_HOME` pointant lui aussi vers un répertoire temporaire.
- Décision 3 : Vérifier `(store_dir / "data" / "history.jsonl", store_dir / "history.jsonl")` dans `_is_cid_sealed` et isoler `gemini_home` dans `tests/test_sync_tracking.py`.

## Périmètre (`1` fichier code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/scripts/sync_tracking.py` *(code)*
  - `tests/test_architect_auto_close_and_phases.py` *(test, non-code)*
  - `tests/test_sync_tracking.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/dashboard_provider.py`, `plugin/core/*`, `plugin/_shared/*`.

## Ancres exactes
- `plugin/scripts/sync_tracking.py::_resolve_metrics_cid (~L167-L176)` — supprimer le fallback cross-projet `or (valid if len(valid) == 1 else [])` quand une capture possède un `project` non vide différent de `workspace_name` (match strict insensible à la casse sur `project == workspace_name`, fallback singleton autorisé uniquement pour une capture sans `project`).
- `plugin/scripts/sync_tracking.py::_is_cid_sealed (~L178-L188)` — inspecter `(store_dir / "data" / "history.jsonl", store_dir / "history.jsonl")` (priorité au chemin canonique `data/history.jsonl`, repli rétrocompatible `history.jsonl`).
- `plugin/scripts/sync_tracking.py::_maybe_close_gravity_metrics (~L190-L208)` — refuser en no-op silencieux si `gemini_home is None` et `concept_root` est sous `tempfile.gettempdir()` sans override `GRAVITY_METRICS_HOME`/`GRAVITY_HOME` explicite vers un chemin temporaire.
- `tests/test_sync_tracking.py (~L851-L856)` — passer `gemini_home=root / ".gemini"` aux appels `run_sync(..., ack_editorial=True)` pour garantir l'isolation complète du `~/.gemini` réel.
- `tests/test_architect_auto_close_and_phases.py (~L58-L105)` — tester : (1) une capture active d'un autre projet (`project="gravity-workshop"`) n'est JAMAIS clôturée par un atelier `tmp70h9mjpb`, (2) `_is_cid_sealed` détecte `store_dir / "data" / "history.jsonl"` et passe `--update-sealed`, (3) le garde-fou `tempfile.gettempdir()` bloque la clôture sur le store global par défaut.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé.
- Silence best-effort strict de `_maybe_close_gravity_metrics` (aucune exception ni sortie stderr/stdout).
- Git & versioning réservés au chef d'orchestre uniquement (zéro `git commit`/`push`/`tag` dans le worktree).

## Critères d'acceptation & Vérifications obligatoires
- [x] `AC-7` : Aucune clôture cross-projet (`_resolve_metrics_cid`), détection canonique `data/history.jsonl` (`_is_cid_sealed`), garde-fou `tempfile.gettempdir()` dans `_maybe_close_gravity_metrics`, et isolation `gemini_home` dans `tests/test_sync_tracking.py`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [x] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
