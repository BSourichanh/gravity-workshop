# Task — `gravity-metrics` : Provider SPI-1 (`pending_sessions` aligné + `remove` idempotent)

- **Task ID :** `TASK-MET-06c`
- **Spec ID :** `SPEC-MET-06`
- **Spec source :** `specs/2026-11-27-dashboard-delete-missing-metrics.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-3`, `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `031f11c`)*
- **Vague :** `2`
- **Nom de vague :** `Intégration Provider SPI-1 Dashboard`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `main`
- **Dépendances :** `2026-11-27-w1-metrics-remove-lifecycle-cleanup`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Brancher `plugin/scripts/dashboard_provider.py` sur les nouvelles capacités de `TASK-MET-06a` et corriger la dérivation des sessions en attente :
1. Aligner `_derive_pending_states_ro` sur `list_pending_sessions(..., include_ignored=True)` lorsque `brain_dir` existe, en supprimant l'injection brute de `session_meta.json` (source des 141 faux positifs : sous-agents, sessions hors Gravity, anciens dossiers supprimés).
2. Ne remonter en orphelins (`brain_exists: False`, `orphan: True`) que les entrées `active_captures.json` et `ignored.json` dont `brain/<cid>` (ou `transcript.jsonl`) n'existe plus, afin que l'utilisateur puisse les voir et les supprimer depuis le Dashboard.
3. Faire passer `run_action("remove")` en mode complet et idempotent (`purge_state=True`, `if_exists=True`, `conversation_id=...`) pour supprimer aussi bien une session archivée (avec `detail_slug != label`), une capture orpheline, une session ignorée ou une entrée déjà absente, sans aucune résurrection.

## Décisions figées
- Décision 1 : Si `brain_dir` est introuvable/absent sur disque, conserver un repli sûr uniquement sur `active_captures | ignored | active_hist` (jamais `session_meta` brut), marqué `brain_exists: False, orphan: True` pour `active_captures`/`ignored`.
- Décision 2 : Inclure `_stat_token(brain_dir)` dans le calcul de `signature` de `get_metrics_view` pour invalider le cache `since_signature` lorsque des dossiers `brain/` apparaissent ou disparaissent.
- Décision 3 : Conserver la priorité de résolution dans `run_action("remove")` (`target` -> `conversation_id` -> `slug`) tout en transmettant `conversation_id` à `apply_remove` pour le nettoyage lifecycle des captures/ignorées.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/5)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** fichiers de `plugin/metrics/` (déjà traités par `TASK-MET-06a`).

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::_derive_pending_states_ro (~L201-L232)` — *s'appuyer sur `list_pending_sessions(..., include_ignored=True)` quand `brain_dir` existe + remonter uniquement les `active_captures` / `ignored_map` sans `brain/<cid>` avec `brain_exists=False, orphan=True` (0 `session_meta` brut)*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L268-L313)` — *recevoir `brain_dir: Optional[Path] = None`, inclure `_stat_token(brain_dir)` dans `sig`, passer `brain_dir` et `m_home` à `_derive_pending_states_ro`*
- `plugin/scripts/dashboard_provider.py::run_action (~L435-L476)` — *pour `remove`, appeler `apply_remove(..., conversation_id=..., purge_reports=bool(params.get("purge_reports", True)), purge_state=True, if_exists=True)` et retourner `already_absent` / `cleaned_sources`*
- `plugin/scripts/dashboard_provider.py::main (~L512-L535)` — *transmettre `brain_dir=brain_dir` à `get_metrics_view`*
- `tests/test_dashboard_provider.py` — *tester absence de pollution `session_meta`, présence des orphelins `active_captures`/`ignored` (`brain_exists=False`), suppression `detail_slug != label` sans résurrection dans `get_metrics_view`, et suppression idempotente d'un fantôme*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `main`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, budget payload `MAX_PAYLOAD_BYTES` respecté, `audits/code/` strictement exclu.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_metrics_view` ne remonte ni sous-agents, ni sessions non-Gravity, ni `session_meta` orphelins dans `pending_sessions`.
- [ ] `active_captures` et `ignored` sans `brain/<cid>` apparaissent avec `brain_exists: false` et `orphan: true`, et disparaissent après `run_action("remove")`.
- [ ] Supprimer une session archivée (`detail_slug != label`) présente aussi dans `session_meta` / `ignored` ne provoque aucune résurrection dans `get_metrics_view`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
