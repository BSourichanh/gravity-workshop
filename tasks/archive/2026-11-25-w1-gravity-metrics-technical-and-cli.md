# Task — `gravity-metrics` : Dossiers `/swarm`, signaux techniques & CLI `--json`

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Résoudre l'attribution erronée à 100 % vers `gravity-studio` dans la « Répartition par Dossier / Workspace » pour les workers `/swarm` et sous-agents, enrichir la collecte avec les 3 nouveaux signaux techniques (`thinking`, `compactions`, latence `p50/p95`), et doter `cli.py` d'une interface `--json` complète (`update-meta`, `ignore`, `unignore` inclus) pour la future délégation DIP depuis `gravity` Core.

## Décisions figées
- **Zéro gonflement de `collector.py` (`3 626 L`) :** extraire toute la nouvelle logique de résolution workspace et d'extraction des signaux techniques dans deux sous-modules SRP dédiés (`workspace_resolver.py`, `technical_signals.py`).
- **Résolution dépôt canonique (`workspace_resolver.py`) :** hiérarchie stricte (1) `bridge_workspace`, (2) dépôt majoritaire des outils d'écriture (`edit_file`/`write_file`) + `git -C`/`cd` dans `run_command`, (3) dépôt majoritaire des `read_file` hors `specs/`/`tasks/` de `root_workspace` (reviewers RO), (4) `workspaceUris` non-inherit, (5) repli `root_workspace`. Normaliser les worktrees (`gravity-worktrees/<repo>-wN`, `.gemini/antigravity/worktrees/<repo>-*`, `.worktrees/<repo>-*` → `<repo>`). Distinguer `workspace_kind` (`"atelier"` si égal à `root_workspace` contenant `projects.json` ou `specs/`, sinon `"code"`).
- **3 signaux techniques (`technical_signals.py`) :**
  - `thinking_calls`, `thinking_chars`, `thinking_est_tokens` (`len // 4`) depuis `PLANNER_RESPONSE.thinking`.
  - `compaction_count` via chute contexte `ctx[n] < 0.55 * ctx[n-1]` (si `ctx[n-1] > 40_000`) ou `/compact` dans `USER_INPUT`.
  - `latency_avg_ms`, `latency_p50_ms`, `latency_p95_ms` depuis deltas `created_at` entre steps consécutifs bornés (`0 < dt <= 600s`).
- **Rétrocompatibilité `history.jsonl` :** conserver tous les champs existants lus par `../gravity-workflow/plugin/observability/metrics_signals.py` (`status`, `project`, `ended_at`, `error_rate_pct`, `cache_hit_rate_pct`, `max_context_tokens`, `duplicate_spawns`, `rewind_calls`, `interrupted_agents`, `cost_usd`, `cost_output_usd`).
- **CLI `--json` complet :** ajouter `--json` sur `start`, `add`, `record`/`archive`, `list`, `inspect`, `remove`, et ajouter `update-meta` (`--label`, `--project`, `--note`), `ignore`, `unignore` appelant `store.update_session_metadata()` et `lifecycle.{ignore,unignore}_session()`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/workspace_resolver.py` *(nouveau, code)*
  - `plugin/metrics/technical_signals.py` *(nouveau, code)*
  - `plugin/metrics/collector.py` *(code)*
  - `plugin/metrics/history.py` *(code)*
  - `plugin/scripts/cli.py` *(code)*
  - `tests/test_technical_and_workspace.py` *(nouveau, test)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `plugin/mcp/*`, `plugin/mcp_config.json`, `plugin/hooks/*`, `../gravity/*`.

## Ancres exactes
- `plugin/metrics/workspace_resolver.py::resolve_agent_workspace (~L1-L180)` — *normalisation worktrees + résolution hiérarchique dépôt canonique + `classify_workspace_kind()` (`atelier` vs `code`).*
- `plugin/metrics/technical_signals.py::extract_technical_signals (~L1-L160)` — *extraction `thinking_*`, `compaction_count`, `latency_{avg,p50,p95}_ms` et agrégation session.*
- `plugin/metrics/collector.py::parse_agent_transcript (~L2022-L2376)` & `collect_run_metrics (~L2895-L3297)` — *déléguer la résolution `ag_workspace` / `by_workspace` à `workspace_resolver` et brancher `technical_signals` sans allonger `collector.py`.*
- `plugin/metrics/history.py::to_session_record (~L61-L216)` — *persister `thinking_est_tokens`, `compaction_count`, `latency_p95_ms` et `workspace_kinds` en conservant intacts tous les champs existants.*
- `plugin/scripts/cli.py::build_parser (~L358-L488)` — *ajouter `--json` sur toutes les commandes + sous-commandes `update-meta`, `ignore`, `unignore`.*
- `tests/test_technical_and_workspace.py` — *tester worktrees `/swarm`, reviewers RO, `thinking`/`compactions`/latence, rétrocompatibilité `history.jsonl`, et toutes les sous-commandes CLI `--json`.*
- `CHANGELOG.md` — *entrée `[Unreleased]` produite en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, fins de ligne LF.
- Zéro fichier temporaire ou de test hors `TemporaryDirectory`.
- `collector.py` ne doit pas augmenter en nombre net de lignes.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Un worker `/swarm` en `workspace_mode="inherit"` travaillant dans `~/gravity-worktrees/gravity-workflow-w1/...` est comptabilisé sous `gravity-workflow` (`code`), et non `gravity-studio` (`atelier`).
- [ ] `thinking_est_tokens`, `compaction_count` et `latency_p95_ms` sont calculés et exposés dans `reports/<slug>.json` et `history.jsonl`.
- [ ] `cli.py update-meta`, `ignore`, `unignore`, `record --update-sealed --json`, `start --json`, `remove --json` retournent un JSON propre (exit code `0` ou erreur JSON structurée non-nulle).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fichiers modifiés/créés, delta lignes `collector.py`, résumé des tests ajoutés/passés, résultat exact des 3 vérifications et confirmation `CHANGELOG.md`.
