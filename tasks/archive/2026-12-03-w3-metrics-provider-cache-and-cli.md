# Task — `gravity-metrics` : Cache Provider, Visibilité `active_captures` & `cli.py inspect`

- **Task ID :** `TASK-UX-11-W3A`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-4`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `3`
- **Nom de vague :** `Provider Cache, CLI & UI Efficacité Token`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w2-metrics-token-efficiency-engine`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger l'invisibilité des sessions actives réouvertes dans `gravity-metrics` (`active_captures` masqué par `- archived_cids` dans `dashboard_provider.py:351` et `cli.py inspect` retournant la tranche archivée partielle), ajouter un cache incrémental `(st_ino, st_mtime_ns, st_size)` sur `history.jsonl` pour faire tomber le temps de réponse de `get_metrics_view` (`~1,50 s` actuellement), et scinder `dashboard_provider.py` (`795 L`) sous `< 650 L`.

## Décisions figées
- Décision 1 : Extraire la logique de cache fichier / résolution de `dashboard_provider.py` vers `plugin/metrics/provider_cache.py` (`< 300 L`) en utilisant un cache borné LRU par `(st_ino, st_mtime_ns, st_size)` sur `history.jsonl` (rejetant les symlinks).
- Décision 2 : Ne jamais supprimer une entrée de `active_captures` au motif que son `conversation_id` figure dans `archived_cids` ; exposer `active_sessions` séparément dans `get_metrics_view()` avec statut/métadonnées d'efficacité sans les additionner aux `kpis` archivés (`0` double comptage).
- Décision 3 : Dans `cli.py` (`_cmd_inspect`), résoudre d'abord les captures actives si `target` correspond à un `conversation_id` ou label actif dans `active_captures.json` (collecte directe via `collect_session_metrics`), sauf si un `detail_slug` archivé précis est demandé.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/provider_cache.py` *(code, nouveau, `< 300 L`)*
  - `plugin/scripts/dashboard_provider.py` *(code, ramené `< 650 L`)*
  - `plugin/scripts/cli.py` *(code)*
  - `tests/test_dashboard_provider_cache.py` *(test, nouveau, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/metrics/{collector,history,transcript_index,technical_signals}.py` (livrés en Vague 2), autres dépôts `../gravity*`.

## Ancres exactes
- `plugin/metrics/provider_cache.py::load_history_cached (~L1-L260)` — *nouveau module cache `(st_ino, st_mtime_ns, st_size)` pour `history.jsonl` et résolution capture active*
- `plugin/scripts/dashboard_provider.py::_load_history_ro (~L108-L140)` — *déléguer à `provider_cache.load_history_cached`*
- `plugin/scripts/dashboard_provider.py::_compute_kpis (~L247-L289)` — *agréger `auto_compact_count`, `manual_compact_count`, `compaction_count` et KPIs d'efficacité token sur les records archivés*
- `plugin/scripts/dashboard_provider.py::_derive_pending_states_ro (~L290-L359)` — *préserver `active_captures` même si `cid` existe dans `archived_cids`*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L407-L453)` — *exposer `active_sessions` séparé de `kpis` (`0` double comptage) et `efficiency`*
- `plugin/scripts/cli.py::_cmd_inspect (~L418-L490)` — *prioriser la capture active quand `target` correspond à un `cid`/label actif (sauf `detail_slug` archivé explicite)*
- `tests/test_dashboard_provider_cache.py` — *tester cache hit/invalidation `history.jsonl`, session réouverte présente dans `active_sessions` avec `0` double comptage dans `kpis`, et `cli.py inspect <cid>` sur capture active*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-metrics`), 100 % stdlib Python 3.10+, tout `.py < 800 L`, `dashboard_provider.py < 650 L`, UTF-8 sans BOM, LF.
- Zéro double comptage entre `active_sessions` et `kpis` archivés.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Une conversation réouverte dans `active_captures.json` avec une tranche déjà archivée reste visible dans `active_sessions` sans gonfler `kpis` (`AC-4`).
- [ ] `cli.py inspect <cid>` renvoie la capture active par défaut ; cache `history.jsonl` valide et `dashboard_provider.py < 650 L` (`AC-1`, `AC-4`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombres de lignes (`provider_cache.py`, `dashboard_provider.py`), résumé des tests ajoutés/passés et résultat exact des vérifications.
