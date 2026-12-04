# Task — `gravity-metrics` : Purge par `workspace` & exposition `workspace` sur `records`

- **Task ID :** `TASK-UX-37`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-5`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `4`
- **Nom de vague :** `Bouclage Purge Workspace, Contrat MCP & Garde-Fou Tests`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-metrics-autorecord-and-workspace-filter`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Compléter le contrat backend `gravity-metrics` pour la purge ciblée d'un workspace (`scope="workspace"`) sans écrire dans `ignored.json`, et enrichir en lecture seule chaque entrée de `records` dans `get_metrics_view` avec sa clé `"workspace"` résolue.

## Décisions figées
- Décision 1 : Ajouter `"workspace"` à `PURGE_SCOPES` dans `plugin/metrics/purge.py` et ajouter `workspace: str = ""` à `apply_purge`. Lorsque `clean_scope == "workspace"`, rejeter si `workspace` est vide (`ValueError`), filtrer sous `history_lock` les enregistrements appartenant à ce workspace (via `record["workspace"]`, `session_meta[cid]["cwd"]` basename ou `record["project"]`), supprimer leurs rapports sous confinement `_path_safety`, réécrire les enregistrements des autres workspaces (`save_history` + `regenerate_views`), rafraîchir/supprimer les signaux projets affectés, et **ne jamais écrire dans `ignored.json`**.
- Décision 2 : Dans `plugin/scripts/dashboard_provider.py`, enrichir en lecture seule chaque élément de `payload["records"]` avec `"workspace": _item_workspace(r, session_meta)` et transmettre `workspace=str(params.get("workspace") or "").strip()` à `apply_purge` lors de `run_action("purge", ...)` et dans `main`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/purge.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_purge_and_watermark.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks/stop_auto_record.py`, `plugin/scripts/cli.py`, `../gravity/*`.

## Ancres exactes
- `plugin/metrics/purge.py (~L37, ~L214-L285)` — *ajouter `"workspace"` à `PURGE_SCOPES` et supporter `apply_purge("workspace", workspace=...)` sous verrou `history_lock` + confinement `_path_safety` + 0 écriture `ignored.json`*
- `plugin/scripts/dashboard_provider.py (~L504-L520, ~L624-L631, ~L715-L750)` — *enrichir chaque item de `payload["records"]` avec `"workspace": _item_workspace(r, session_meta)` et propager `workspace` dans `run_action` `purge` / `main` en restant `< 800 L`*
- `tests/test_purge_and_watermark.py` — *tester `apply_purge("workspace", workspace=...)` : suppression ciblée + rapports, préservation des autres workspaces, rejet `workspace=""` et `0` écriture `ignored.json`*
- `tests/test_dashboard_provider.py` — *tester présence de `"workspace"` sur `payload["records"]` et `run_action("purge", {"scope": "workspace", "workspace": ..., "confirm": True})`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-metrics`), 100 % stdlib Python 3.10+, chaque `.py < 800 L` (`dashboard_provider.py` est à `759 L`), confinement anti-symlink `_path_safety`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `apply_purge("workspace", workspace=...)` purge uniquement le workspace demandé, rejette si vide, et n'écrit pas dans `ignored.json` (`AC-5`).
- [ ] `get_metrics_view` émet `"workspace"` sur chaque entrée de `payload["records"]` et `run_action("purge", ...)` accepte `scope="workspace"` (`AC-2`, `AC-5`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `purge.py` et `dashboard_provider.py` (`< 800 L`), résumé des tests ajoutés/passés et résultat exact des vérifications.
