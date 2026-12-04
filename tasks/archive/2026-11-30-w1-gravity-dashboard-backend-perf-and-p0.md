# Task — `gravity` : Perf Live/startup, budget MCP, `update-meta` & isolation SPI-1

- **Task ID :** `TASK-AUD-01`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Durcissement P0 Backend, SPI & Compagnons`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Le polling Live (`2s`) déclenche 2 sous-processus Python complets (`live-meta` + `workflow`) avant le contrôle `since_signature`, `open_gravity_dashboard` lance 5 sous-processus séquentiels (dont `workflow` 2× alors que `state.workflow` est inutilisé), `update-meta` écrase `project`/`note` existants avec `""`, `_enforce_trajectory_budget` est inopérant sur les vues simples et `read_metrics_audit` n'arrête pas `<root_id>:code/` en façade. Cette tâche résorbe ces 4 P0/P1 backend + les défauts de cache, `cache_hit_pct` et isolation SPI-1.

## Décisions figées
- Décision 1 : Conserver `live_progress.py` (`799 L` actuelles) et `live_provider.py` (`768 L` actuelles) strictement `< 800 L` en factorisant/compactant en place (aucun nouveau fichier code pour rester à `<= 5` fichiers code).
- Décision 2 : Préserver `None` vs `""` dans `server.py` et `api.py` pour `label`/`project`/`note` sur `update-meta`.
- Décision 3 : Maintenir la rétrocompatibilité JSON-RPC / `structuredContent` sur tous les outils MCP.

## Périmètre (`5` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/mcp/server.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/dashboard/providers/spi.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code, `< 800 L`)*
  - `plugin/dashboard/providers/live_progress.py` *(code, `< 800 L`)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `tests/test_dashboard_spi.py` *(test, non-code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*`, `plugin/mcp/widget_html.py`, `plugin/core/*`, `shared/gravity_shared/*`, `scripts/audit_*.py`.

## Ancres exactes
- `plugin/mcp/server.py::_enforce_trajectory_budget (~L133-L157)` — appliquer la coupe de budget aussi aux payloads racine (`metrics`, `architect`, `session-detail`, `live`, `read_audit`), et supprimer la branche morte dans `_inspect_client_ui_support (~L84-L91)`.
- `plugin/mcp/server.py::_handle_open_gravity_dashboard (~L183-L228)` — supprimer l'appel mort `get_workflow_state()` et paralléliser les vues restantes (`ThreadPoolExecutor`) tout en conservant `render_dashboard_html()` mémoïsé (`~L515`).
- `plugin/mcp/server.py::_handle_metrics_action (~L403-L426)` — préserver `None` pour `label`/`project`/`note` quand absents des arguments.
- `plugin/dashboard/api.py::run_metrics_cli_action (~L147-L195)` & `read_metrics_audit (~L200-L235)` — préserver `None` vs `""`, aligner `purge_reports: bool = True` si omis, et rejeter `<root_id>:code/` (`:code/` en plus de `code/`).
- `plugin/dashboard/providers/spi.py::invoke_dashboard_provider (~L280-L395)` & `_enforce_spi_budget (~L405-L425)` — cacher `resolve_dashboard_provider` par `(module_id, stat_token)`, rendre `views == []` fail-closed (`L304`), nettoyer `GRAVITY_*_HOME`/`GRAVITY_AUDITS_DIR` lors d'un `gravity_home`/`home_dir` isolé (`L335-L346`), et exclure `phases`/`cycle_phases`/`warnings`/`ateliers` de `all_list_keys` (`L414`).
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L574-L768)` & `_read_windowed_transcript (~L210-L240)` — cacher `(sig, data, ts)` `live-meta`/`workflow` (TTL `5s`, passage `since_signature`), supprimer le double `resolve_dashboard_provider` (`L639-L640`), filtrer `brain/` par fraîcheur pour éviter le thrashing `_WF_CHILD_CACHE` (`L484-L520`), cacher `_read_first_transcript_ts` (`L443-L456`), ajouter un bucket temporel dans `sig_parts` si agent `active`/`idle`, corriger `start_step=None` sur capture réutilisée (`L215,L625`), et calculer `summary.cache_hit_pct` sur `input_tokens + cache_read_tokens` (`L740,L758`).
- `plugin/dashboard/providers/live_progress.py::_discover_node_children (~L320-L380)` & `archive_only (~L730-L790)` — appliquer le repli `first_ts` au pré-filtrage enfants, corriger `summary.cache_hit_pct` (`input + cache`), supporter `parent_id` via `agent_id` ou `conversation_id` en `archive_only`, éviter le double appel `build_live_phases` (`L651-L667`), et compacter pour rester `< 800 L`.
- `tests/test_mcp_server.py` — non-régression `update-meta` partiel, budget vues simples/live/audit, absence double appel `workflow`.
- `tests/test_dashboard_spi.py` — `views=[]` fail-closed, env SPI isolées, troncature sans perte `phases`/`warnings`.
- `tests/test_dashboard_providers.py` — `:code/` bloqué, `live-meta`/`workflow` cachés avec `since_signature` et TTL.
- `tests/test_live_and_metrics_actions.py` — `cache_hit_pct`, `start_step=None` reuse, bucket temporel `active->waiting`, `archive_only` multi-niveaux.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé.
- Tous les fichiers `plugin/**/*.py < 800 L`, payload MCP `<= 450_000 B`.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : Cache `live-meta`/`workflow` actif (`since_signature` + TTL), `workflow` mort retiré de `open_gravity_dashboard`, vues initiales parallélisées, thrashing `brain/` résorbé, `cache_hit_pct` corrigé et `live_progress.py < 800 L`.
- [ ] `AC-2` : `update-meta` préserve `None`, `_enforce_trajectory_budget` couvre toutes les vues, `<root_id>:code/` rejeté, `spi.py` fail-closed sur `views=[]` + env isolées.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_progress.py` et `live_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
