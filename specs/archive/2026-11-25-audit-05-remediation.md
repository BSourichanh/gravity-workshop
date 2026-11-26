# Remédiation Audit #05 — Fiabilité Metrics `/swarm`, Worktrees Snap & Hygiène RO

- **Date :** 2026-11-25
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` | `gravity-workflow` | `gravity-architect`
- **Tasks :** [`2026-11-25-w1-gravity-metrics-swarm-termination-and-roles.md`](../../tasks/archive/2026-11-25-w1-gravity-metrics-swarm-termination-and-roles.md) | [`2026-11-25-w1-gravity-workflow-snap-worktree-and-hygiene.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-snap-worktree-and-hygiene.md) | [`2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md)

---

## 1. Problème & Critères de succès
Corriger les anomalies ouvertes de l'audit [`2026-11-25-audit-05-module-responsibilities-dip.md`](../../audits/agents/2026-11-25-audit-05-module-responsibilities-dip.md) (`ACT-05-02` à `ACT-05-07` ; `ACT-05-01` est déjà clos dans `gravity-metrics@1db621f` avec `cli.py pending` vide) :
- **Metrics (`ACT-05-02`, `ACT-05-07`) :** `0` faux positif `INTERRUPTED` sur les workers `/swarm` ayant terminé via `post_message` + `swarm_wait`, classification `verification` pour `*reviewer*` / `*auditor*` (`Swarm Worker (dip-reviewer)` inclus), exclusion POSIX des worktrees hors `~/.gemini/antigravity/worktrees/` dans `session_start_metrics.py`, et rafraîchissement de la session `b5f1b011` en Phase 4.
- **Workflow (`ACT-05-03`, `ACT-05-05`, `ACT-05-06`) :** rendre la base worktree configurable (`GRAVITY_WORKTREE_BASE`) avec repli automatique hors dossier caché sous `$HOME` sur Linux quand `agy` provient de `/snap/`, pour débloquer `agy plugin validate ./plugin --strict` dès les worktrees, et documenter l'hygiène Linux (`grep -rn`, Caveman 1 ligne `/swarm`, test AST `PyCF_ALLOW_TOP_LEVEL_AWAIT`).
- **Architect (`ACT-05-04`, `ACT-05-05`, `ACT-05-06`) :** inclure `CHANGELOG.md` dans les `target_files` des tasks/builders (non-code, hors quota `<= 5`) afin d'éliminer les éditions directes racine en Phase 4, et documenter les briefs `/swarm` (`1` ligne Caveman, chemins exacts `tasks/*.md` au `reviewer`, `grep -rn`).

## 2. Capacités existantes vérifiées
- `gravity-metrics@1db621f` : corrige déjà `start_step_index` (`/gravity-architect`), la déduplication `±2` dans `pending` (`cli.py pending` vide) et la détection des 4 phases natives.
- `gravity-metrics/plugin/metrics/collector.py` : `last_planner_resp` et `node["subagent_state"]` sont déjà collectés lors du parcours de l'arbre.
- `gravity-architect/plugin/core/waves.py::is_non_code_file` : exclut déjà `.md` (dont `CHANGELOG.md`) du plafond `<= 5` fichiers code, et `io_utils.py::_extract_targets_and_anchors` extrait déjà `CHANGELOG.md` dans `target_files`.
- `gravity-workflow/plugin/hooks/` & `validators/` : aucune règle ne bloque les worktrees hors `$GRAVITY_HOME` ; `tests/test_wave_runner.py::_exec_workflow` illustre déjà le test AST via `ast.PyCF_ALLOW_TOP_LEVEL_AWAIT`.

## 3. Options & Arbitrage
| Sujet | Option retenue | Alternatives rejetées | Verdict |
|---|---|---|---|
| Périmètre lot | Lot complet restant (`ACT-05-02..07`, `ACT-05-01` déjà clos) | P1 seul / Metrics seul / sans dev | **Retenue (`A1`)** |
| Confinement Snap `agy` (`ACT-05-03`) | `GRAVITY_WORKTREE_BASE` + repli auto `~/gravity-worktrees` sur Linux si Snap détecté et base sous `$HOME/.*` | Reporter `agy` en Phase 4 / copie `/tmp` ad hoc | **Retenue (`A2`)** |
| Git studio & refresh (`ACT-05-07`) | Conserver studio sans `.git` local + rafraîchir `b5f1b011` en Phase 4 (`cli.py record --force`) | Initialiser `.git` local studio | **Retenue (`A3`)** |

## 4. Architecture retenue
1. **`gravity-metrics` :**
   - `collector.py::_has_finish_tool_call` / `parse_agent_transcript` : suivre les steps `GENERIC` `DONE` consécutifs après `last_planner_resp` (sans erreur shell) et reconnaître `post_message` + `swarm_wait` comme terminaison propre (y compris si `subagent_state == "SUBAGENT_STATE_KILLED"` après livraison). Propager `subagent_state` depuis `collect_run_metrics`.
   - `pricing.py::classify_agent` : tester `reviewer|challenger|auditor` **avant** `worker|builder` pour classer `Swarm Worker (dip-reviewer)` en `verification`.
   - `hooks/session_start_metrics.py::_is_subagent_worktree` : reconnaître aussi `"/gravity-worktrees/"` et `"/worktrees/"` sur POSIX.
2. **`gravity-workflow` :**
   - `patch_apply.py::resolve_worktree_base` : priorité (1) argument `worktree_base`, (2) env `GRAVITY_WORKTREE_BASE`, (3) `resolve_workflow_home() / "worktrees"` / `GRAVITY_WORKFLOW_HOME` / `GRAVITY_HOME` / `~/.gemini/gravity/workflow/worktrees` — avec repli automatique vers `(Path.home() / "gravity-worktrees").resolve()` uniquement si `sys.platform.startswith("linux")` ET `_is_snap_agy()` (`shutil.which("agy")` sous `/snap/` ou `os.path.realpath` se terminant par `/snap`) ET chemin résolu dans un dotdir caché sous `$HOME` (préservant `test_wave_runner.py::test_create_repo_worktree_detached_and_protected_cleanup`). Protéger `"gravity-worktrees"` dans `_is_protected_cleanup_target`.
   - `patch_apply.py::BUILDER_HYGIENE_DIRECTIVE` + `references/05-workflows-and-routing.md` : documenter `GRAVITY_WORKTREE_BASE` / repli Snap, `grep -rn`, consigne Caveman `/swarm` et `PyCF_ALLOW_TOP_LEVEL_AWAIT` (ne pas dépasser `6 000 o` sur `SKILL.md`, actuellement `5 710 o`).
3. **`gravity-architect` :**
   - `plugin/core/waves.py::validate_waves` : scoper `wave_file_owner` par `(raw_wave, target_proj, nf)` pour autoriser les fichiers homologues (`CHANGELOG.md`, `README.md`) entre dépôts distincts d'une même vague tout en conservant la détection de collision intra-dépôt.
   - `plugin/templates/task-template.md` + `references/workflows-and-hygiene.md` : expliciter `CHANGELOG.md` dans `target_files` (non-code) et interdire l'édition racine `CHANGELOG.md` en Phase 4 ; documenter directive Caveman 1 ligne `/swarm`, chemins exacts `tasks/*.md` au `reviewer` et `grep -rn` Linux. Ne pas toucher `plugin/templates/AGENTS.md` (`2 481 / 2 500 o`), `plugin/rules/AGENTS.md` (`<= 513 o`), ni `SKILL.md` (`5 910 / 6 000 o`).
   - `tests/test_waves.py` : mettre à jour `test_target_files_collision_normalizes_anchors_and_prefixes` (collision intra-dépôt) et couvrir `CHANGELOG.md` partagé entre dépôts distincts + non-code sans consommer le quota `<= 5`.

## 5. Impacts & Invariants vérifiés
- Contrôle [`tracking/antigravity/IMPACT.md`](../../tracking/antigravity/IMPACT.md) : compatibilité `agy v1.5.16` (`/snap/bin/agy`), notifications `/swarm`, `run_workflow` top-level `await`.
- Contrôle [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md), [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md), [`gravity-architect.md`](../../tracking/projects/gravity-architect.md) : 100 % stdlib Python 3, `dev` uniquement, budgets `SKILL.md <= 6 000 o` et `AGENTS.md <= 2 500 o` respectés.

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-metrics-swarm-termination-and-roles.md`](../../tasks/archive/2026-11-25-w1-gravity-metrics-swarm-termination-and-roles.md) — *Vague 1 — Terminaison propre `/swarm`, classification `reviewer` et filtre `SessionStart` worktrees.*
2. [`2026-11-25-w1-gravity-workflow-snap-worktree-and-hygiene.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-snap-worktree-and-hygiene.md) — *Vague 1 — `GRAVITY_WORKTREE_BASE`, repli Linux Snap non caché et hygiène `05-workflows-and-routing.md`.*
3. [`2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md) — *Vague 1 — `CHANGELOG.md` en worktree, RO strict Phase 4 et consignes `/swarm` dans templates/références.*
