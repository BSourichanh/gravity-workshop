# Task — `gravity-workflow` : Runner de vagues natif (`wave_runner.py`), watchdog & tests rapides

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Remplacer l'orchestration Bridge double couche par un moteur de vague 100 % natif (`wave_runner.py` sous `run_workflow`), doté de `git worktree` temporaires multi-dépôts, d'un watchdog dur (`Builder 15m`, `Reviewer 6m`), du saut automatique de `Planner` quand `plan_file` est fourni, d'isolation *fail-isolated* entre dépôts et de l'accélération de la suite `unittest` (`~480s → < 45–60s`).

## Décisions figées
- Décision 1 & 2 : Production 100 % native via `run_workflow` (`parallel`) par défaut (`/swarm` réservé aux chantiers couplés) ; 0 dépendance active vers `gravity-bridge`.
- Décision 3 & 6 : `wave_runner.py` gère des `git worktree` temporaires sous `$GRAVITY_HOME/workflow/worktrees/<repo>-<id>`, encapsule chaque dépôt en *fail-isolated* (`try/except`), applique automatiquement sur `dev` en `PASS` (`apply_on_pass=True`), nettoie en `try/finally` et impose `asyncio.wait_for` (`900s` `Builder`, `360s` `Reviewer`).
- Décision 4 & 5 : `plan_file` lu en Python à `0` token LLM (`skip_separate_planner=True`), routage `quick`/`standard`/`deep` depuis la task ; `test_install.py` + `test_uninstall.py` accélérés (`< 45–60s`) tout en gardant `test_fresh_install_and_strict_validation` et `test_rollback_on_validation_failure` en E2E réel non mocké.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `patch_apply.py` (helpers worktree multi-dépôts + extraction `changed_files`), `review_pipeline.py` (`plan_file`, watchdog, directives anti-polling/PowerShell/`EndLine`), `wave_runner.py` (nouveau `< 600 L`), `metrics_signals.py` (retrait usage actif Bridge), accélération `test_install.py`/`test_uninstall.py`, tests `test_wave_runner.py` et docs/skills/CHANGELOG.
- **Exclu :** modification des hooks `plugin/hooks/policy/` ou `plugin/scripts/validators/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/workflows/patch_apply.py::cleanup_worktree_best_effort (~L91-L134)` — ajouter `create_repo_worktree(repo_root, worktree_base, run_id)` (worktree détaché sous `$GRAVITY_HOME/workflow/worktrees/<repo>-<id>`), `extract_changed_files_from_diff(diff_text, max_items=20)` et sécuriser `_is_protected_cleanup_target (~L70-L88)` + `cleanup_worktree_best_effort` pour ces worktrees.
- `plugin/workflows/review_pipeline.py::_load_level_preset (~L191-L231)` — supporter `Args.plan_file` (lecture UTF-8 Python à `0` token forçant `skip_separate_planner=True`), watchdog `asyncio.wait_for` (`builder_timeout_s=900`, `reviewer_timeout_s=360`), retour `changed_files` (`1..20`), directives Builder (`WaitMsBeforeAsync=10000`, `NotificationTimeoutSeconds=120..300`, 0 `manage_task(status)` avant notification, PowerShell `;` sans `&&`, `EndLine` absolu) et chemin exact `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`.
- `plugin/workflows/wave_runner.py::run_wave (~L1-L1)` — nouveau script `run_workflow` natif multi-dépôts (`< 600 L`, 100 % stdlib) : lit `tasks/*.md` + `<repo>/AGENTS.md` en Python (`0` token), exécute `parallel(items, _run_single_task)` fail-isolated via `create_repo_worktree` + `Builder` + `Reviewer` (`quick`/`standard`/`deep`, 0 `Planner`), applique sur `dev` (`apply_on_pass=True`) et nettoie en `try/finally`, retourne JSON compact (`<= 10` lignes/dépôt).
- `plugin/observability/metrics_signals.py::collect_metrics_signals (~L104-L194)` — retirer l'usage actif Bridge (conserver compatibilité API ou neutre sans lecture live Bridge).
- `tests/test_install.py::TestGravityInstaller (~L39-L753)` — garder `test_fresh_install_and_strict_validation` et `test_rollback_on_validation_failure` non mockés ; passer `--skip-validate` (ou mock `run_plugin_validation`/`run_fix_python_cmd`) sur les autres cas répétitifs.
- `tests/test_uninstall.py::TestGravityUninstaller (~L38-L598)` — passer `--skip-validate` dans `_run_install_quiet` / installations préparatoires pour abaisser toute la suite `tests/` sous `< 45–60s`.
- `tests/test_wave_runner.py` — couvrir `create_repo_worktree`, `cleanup_worktree_best_effort`, isolation fail-isolated, watchdog timeout, `plan_file` sans `Planner`, routage `quick`/`standard` et `changed_files <= 20`.
- `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md` — documenter le protocole natif `wave_runner.py`, `/swarm` hybride, directives anti-polling/PowerShell et chemin exact des références.
- `plugin/skills/gravity-workflow/SKILL.md` — mettre à jour le routage natif (`<= 6 000` octets).
- `docs/observability.md` — retirer références actives Bridge côté métriques/signaux.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, `"python3"` dans `hooks.json`, préserver Core (`id: "core"`), `plugin/templates/` et `workspace-template/` synchronisés octet par octet, `SKILL.md <= 6 000 o`.
- Aucune dépendance codée en dur vers `gravity-bridge`.
- Mettre à jour `README.md` (runner natif `wave_runner.py` / `/swarm` sans Bridge) et `CHANGELOG.md` sous `[Unreleased]`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `wave_runner.py` exécute un lot multi-dépôts *fail-isolated* avec `git worktree`, watchdog `15m/6m`, `apply_on_pass=True`, `skip_separate_planner=True` sur `plan_file` et résumé JSON `<= 10` lignes/dépôt.
- [ ] Suite complète `tests/` exécutée en `< 60s` avec `test_fresh_install_and_strict_validation` et `test_rollback_on_validation_failure` non mockés.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir patch vérifié / fichiers modifiés, `changed_files` (`1..20`), durée exacte et résultat des 5 commandes de vérification, et entrée `CHANGELOG.md` proposée.
