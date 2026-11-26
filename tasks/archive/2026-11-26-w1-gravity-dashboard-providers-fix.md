# Task — `gravity` : Correctifs providers Live, Architect, Metrics & onglets dashboard

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-26-gravity-dashboard-ui-redesign-v2.md`
- **Date / Statut :** `2026-11-26` — `done`

---

## Contexte & Objectif
Corriger les écarts de données et de corrélation côté backend (`plugin/dashboard/providers/`) avant la refonte UI complète : activer le suivi multi-session en Live, corriger la détection de dépôt/atelier sous Windows, exposer les timestamps nécessaires à l'arbre + mini-frise, relier `workflow_state` au bon workspace, enrichir `architect_provider` avec `ECOSYSTEM.md` et les métadonnées des `tasks/*.md` (vagues, dépendances, profil), étendre le filtre `metrics_provider` aux dépôts touchés (`workspace_share_pct`), et aligner l'ordre/les libellés des 4 onglets (`Session`, `Projets`, `Historique`, `Système`).

## Décisions figées
- Conserver `EXPECTED_MCP_TOOLS = 10` et tous les schémas d'outils MCP inchangés (`server.py` / `tools_schema.py` non modifiés).
- Ordre des onglets dans `build_dashboard_tabs` : `["live", "architect", "metrics", "overview", *generic]` avec libellés par défaut `Session`, `Projets`, `Historique`, `Système`.
- Ne jamais classer tout `root_ws` arbitraire en `"atelier"` : réserver `"atelier"` à `gravity-studio`/`*-studio` ou à la présence réelle sur disque de `projects.json` ou `specs/`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/architect_provider.py` *(code)*
  - `plugin/dashboard/providers/metrics_provider.py` *(code)*
  - `plugin/dashboard/providers/__init__.py` *(code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
- **Exclu :** `plugin/mcp/ui/*`, `plugin/mcp/server.py`, `plugin/scripts/validate.py`, `CHANGELOG.md`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::_normalize_repo_name (~L79-L96)` — comparaison insensible à la casse (`casefold()`) pour Windows sous `root_parent` et `_REPO_MARKER_RE` enrichi (`tracking|dashboard|templates|archives`).
- `plugin/dashboard/providers/live_provider.py::_classify_workspace_kind (~L106-L114)` — supprimer le repli qui classait tout `root_ws` en `"atelier"` ; utiliser `gravity-studio`/`*-studio` ou présence réelle de `projects.json`/`specs/`.
- `plugin/dashboard/providers/live_provider.py::_build_agent_entry (~L329-L350)` — exposer `started_at` (`acc["first_ts"]`), et dans `get_live_session_state (~L660-L771)` exposer `session_started_at`, `session_last_ts`, porter `MAX_RECENT_EVENTS` à `80`, et résoudre `get_workflow_state` sur le `root_ws` réel de la session + ajouter `is_active` (`stage not in ("", "idle")`).
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L543-L657)` — utiliser `MAX_ROOT_SESSIONS = 25` pour retourner toutes les sessions racines capturées actives puis récentes (`<= LIVE_RECENT_WINDOW_S`), au lieu de couper à `[captured_roots[0]]` / `[fresh_roots[0]]`.
- `plugin/dashboard/providers/architect_provider.py::_read_ecosystem_ro (~L286-L305)` — parser aussi la table `<!-- AUTO:START:ecosystem-projects -->` (`release_main`, `dev_status`, `installed_version`, `wip_status`).
- `plugin/dashboard/providers/architect_provider.py::_read_projects_ro (~L339-L397)` — lire `default_dev_branch` (fallback `dev_branch`) et `role`, fusionner les données `ECOSYSTEM.md` + compteurs `specs_count` / `tasks_count` / `audits_count` dans `get_architect_state (~L595-L777)`.
- `plugin/dashboard/providers/architect_provider.py::_scan_flat_artifacts_ro (~L400-L443)` — extraire `wave` (int), `dependencies` (list), `workflow_profile`, `spec_source`, `expected_branch`, `status_code` (`ready`/`draft`/`done`/...) et exposer `waves_summary` dans `get_architect_state`.
- `plugin/dashboard/providers/metrics_provider.py::_collect_projects (~L141-L142)` et `get_metrics_state (~L462-L564)` — exposer `workspaces` (liste triée des dépôts vus dans `project` et `workspace_share_pct` de tous les records) et faire correspondre le filtre `project` sur `rec["project"]` ou les clés de `rec["workspace_share_pct"]`.
- `plugin/dashboard/providers/__init__.py::_DEFAULT_LABELS (~L14-L21)` et `build_dashboard_tabs (~L69-L162)` — libellés `Session`, `Projets`, `Historique`, `Système` et ordre `["live", "architect", "metrics", "overview", *generic]`.
- `tests/test_dashboard_providers.py (~L116, ~L125, ~L194, ~L853-L874)`, `tests/test_live_and_metrics_actions.py (~L325, ~L413, ~L480, ~L488, ~L505, ~L638)`, `tests/test_mcp_server.py (~L355)` — adapter les assertions d'ordre d'onglets et de sélection multi-session et couvrir les nouveaux champs.

## Invariants à respecter
- Branche `dev` ; zéro `git commit`, `git push` ou `tag` depuis le worktree.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, fins de ligne LF `\n`.
- Zéro couplage d'import vers les plugins compagnons ; lecture seule stricte sur `brain/`, `ECOSYSTEM.md`, `tasks/`, `specs/`, `history.jsonl`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_live_session_state` retourne jusqu'à 25 sessions dans `sessions`, classe correctement `gravity-studio` en `atelier` sous Windows et les dépôts produits en `code`, fournit `started_at` sur chaque agent et `is_active` sur `workflow`.
- [ ] `get_architect_state` expose `default_dev_branch`, état Git/install `ECOSYSTEM.md` par projet, et `wave`/`dependencies`/`workflow_profile`/`waves_summary` sur les tasks.
- [ ] `get_metrics_state` expose `workspaces` et filtre les sessions par dépôt touché (`workspace_share_pct`).
- [ ] `build_dashboard_tabs` retourne `["live", "architect", "metrics", "overview", ...]`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `last_verified.patch`, fichiers modifiés, résultat exact des 3 vérifications.
