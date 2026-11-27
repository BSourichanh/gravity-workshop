# Task — `gravity-metrics` : Résolution `detail_slug`, purge lifecycle et `apply_remove` étendu

- **Task ID :** `TASK-MET-06a`
- **Spec ID :** `SPEC-MET-06`
- **Spec source :** `specs/2026-11-27-dashboard-delete-missing-metrics.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `d4d3863`)*
- **Vague :** `1`
- **Nom de vague :** `Socle Metrics & UI Dashboard`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger le moteur de suppression `gravity-metrics` afin que :
1. `resolve_session_index` retrouve aussi une session via son `detail_slug` (corrigeant `remove` et `update-meta` dès que `detail_slug != label`).
2. `lifecycle.py` fournisse `remove_session_meta` et `purge_lifecycle_state` sous verrou atomique.
3. `apply_remove` nettoie les états lifecycle (`active_captures.json`, `ignored.json`, `session_meta.json`) sans provoquer de résurrection (en respectant les sessions multi-fenêtres partageant un `conversation_id`), accepte `purge_state` et `if_exists` pour supprimer des entrées non présentes dans `history.jsonl`, tout en conservant le comportement strict de `cli.py remove` par défaut (nouveaux flags `--purge-state` et `--if-exists`).

## Décisions figées
- Décision 1 : `resolve_session_index` vérifie exact match sur `label`, `detail_slug` et `conversation_id`, puis fallback insensible à la casse sur `detail_slug`, `label` et préfixe d'UUID (préservant `ValueError` si ambigu).
- Décision 2 : Après suppression d'une ligne de `history.jsonl`, `apply_remove` ne purge `active_captures`/`ignored`/`session_meta` que si aucune autre entrée restante dans `history.jsonl` ne porte le même `conversation_id`.
- Décision 3 : Si la cible est absente de `history.jsonl` (ou historique vide) et `purge_state=True`, `apply_remove` purge les états lifecycle correspondants (via `conversation_id` explicite ou `target`) et les éventuels rapports confinés si `purge_reports=True` ; si rien n'est trouvé et `if_exists=True`, retourne un dict synthétique avec `already_absent=True` sans lever d'exception (`cli.py remove` reste strict sans `--if-exists`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/history.py` *(code, 1/5)*
  - `plugin/metrics/lifecycle.py` *(code, 2/5)*
  - `plugin/metrics/store.py` *(code, 3/5)*
  - `plugin/metrics/__init__.py` *(code, 4/5)*
  - `plugin/scripts/cli.py` *(code, 5/5)*
  - `tests/test_metrics.py` *(test, non-code)*
  - `tests/test_lifecycle_and_ux_v050.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/scripts/dashboard_provider.py` (traité en Vague 2 par `TASK-MET-06c`).

## Ancres exactes
- `plugin/metrics/history.py::resolve_session_index (~L276-L296)` — *ajouter la correspondance `rec.get("detail_slug")` (exacte puis case-insensitive) en plus de `label` et `conversation_id`*
- `plugin/metrics/lifecycle.py::load_session_meta (~L63-L128)` — *ajouter `remove_session_meta(conversation_id, *, store_dir=None) -> bool` et `purge_lifecycle_state(conversation_id, *, store_dir=None) -> Dict[str, bool]` verrouillés par `state_file_lock`*
- `plugin/metrics/store.py::apply_remove (~L442-L457)` — *étendre la signature avec `conversation_id: str = ""`, `purge_state: bool = False`, `if_exists: bool = False` ; nettoyer lifecycle (si dernier record du `cid`), purger orphelins lifecycle/rapports confinés, et retourner `already_absent` / `cleaned_sources` si `if_exists=True`*
- `plugin/metrics/__init__.py::__all__ (~L31-L42, ~L107-L187)` — *exporter `remove_session_meta` et `purge_lifecycle_state`*
- `plugin/scripts/cli.py::_cmd_remove (~L425-L440)` & `plugin/scripts/cli.py::build_parser (~L631-L643)` — *ajouter `--purge-state` et `--if-exists` à la sous-commande `remove`*
- `tests/test_metrics.py` — *couvrir `detail_slug` != `label`, purge lifecycle sans résurrection et multi-fenêtres*
- `tests/test_lifecycle_and_ux_v050.py` — *couvrir `purge_state`/`if_exists` et flags CLI `--purge-state` / `--if-exists`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `main`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `_shared/` intact, zéro régression sur `cli.py remove` strict sans `--if-exists`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `resolve_session_index` résout `detail_slug` même quand `detail_slug != label` (`remove` et `update-meta`).
- [ ] `apply_remove` nettoie `active_captures`, `ignored`, `session_meta` (sauf autre fenêtre active sur le même `cid`) et gère `purge_state` + `if_exists`.
- [ ] `cli.py remove` supporte `--purge-state` et `--if-exists` et reste strict par défaut.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
