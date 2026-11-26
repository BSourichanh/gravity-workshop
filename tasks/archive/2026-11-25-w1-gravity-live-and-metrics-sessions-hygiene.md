# Task — `gravity` : Filtrage `En direct`, worktrees `metrics_provider` & UI dossiers

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-metrics-sessions-hygiene.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Corriger les 3 sources de sur-comptage et pollution de sessions dans le dashboard unifié Gravity :
1. **`En direct` (`live_provider.py`) :** exclure les enfants `[GRAVITY-BRIDGE` et `run_workflow` (jusqu'ici non filtrés dans `_discover_brain_sessions`), ainsi que privilégier les sessions actives/récentes sur les vieilles sessions déjà archivées (avec repli fail-safe).
2. **`Métriques` (`metrics_provider.py`) :** aligner `_is_worktree_cwd` sur tous les motifs worktrees (`/gravity-worktrees/`, `/.worktrees/`, `/worktrees/`, etc.) et exposer `source` sur les sessions `pending`.
3. **UI (`charts_js.py`, `metrics_views_js.py`, `live_views_js.py`) :** clarifier le libellé de répartition par dossier pour éviter la confusion entre participations par dépôt et nombre de sessions uniques, et afficher `[archivée]` sur les sessions archivées en repli dans `En direct`.

## Décisions figées
- **Contrainte tests critique (`bytes_read`) :** `tests/test_live_and_metrics_actions.py::test_incremental_offset_read_and_since_signature` vérifie `bytes_second - bytes_first == len(extra_line.encode("utf-8"))` strictement. Les nouveaux caches de découverte (`_BRIDGE_SNIFF_CACHE` indexé par `(str(tpath), inode)` lisant <= 20 lignes ; `_WF_CHILD_CACHE` indexé par `str(path)` avec `(inode, size, mtime_ns)` sur `tasks/task-*.log` et `messages/*.json` hors `read.json` ; et lecture légère `history.jsonl`) ne doivent **jamais** incrémenter `_CACHE_STATS["bytes_read"]`, et doivent être vidés dans `reset_live_cache()`.
- **Regex enfants `run_workflow` :** extraire les UUID sur le motif `\[agent:[^\]]+\][^\n]*?\(([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})\)` dans `tasks/task-*.log` et dans les fichiers `messages/*.json` (hors `read.json`) dont le contenu mentionne `run_workflow` ou `[agent:`.
- **Fraîcheur & repli `En direct` :** dans `_discover_brain_sessions`, croiser `history.jsonl` (sous `m_home / "data" / "history.jsonl"`). Une session `archived` sans activité postérieure (`mtime_ns / 1e9 <= ended_at_ts + 60`) et hors `active_captures`, ou inactive au-delà de `LIVE_RECENT_WINDOW_S = 6 * 3600` (d'après `mtime_ns` du fichier, jamais `created_at` du JSON), est considérée non-prioritaire ; si au moins une session récente non-archivée existe, filtrer les anciennes/archivées (sauf `session_id` explicitement demandé ou présence dans `active_captures`). Sinon (repli sûr), conserver jusqu'aux `3` racines non-enfants les plus récentes. Ajouter `"archived": bool` à chaque entrée de `sessions_list`.
- **Invariant `metrics_provider` :** zéro scan `brain/` dans `metrics_provider.py` ; conserver dans `pending` un worktree explicitement présent dans `active_captures` (`test_derive_pending_excludes_plain_session_meta_worktrees_and_archived`).
- **UI pure DOM :** zéro `innerHTML`, zéro `http://`/`https://`, zéro `window.confirm`, bundle HTML conforme aux tests `test_mcp_server.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/metrics_provider.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_metrics_provider_pending.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code — 0 édition directe en Phase 4)*
- **Exclu :** fichiers de `../gravity-metrics`, `init_env.py`, `validate.py`, `core/`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::reset_live_cache (~L39-L44)` — *vider `_BRIDGE_SNIFF_CACHE` et `_WF_CHILD_CACHE`.*
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L328-L369)` — *exclure enfants `[GRAVITY-BRIDGE]` et `run_workflow`, marquer `archived`, appliquer fenêtre fraîcheur avec repli `3` racines récentes + `explicit_cid`.*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L372-L487)` — *propager `m_home` et `q_cid` à `_discover_brain_sessions`, exposer `"archived"` sur `sessions_list`.*
- `plugin/dashboard/providers/metrics_provider.py::_is_worktree_cwd (~L359-L370)` — *aligner sur `/gravity-worktrees/`, `/.worktrees/`, `/worktrees/`, `/.gemini/antigravity/worktrees/`, `\worktrees\`.*
- `plugin/dashboard/providers/metrics_provider.py::_derive_pending_states_ro (~L373-L451)` — *exposer `"source": str((cap or {}).get("source") or "")`.*
- `plugin/mcp/ui/charts_js.py::renderWorkspaceBreakdown (~L187-L225)` — *afficher part `%` et libellé compact `sess.` quand `share_pct != null`.*
- `plugin/mcp/ui/metrics_views_js.py::_renderMetricsOverview (~L161-L170)` — *afficher badge sessions uniques dans l'en-tête du panneau Dossier / Workspace.*
- `plugin/mcp/ui/live_views_js.py::_renderLiveToolbar (~L39-L55)` — *suffixer `[archivée]` dans le sélecteur lorsque `s.archived` est vrai.*
- `tests/test_live_and_metrics_actions.py`, `tests/test_metrics_provider_pending.py`, `tests/test_ui_live_and_charts.py` — *couvrir exclusion Bridge + `run_workflow`, repli fraîcheur, invariance `bytes_read`, worktrees `metrics_provider`, badge sessions uniques UI.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev` ; **KISS, YAGNI, DRY, SOLID, CUPID** ; 100 % stdlib Python 3.10+.
- Zéro dépendance codée en dur vers les modules compagnons.
- Zéro `innerHTML` dans `plugin/mcp/ui/*.py` ; bundle HTML sous budget strict.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `_discover_brain_sessions` exclut les enfants `[GRAVITY-BRIDGE]` et `run_workflow` sans altérer `_CACHE_STATS["bytes_read"]`.
- [ ] Les sessions archivées ou anciennes sont écartées quand des sessions actives/récentes existent, avec repli sûr sinon.
- [ ] `_is_worktree_cwd` dans `metrics_provider.py` couvre tous les formats worktrees tout en conservant les captures explicites.
- [ ] UI `Répartition par Dossier / Workspace` affiche `%` + sessions uniques clairement ; `En direct` distingue `[archivée]`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
