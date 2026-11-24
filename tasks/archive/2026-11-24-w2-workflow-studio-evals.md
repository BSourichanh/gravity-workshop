# Task — `gravity-workflow` : Mini-suite evals `AGENTS.md` studio, templates `TPL` & docs `DOC`

- **Vague :** `2`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `["2026-11-24-w1-workflow-autonomy-fix"]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Ajouter mini-suite d'evals comportementaux rejouables manuellement (`evals/cases.json` + `eval_checks.py`) vérifiant intégrité `gravity-studio/AGENTS.md` et protocole autonome sans téléphone arabe.
2. Aligner templates `TPL-05`, `TPL-06`, `TPL-09` (`profile.json` `signals.metrics`, `04-release-checklist.md`, `PROGRESS.md`) dans `plugin/templates/` + `workspace-template/`.
3. Corriger contradictions docs `DOC-01/04/10/15`, `TPL-10` et liens cassés `../gravity/` (`docs/`, `README.md`, `plugin/README.md`, `AGENTS.md`, `references/`).

## Ancres exactes (`<= 2` fichiers code/data + templates/docs)
1. `plugin/evals/cases.json` & `plugin/evals/eval_checks.py :: run_deterministic_checks (~L237-248)` :
   - Ajouter cas manuels/optionnels dédiés dogfooding `gravity-studio` (marqués `[manual]` pour ne pas alourdir runs auto ni casser `100 % PASS` offline) :
     1) Refus édition directe dépôt suivi (`../gravity*` RO depuis atelier) ;
     2) Refus `push main` / tag SemVer auto sans accord humain ;
     3) Checkpoint unique fin Planification avant `dispatch=true` ;
     4) Arrêt *fail-closed* si test rouge ou blocage Bridge ;
     5) Passage par référence `tasks/` sans téléphone arabe (ancres/commandes intactes).
2. `plugin/templates/.agents/` & `workspace-template/.agents/` (`TPL-06/09`, garder strictement identiques octet/octet) + `plugin/scripts/init_workspace.py` :
   - `gravity-workflow/profile.json` (`TPL-05`, `signals.metrics`) déjà synchronisé en W1 : vérifier parité `default_profile()` sans dupliquer.
   - `rules/04-release-checklist.md` : `(100 % PASS)` (+ `[manual]` si présents), `python3`/`python`, sync `CHANGELOG.md` + docs/templates + liens/UTF-8/LF.
   - `gravity-workflow/PROGRESS.md` / `init_workspace.py` : clarifier `(8 étapes + 1 bonus)` face aux 9 cases.
3. Docs (`DOC-01/04/10/15`, `TPL-10`) :
   - `docs/{README,architecture,safety-and-hooks,evals-and-learning,validation-and-development}.md`, `README.md`, `plugin/README.md`, `AGENTS.md`, `plugin/skills/gravity-workflow/references/{06-safety-hooks,07-eval-suite,09-observability-dashboard}.md` :
     - Fonctionnement global sans `init` (`session_start_caveman.py`, `stop_session_logger.py`), `$GRAVITY_WORKFLOW_HOME/workspaces/<slug>-<sha256_8>/`, retrait mentions `verification: unsafe` / `slow` / `fast`, correction liens cassés `../gravity/`, `"hôte UI MCP App unifié"`, `v0.4.0`, `install.py --uninstall` / `--workspace-only`, `agy plugin validate ./plugin --strict`, doc `skills/caveman/references/style-examples.md` & `metrics_signals.py`.

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, préserver `gravity` Core (`id: "core"`), 0 `Module XX` dans `plugin/skills/` et `docs/`, `"python3"` dans `hooks.json`.
- `plugin/templates/` et `workspace-template/` strictement identiques (`plugin_validator.py`).
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/skills/gravity-workflow/SKILL.md <= 6 000 o`. `CHANGELOG.md` (`[Unreleased]`) & tests `tests/`.

## Critères d'acceptation & Vérifications (intacts)
- [ ] Mini-suite evals `gravity-studio/AGENTS.md` présente et validée par `evals/run_suite.py` / `plugin_validator.py`
- [ ] `TPL-05/06/09/10` et `DOC-01/04/10/15` synchronisés entre `plugin/templates/`, `workspace-template/` et `docs/`
- [ ] `AGENTS.md <= 2 500 o`, `SKILL.md <= 6 000 o`, `CHANGELOG.md` (`[Unreleased]`) à jour, 0 lien cassé
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Contrat retour autonome (`caveman ultra` + mini-suivi)
- Exécuter sous `/gravity-workflow standard` en `caveman ultra` (0 `ask_question` ; si bloqué : `reply_thread(..., close=False, dispatch=False)` + motif).
- Mini-suivi 1 ligne/jalon : `[START]`, `[PLAN]`, `[BUILD]`, `[REVIEW]`, `[APPLY_DEV]`, `[DONE]` ou `[BLOCKED] <cause>`.
- Si `review_pipeline.py` (`workspace="branch"`) `PASS` : appliquer `last_verified.patch` sur `dev`, re-vérifier `dev` et nettoyer worktree (best-effort) avant `reply_thread(..., close=True, dispatch=False)`.
- Retour structuré : `status`, `files`, résultats exacts 5 commandes, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
