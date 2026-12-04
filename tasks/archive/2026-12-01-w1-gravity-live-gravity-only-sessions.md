# Task — `gravity` : Détection stricte des sessions Gravity en Live

- **Task ID :** `TASK-UX-15`
- **Spec ID :** `SPEC-UX-05`
- **Spec source :** `specs/archive/2026-12-01-dashboard-gravity-only-sessions.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Détection stricte sessions Gravity (Live)`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
`discover_brain_sessions` dans `../gravity/plugin/dashboard/providers/live_sessions.py` retient aujourd'hui toute conversation `brain/<cid>` active depuis `< 6h` ou multi-agent `< 48h`, même sans aucune commande Gravity. L'objectif est de restreindre la découverte Live aux seules sessions Gravity (capture active, historique/archive connu ou `USER_INPUT` Gravity), tout en conservant un coût O(1) via un cache incrémental dédié et l'override explicite `session_id=`.

## Décisions figées
- Décision 1 (`AC-1`) : Une racine `brain/<cid>` est considérée Gravity ssi `cid in active_captures`, ou `cid in recent_arch_cids`, ou `cid in archived_map`, ou `isinstance(recorded_by_cid, dict) and cid in recorded_by_cid`, ou au moins un `USER_INPUT` de `transcript.jsonl` vérifie `is_gravity_session_prompt` (`/gravity-workflow`, `/gravity-architect`, `/gravity-bridge`, `/gravity <non-consultatif>`). Exclusions : `/gravity` nu, `/gravity status|doctor|dashboard|modules|help|overview`, `/gravity-metrics`, `/caveman`, `/swarm` seul, chats ordinaires `<6h`, multi-agents non-Gravity `<48h`, `session_meta` seul sans Gravity. `explicit_hit` (`session_id=`) reste autorisé en override explicite.
- Décision 2 (`AC-2`) : Cache incrémental `_GRAVITY_SESSION_CACHE` dans `live_provider.py` indexé par `str(path)` -> `(inode, size, mtime_ns, found, offset, partial)`, purgé par `reset_live_cache()`, court-circuitant si `found is True` et `size >= prev_size`, avec pré-filtre bytes `b"gravity"` insensible à la casse + `b"USER_INPUT"`, sans modifier `_CACHE_STATS["bytes_read"]`.
- Décision 3 (`AC-4`) : Mono-dépôt `gravity` uniquement (`live_progress.py` à `796 L` et `plugin/mcp/ui/*` non modifiés).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_sessions.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/live_progress.py`, `shared/gravity_shared/`, `plugin/mcp/ui/*`, `../gravity-metrics`, `../gravity-architect`, `../gravity-workflow`.

## Ancres exactes
- `plugin/dashboard/providers/live_sessions.py::is_gravity_session_prompt (~L11-L20)` — *importer `normalize_user_prompt` depuis `_shared.transcript_reader`, ajouter regexes `_GRAVITY_METRICS_CMD_RE`, `_GRAVITY_CORE_ONLY_RE`, `_GRAVITY_CONSULTATIVE_SUBCMDS`, `_GRAVITY_CMD_RE` (alignées sur `gravity-metrics/plugin/metrics/prompt_classifier.py`), implémenter `is_gravity_session_prompt(raw: str) -> bool` et `transcript_has_gravity_cmd(path: Path) -> bool` (symlink-safe + pré-filtre bytes `b"gravity"` / `b"USER_INPUT"`)*
- `plugin/dashboard/providers/live_sessions.py::discover_brain_sessions (~L135-L254)` — *ajouter `has_gravity_cmd_fn: Optional[Callable[[Path], bool]] = None`, évaluer `is_known_gravity` (`active_captures`, `recent_arch_cids`, `archived_map`, `recorded_by_cid`) puis `is_gravity = is_known_gravity or (has_transcript and (has_gravity_cmd_fn or transcript_has_gravity_cmd)(tpath))`, filtrer `if not (is_gravity or explicit_hit): continue`, exporter `is_gravity_session_prompt` et `transcript_has_gravity_cmd` dans `__all__`*
- `plugin/dashboard/providers/live_provider.py::_GRAVITY_SESSION_CACHE (~L29-L63)` — *importer `is_gravity_session_prompt` depuis `dashboard.providers.live_sessions`, déclarer `_GRAVITY_SESSION_CACHE: dict[str, tuple[int, int, int, bool, int, bytes]] = {}` et le vider dans `reset_live_cache()`*
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L340-L453)` — *ajouter `_has_gravity_cmd_cached(path: Path) -> bool` (incrémental par `(inode, size, mtime_ns)`, court-circuit `True`, pré-filtre bytes `b"gravity"` / `b"USER_INPUT"`, LRU via `_cache_put`, 0 mutation `_CACHE_STATS["bytes_read"]`) et passer `has_gravity_cmd_fn=_has_gravity_cmd_cached` dans `_discover_brain_sessions(...)`*
- `tests/test_live_and_metrics_actions.py (~L161, ~L380-L390, ~L451, ~L541, ~L835, ~L1019, ~L1069, ~L1240-L1289)` — *mettre à jour les fixtures sans `session_id=` avec un `USER_INPUT` Gravity ; mettre à jour `test_collision_archives_48h_multi_agent_and_gravity_priority` (exclusion `bare_fresh_cid`, multi-agent non-Gravity `<48h`, `/gravity status`, `/gravity-metrics`, `session_meta`-only) et couvrir `is_gravity_session_prompt` + `_GRAVITY_SESSION_CACHE`*
- `tests/test_dashboard_providers.py (~L905)` — *ajouter un `USER_INPUT` `/gravity-workflow build` dans `test_live_provider_spi_view_ttl_cache_and_since_signature`*
- `CHANGELOG.md` — *entrée `Fixed` sous `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L`, 0 modification de `_shared/` ou `mcp/ui/*`, lecture seule stricte sur `brain/`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `AC-1` : Seules les sessions Gravity (capture active, archive/historique connu ou `USER_INPUT` Gravity) remontent par défaut ; non-Gravity `<6h`, multi-agent `<48h`, consultatifs et `session_meta`-only exclus ; `session_id=` explicite préservé.
- [x] `AC-2` : `_GRAVITY_SESSION_CACHE` incrémental sans impact sur `_CACHE_STATS["bytes_read"]` et purgé par `reset_live_cache()`.
- [x] `AC-3` : Tests unitaires ajoutés et mis à jour (`test_live_and_metrics_actions.py`, `test_dashboard_providers.py`, `test_mcp_server.py`).
- [x] `AC-4` : Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (0 édition directe racine en Phase 4) et `<= 2` fichiers code modifiés.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
