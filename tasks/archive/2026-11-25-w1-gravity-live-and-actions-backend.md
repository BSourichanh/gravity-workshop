# Task — `gravity` : Providers Live incrémental & Actions CLI DIP

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Doter `gravity` Core des briques backend nécessaires à la vue temps réel unifiée (**En direct**) et à la gestion interactive des sessions (**Métriques**), dans le strict respect du principe DIP (zéro import Python de `gravity-metrics` ou `gravity-workflow`, lecture RO sous `$GRAVITY_HOME` et `brain/`, actions déléguées au CLI découvert via `modules.json`).

## Décisions figées
- **Provider temps réel (`live_provider.py`, `< 500 L`) :**
  - Scanne en lecture seule `~/.gemini/antigravity/brain/<cid>/.system_generated/` (`logs/transcript.jsonl`, `subagents/*.json`, `swarm/{members,plan,board}.json`, `tasks/task-*.log`) + `$GRAVITY_METRICS_HOME/{session_meta.json,active_captures.json}`.
  - Filtre les conversations enfants (`subagents/*.json`, `swarm/members.json`, worktrees) pour n'exposer que les sessions racines récentes/actives.
  - Cache incrémental en mémoire par `(path, inode, size)` (`seek(last_offset)` sur `transcript.jsonl` et `board.jsonl`) pour coût `< 5 ms` par poll.
  - Signature rapide `since_signature` : si inchangée, retourne `unchanged_response(...)`.
  - Intègre l'état `workflow` courant (`get_workflow_state`) dans le payload live unifié.
  - Expose par agent : `id`, `role`, `type_name`, `status` (`active` / `waiting` / `done` / `error`), `model`, `workspace` (résolution heuristique légère sur derniers tool calls + normalisation worktrees), `task_title` (depuis `swarm/plan.json`), `last_tool`, `context_tokens`, `useful_tokens`, `cache_hit_pct`, `duration_s`, `error_count`, plus `recent_events` (derniers tool calls + messages `swarm/board.jsonl`).
- **Délégation CLI DIP (`metrics_actions.py`, `< 250 L`) :**
  - Résout `plugin_dir` du module `metrics` via `load_modules_snapshot_ro()` (`modules.json` / `discover_modules()`).
  - Valide les paramètres (`conversation_id`, `slug`, `label`, `project`, `note`), exécute `subprocess.run([sys.executable, cli_path, ...], shell=False, timeout=20)` avec `--json`, et renvoie un dict structuré `{ok, action, message, result}`.
- **Extension `metrics_provider.py` (`<= 800 L` impératif, sous `PY_WARN_LINES`) :**
  - Exposer les agrégats techniques (`thinking_est_tokens`, `compaction_count`, `latency_p95_ms`, `by_workspace` distinguant `atelier` vs `code`), une méthode RO `read_audit_file()` confinée à `audits/agents/`, et préserver `metrics_provider.py` sous `800 L`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(nouveau, code)*
  - `plugin/dashboard/providers/metrics_actions.py` *(nouveau, code)*
  - `plugin/dashboard/providers/metrics_provider.py` *(code)*
  - `plugin/dashboard/api.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(nouveau, test)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `plugin/mcp/*`, `plugin/scripts/validate.py`, `../gravity-metrics/*`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L1-L380)` — *scan RO `brain/` avec cache incrémental par offset, fusion `workflow_provider.get_workflow_state`, résolution workspace live et fast-path `since_signature`.*
- `plugin/dashboard/providers/metrics_actions.py::run_metrics_cli_action (~L1-L220)` — *découverte DIP `plugin_dir` via `modules.json`, validation inputs et appel `cli.py --json` (`record`, `update`, `update-meta`, `ignore`, `unignore`, `remove`).*
- `plugin/dashboard/providers/metrics_provider.py::get_metrics_state (~L527-L626)` & `_build_audits_bundle_ro (~L476-L524)` — *exposer signaux techniques + `workspace_kinds` (`atelier`/`code`) + `read_audit_content_ro()` confiné (rester `< 800 L`).*
- `plugin/dashboard/api.py::build_initial_summary (~L15-L126)` — *réexporter `get_live_session_state`, `run_metrics_cli_action`, `read_metrics_audit` et inclure le snapshot live initial.*
- `tests/test_live_and_metrics_actions.py` — *tester lecture incrémentale offset, détection `swarm/members.json` + `subagents/*.json`, `since_signature`, et mock CLI DIP (`modules.json`).*
- `CHANGELOG.md` — *entrée `[Unreleased]` produite en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Zéro import Python vers `gravity_metrics` ou `gravity_workflow` ; zéro écriture directe dans `$GRAVITY_METRICS_HOME` par `gravity` (uniquement via `cli.py`).
- Tous les fichiers Python créés/modifiés sous `800 L` (`PY_WARN_LINES`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_live_session_state()` détecte une session active simulée avec sous-agents + swarm `members.json`/`plan.json` et ne relit que les octets ajoutés au 2e appel.
- [ ] `run_metrics_cli_action()` résout `cli.py` via `modules.json` et échoue proprement (*fail-closed*) si le module `metrics` est absent.
- [ ] `metrics_provider.py` reste strictement `< 800` lignes.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fichiers modifiés/créés, comptage de lignes des fichiers Python touchés, résumé des tests ajoutés/passés, résultat des 3 vérifications et confirmation `CHANGELOG.md`.
