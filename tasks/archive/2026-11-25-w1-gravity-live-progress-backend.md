# Task — `gravity` : Backend agrégation progression Live (`live_progress.py` & providers)

- **Vague :** `1`
- **Nom de vague :** `Fondation nommage vagues et progression backend`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/archive/2026-11-25-live-workflow-tasks-waves-tracking.md`
- **Date / Statut :** `2026-11-26` — `superseded` *(absorbé dans `TASK-CORE-01` / `TASK-CORE-01b`, M4, `SPEC-CORE-01`)*

---

## Contexte & Objectif
`live_provider.py` et `workflow_provider.py` renvoient un workflow `0/8` / `idle` sur le mauvais workspace (sans repli `root_cwd`), ignorent les champs `wave_name`/`tasks`, et n'exploitent ni `tasks/*.md` de l'atelier, ni `swarm/plan.json` (`threads`/`tasks`), ni `update_steps` dans `transcript.jsonl`. Cette task crée un module helper SRP `live_progress.py` et branche l'agrégation multi-sources sans régression de taille ni de `bytes_read`.

## Décisions figées
- **Zéro import vers `gravity-workflow` ou `gravity-architect` :** tout le parsing RO (`tasks/*.md`, `update_steps`, `swarm/plan.json`) est implémenté en stdlib pure dans un nouveau module SRP `plugin/dashboard/providers/live_progress.py` (`< 350 L`), maintenant `live_provider.py < 800` lignes (actuellement `771 L`).
- **Zéro dérive `_CACHE_STATS["bytes_read"]` :** les lectures auxiliaires (`tasks/*.md`) dans `live_progress.py` ne doivent jamais incrémenter `_CACHE_STATS["bytes_read"]`, et `update_steps` est extrait incrémentalement lors de `_apply_transcript_obj()` sans relecture de `transcript.jsonl`.
- **`workflow_provider.py`, `api.py`, `server.py` :** remplacer les replis `"0/8"` par `"0/0"`, préserver `wave_id`, `wave_name`, `tasks` dans `_coerce_workflow_payload()` et `wf_slim`, et appeler `get_workflow_state(ws=ws or root_cwd, ...)` une fois la session sélectionnée (avec repli sur `ws` si aucune session).
- **Contrat `live["progress"]` :**
  - `available` (`bool`), `source` (`"workflow"|"atelier"|"swarm"|"steps"|"none"`), `title` (`str`), `progress` (`"X/Y"`), `done` (`int`), `total` (`int`), `pct` (`int`), `groups` (`list[{id, name, wave, status, done, total, items[{id, title, repo, status}]}]`).
  - Priorité/fusion : (1) `wf_state` actif si `tasks` ou `stage != "idle"` ou `progress` non `"0/0"`/`"0/8"`, (2) `tasks/*.md` de l'atelier (`root_cwd/projects.json` présent) groupés par vague nommée (`Nom de vague` optionnel ou dérivé), (3) `swarm/plan.json` (`threads[]` + `tasks{}` corrélés aux statuts agents), (4) `update_steps` extraits du transcript racine.
  - Inclure les tokens de signature (`tasks/*.md`, `swarm/plan.json`, `wf_state["signature"]`) dans `sig_parts` de `get_live_session_state()`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_progress.py` *(nouveau, code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/workflow_provider.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
- **Exclu :** `plugin/mcp/ui/*` et `CHANGELOG.md` (Vague 2), `plugin/dashboard/providers/architect_provider.py`.

## Ancres exactes
- `plugin/dashboard/providers/live_progress.py::build_live_progress (~L1-L320)` — *nouveau module SRP : `extract_steps_from_tool_call()`, `scan_atelier_tasks_ro()`, `build_live_progress()` (fusion `workflow` / `tasks/*.md` / `swarm/plan.json` / `update_steps`, 0 incrément `bytes_read`).*
- `plugin/dashboard/providers/live_provider.py::_apply_transcript_obj (~L183-L194, ~L219-L265, ~L660-L771)` — *stocker `steps` dans `acc`, appeler `get_workflow_state(ws=ws or root_cwd, ...)`, élargir `wf_slim` (`wave_id`, `wave_name`, `tasks`), ajouter tokens atelier dans `sig_parts`, exposer `progress` et rester `< 800` lignes.*
- `plugin/dashboard/providers/workflow_provider.py::_coerce_workflow_payload (~L23-L38, ~L218-L260)` — *passer défaut `progress` à `"0/0"` et préserver `wave_id`, `wave_name`, `tasks`.*
- `plugin/dashboard/api.py::build_initial_summary (~L104)` — *remplacer repli `"0/8"` par `"0/0"`.*
- `plugin/mcp/server.py::_handle_get_workflow_state (~L372)` — *remplacer repli `"0/8"` par `"0/0"`.*
- `tests/test_dashboard_providers.py` — *tester `workflow_provider` (`"0/0"` défaut, `wave_id`, `wave_name`, `tasks`) tout en conservant les mocks `"6/8"`/`"4/8"`/`"2/8"`.*
- `tests/test_live_and_metrics_actions.py` — *tester `live["progress"]` multi-sources (`update_steps`, `swarm/plan.json`, `tasks/*.md`, `workflow` actif), repli `root_cwd`, `since_signature` et 0 dérive `bytes_read`.*
- `tests/test_mcp_server.py` — *adapter/vérifier `gravity_get_workflow_state` et `gravity_get_live_session` avec `progress`.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
- Zéro dépendance codée en dur vers les modules compagnons.
- Tous les fichiers Python `< 800` lignes (`audit_ecosystem.py`).
- Préserver strictement `_CACHE_STATS["bytes_read"]`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `live["progress"]` remonte la vraie progression depuis `workflow` actif, `tasks/*.md` atelier, `swarm/plan.json` et `update_steps`.
- [ ] `live_provider.py` reste `< 800` lignes et les tests `bytes_read` passent à l'octet près.
- [ ] Aucun faux `"0/8"` par défaut dans `workflow_provider.py`, `api.py` et `server.py`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés/créés, nombre de lignes de `live_provider.py` et `live_progress.py`, résumé des tests ajoutés/passés et résultat exact des 3 vérifications.
