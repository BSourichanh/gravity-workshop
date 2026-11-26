# Durcissement P0 Audit #05 — Fidélité Capture Metrics & Intégrité Patchs Untracked (v1)

- **Date :** `2026-11-25`
- **Statut :** `done` (`94bf14c` `gravity-metrics`, `cab1056` `gravity-workflow`)
- **Projets impactés :** `gravity-metrics` | `gravity-workflow`
- **Tasks :**
  - [`2026-11-25-w1-metrics-fix-capture-truncation.md`](../tasks/archive/2026-11-25-w1-metrics-fix-capture-truncation.md)
  - [`2026-11-25-w1-workflow-fix-untracked-patch.md`](../tasks/archive/2026-11-25-w1-workflow-fix-untracked-patch.md)

---

## 1. Problème & Critères de succès
L'[Audit #05](../audits/agents/2026-11-25-audit-05-comparatif-swarm-vs-wave-runner.md) a mis en évidence 2 anomalies critiques (**P0**) lors de l'exécution concurrente de `3cf1e7e0` (`swarm`) et `4de96631` (`wave_runner.py`) :
1. **`AUD-05-01` (`gravity-metrics`) — Amputation silencieuse de `74.2%` du coût d'une session auto-capturée :** sur `4de96631` (`gravity-update-v1`), `reports/gravity-update-v1.json` n'a capturé que `5` agents / `73` calls / `$3.1239` (`window_start_step=133`, `excluded_before_steps=149`) au lieu de `15` agents / `249` calls / `$11.4702` depuis `/gravity-architect` (`step 54`), soit `-$8.9835` (`-74.2%`) par rapport à la conversation complète. **Critère de succès :** `_maybe_auto_start_architect_capture()` ancre toujours la capture sur le `USER_INPUT` `/gravity-architect` correspondant (même après réveil réactif de tâche ou redémarrage serveur) ; `cli.py record/archive` expose `--from-step` ; et `4de96631` est ré-archivable proprement depuis `step 54` (`--from-step 54 --force`) en Phase 4.
2. **`AUD-05-02` (`gravity-workflow`) — Perte silencieuse de fichiers neufs non suivis dans `patch_apply.py::_read_worktree_patch()` :** lors de la tâche `w4-workflow` (`3cf1e7e0`), l'extraction via `_read_worktree_patch(wt, "")` a exécuté `git diff` sans `git add -N`, ignorant `swarm_wave.py` et `tests/test_swarm_wave.py`. Le patch incomplet a été appliqué, le worktree détruit (`cleanup_worktree=True`) et `880970f` commité sans le code CLI, imposant une reprise `w4-cli` (`+$0.48`, `+6m36s`). **Critère de succès :** `_read_worktree_patch()` inclut tout fichier neuf non suivi (hors `.gravity_verified.patch` et dossiers exclus), `apply_verified_patch()` préserve le worktree avec `[WARN]` si des modifications/untracked du worktree ne figurent pas dans le patch, et `swarm_wave.py` exige l'audit du fichier `.patch` extrait.

## 2. Capacités existantes vérifiées
- **`gravity-metrics` :** `store.py::archive_conversation()` et `collector.py::collect_run_metrics()` acceptent déjà `from_step: Optional[int]`, mais `scripts/cli.py` n'expose pas `--from-step` sur `record`/`archive`, et `lifecycle.py::current_turn_start_step_in_transcript()` (L209–250) interrompt sa recherche dès le premier `PLANNER_RESPONSE` rencontré depuis la fin pour retourner `max_step + 1`.
- **`gravity-workflow` :** `swarm_wave.py:276` exécute `git add -N .` avant `_read_worktree_patch()`, mais `patch_apply.py::_read_worktree_patch()` (L484) ne le fait pas, et `git add -N .` brut peut indexer `.gravity_verified.patch` s'il est présent dans le worktree. `apply_verified_patch()` appelle déjà `extract_changed_files_from_diff()` ailleurs dans le module mais ne compare pas le patch appliqué à l'état résiduel du worktree avant destruction.
- **Compatibilité Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) :** 100 % stdlib Python 3, compatible App `v2.35.0` et CLI `agy v1.5.14`/`v1.5.15`, sans dépendance externe.

## 3. Options & Arbitrage
| Sujet | Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|---|
| Portée cycle | **Lot A (P0 seuls : `ACT-05-01` + `ACT-05-02`)** | Risque minimal, débloque fiabilité capture + patchs en 1 vague | Lots B–E différés (tarif Opus `$5/$0.50/$25` pré-arbitré pour Lot B) | **Retenue** |
| Ancrage `lifecycle.py` | Recherche `expected_prompt` normalisé sur `USER_INPUT` avant repli | Résilient aux réveils réactifs et redémarrages ; rétrocompatible | Nécessite normalisation partagée des balises `<ADDITIONAL_METADATA>` | **Retenue** |
| Fenêtre `4de96631` | Ré-archiver depuis `step 54` (`--from-step 54 --force`) | Périmètre exact `/gravity-architect "/gravity update"` (`15` ag., `$11.4702`) | Exige exposition `--from-step` dans `cli.py record/archive` | **Retenue** |
| Untracked `patch_apply` | `git ls-files --others --exclude-standard` + filtre + `git add -N --` | N'embarque jamais `.gravity_verified.patch` ni `__pycache__` | Surcoût négligeable (1 appel `ls-files`) | **Retenue** |

## 4. Architecture retenue

### 4.1 `gravity-metrics` (`ACT-05-01`)
1. **`plugin/metrics/lifecycle.py::current_turn_start_step_in_transcript(transcript_path, *, expected_prompt=None)` :**
   - Ajouter un helper interne `_normalize_user_prompt(raw)` retirant `<ADDITIONAL_METADATA>...</ADDITIONAL_METADATA>`, `<USER_SETTINGS_CHANGE>...</USER_SETTINGS_CHANGE>`, `</?USER_REQUEST>` et normalisant les espaces.
   - Si `expected_prompt` (normalisé) est non vide, parcourir les entrées en sens inverse et retourner le `step_index` du dernier `USER_INPUT` dont le texte normalisé correspond exactement à `expected_prompt` (ou commence par lui si troncature), même si des `PLANNER_RESPONSE` / `SYSTEM_MESSAGE` existent après lui (cas d'un réveil réactif ou reprise après redémarrage).
   - Sinon (ou si aucune correspondance), conserver le repli actuel (dernier `USER_INPUT` sans `PLANNER_RESPONSE` postérieur, sinon `max_step + 1`).
2. **`plugin/hooks/pre_invocation_metrics.py::_maybe_auto_start_architect_capture()` :**
   - Appeler `current_turn_start_step_in_transcript(tpath, expected_prompt=cleaned)`.
3. **`plugin/scripts/cli.py` (`build_parser`, `_cmd_archive`) :**
   - Ajouter `--from-step` (`type=int`, `default=None`) sur le sous-parseur `record`/`archive`.
   - Rejeter `from_step < 0` ou la combinaison `--from-step` + `--full` via `_emit_error(args, ...)`.
   - Transmettre `from_step=args.from_step` à `archive_conversation(...)` (et honorer `from_step` explicite sans écrasement par `active_cap` dans `store.py`, déjà garanti par `if not eff_full and eff_from_step is None`).

### 4.2 `gravity-workflow` (`ACT-05-02`)
1. **`plugin/workflows/patch_apply.py::_read_worktree_patch()` :**
   - Avant `git -C raw_ws diff`, exécuter un helper `_stage_untracked_intent(raw_ws)` : lister `git -C raw_ws ls-files --others --exclude-standard -z`, exclure `.gravity_verified.patch` et tout chemin traversant `EXCLUDED_TREE_DIRS`, puis lancer `git -C raw_ws add -N -- <fichiers>` par lots sûrs avant `git diff`.
2. **`plugin/workflows/patch_apply.py::apply_verified_patch()` :**
   - Avant `cleanup_worktree_best_effort(...)`, si `worktree_path` est un worktree Git valide, vérifier via `git -C <wt> status --porcelain -z` (hors `.gravity_verified.patch` et `EXCLUDED_TREE_DIRS`) que tous les fichiers modifiés/non suivis présents dans le worktree appartiennent à `extract_changed_files_from_diff(patch_text)`.
   - En cas de fichier non couvert (*fail-safe*), émettre un `[WARN]` explicite et **ne pas appeler `cleanup_worktree_best_effort()`** afin d'éviter toute destruction silencieuse.
3. **`plugin/workflows/swarm_wave.py::extract_wave_diffs()` :**
   - Remplacer `git add -N .` aveugle par `_read_worktree_patch(str(wt_path), "", task.get("target_files"))` (qui filtre déjà `.gravity_verified.patch`), vérifier fail-closed que `changed_files` n'est pas vide si `git status --porcelain` (filtré) est non vide, et préciser dans `reviewer_briefs[tid]` d'auditer **directement le fichier `.patch` extrait** (pas uniquement le worktree vivant).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md) :
  - `gravity-metrics` : `dev`, 100 % stdlib Python 3, 0 fichier workspace, `"python3"` conservé, `cli.py` non-interactif, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest discover -s tests`.
  - `gravity-workflow` : `dev`, 100 % stdlib Python 3, UTF-8 sans BOM / LF, `<= 5` fichiers code/task (`3` et `2`), `validate.py --strict`, `validate.py --workspace workspace-template --strict`, `agy plugin validate ./plugin --strict`, `test_unit.py`, `unittest discover -s tests`.
- **Phase 4 prévue (après accord Production) :** exécuter `cli.py record 4de96631-05df-4a6b-9b91-340e89391db1 -l "gravity-update-v1" --from-step 54 --force --workspace .` après réinstallation `--strict`.

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-metrics-fix-capture-truncation.md`](../tasks/2026-11-25-w1-metrics-fix-capture-truncation.md) — *Vague 1 (`gravity-metrics`) — Ancrage `expected_prompt` dans `lifecycle.py`/`pre_invocation_metrics.py` et option `--from-step` dans `cli.py` (`3` fichiers code).*
2. [`2026-11-25-w1-workflow-fix-untracked-patch.md`](../tasks/2026-11-25-w1-workflow-fix-untracked-patch.md) — *Vague 1 (`gravity-workflow`) — Intention-d'ajout sélective dans `_read_worktree_patch`, garde anti-perte dans `apply_verified_patch` et audit `.patch` dans `swarm_wave.py` (`2` fichiers code).*
