# Task — `gravity-architect` : Migration `tasks/`, validateur vagues (`core/waves.py`) & templates

- **Vague :** `1`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `[]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Migrer couche atelier `handoffs/` -> `tasks/` et `AUTO:START:project-handoffs:` -> `AUTO:START:project-tasks:` (**sans rétrocompatibilité** `handoffs/`).
2. Corriger `render_delta_markdown` pour afficher specs et `tasks/` actifs par vague.
3. Créer validateur déterministe de vagues `plugin/core/waves.py` (`<= 1` task/dépôt/vague, fichiers disjoints, DAG acyclique, ancres hybrides `:: (~L)`, `<= 5` fichiers code/task).
4. Aligner `plugin/templates/` (`TPL-02/03/04/07/08` + `task-template.md` + `projects.json` `verify_commands`/`post_commit_install_cmd`) + `DOC-08`.

## Ancres exactes (`<= 3` fichiers code hors templates/tests/docs)
1. `plugin/core/io_utils.py` :
   - `parse_artifact_file (~L578-597)` — parser métadonnées `Vague`, `Dépôt cible`, `Dépendances`, `Profil workflow`, `Ancres` / `Fichiers cibles`.
   - `scan_md_dir (~L600-608)` & `collect_concept_artifacts (~L611-620)` — scanner `tasks/` et `tasks/archive/` (remplacer `handoffs/` sans rétrocompatibilité).
2. `plugin/core/renderers.py` :
   - `render_delta_markdown (~L211-276)` — inclure specs actives et `tasks/` actifs groupés par vague/statut dans `delta.md`.
   - `format_project_handoffs_block (~L345-365)` -> renommer `format_project_tasks_block` + `AUTO:START:project-tasks:<id>` et `AUTO:START:ecosystem-artifacts` (`tasks/`).
   - `build_ecosystem_blocks (~L368-439)` & `apply_auto_doc_updates (~L500-556)` — aligner libellé `Espace de conception` et marqueurs `tasks`.
3. `plugin/core/waves.py` *(NOUVEAU, `<= 650 L`)* :
   - `validate_waves(tasks, projects_cfg=None)` + CLI `--check-waves`: vérifier *fail-closed* : (a) `<= 1` task par `target_project` dans chaque `wave`, (b) `target_files` disjoints dans chaque `wave`, (c) DAG acyclique (`wave(dep) < wave(task)`), (d) présence ancre hybride (`::` ou `~L`) par fichier code cible, (e) `<= 5` fichiers code (hors tests/docs) par task.
4. `plugin/templates/` (`TPL-02/03/04/07/08`) :
   - Remplacer `handoff-template.md` par `task-template.md` (champs `Vague`, `Dépôt cible`, `Dépendances`, `Profil workflow`, `Ancres exactes`, contrat retour `caveman ultra` + `last_verified.patch`).
   - Mettre à jour `spec-template.md`, `project-card-template.md` (`AUTO:START:project-tasks:<id>`, `Installé local`, 3 puces Invariants), `audit-code-template.md`, `AGENTS.md` (`/gravity-architect sync --commit`), `ECOSYSTEM.md`, `projects.json` (champs optionnels `verify_commands` par projet et `post_commit_install_cmd` racine).
   - Mettre à jour `plugin/scripts/validate.py` (`REQUIRED_TEMPLATES` remplace `handoff-template.md` par `task-template.md`).

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **0 `shell=True`**, **0 fuite chemin/projet tiers** dans `plugin/`, **aucun atelier suivi Git**, **`plugin/core/` `<= 650 L` par module**.
- Adapter tests existants impactés par renommage `handoffs/` -> `tasks/` + ajouter tests isolés `TemporaryDirectory` pour `core/waves.py` et `render_delta_markdown`.
- `CHANGELOG.md` (`[Unreleased]` : fusionner entrées contradictoires `DOC-08`) et `README.md` (`v0.5.1`, classement `plugin/core/`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `tasks/` et `AUTO:START:project-tasks:` actifs sans rétrocompatibilité `handoffs/`
- [ ] `render_delta_markdown` restitue specs et `tasks/` actifs
- [ ] `core/waves.py` rejette collision dépôt/vague, collision fichiers, cycle/ordre DAG invalide, absence ancres et `> 5` fichiers code
- [ ] `plugin/templates/` synchronisés (`task-template.md`, `projects.json` `verify_commands`), `DOC-08` corrigé, `plugin/core/* <= 650 L`
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Contrat retour autonome (`caveman ultra` + mini-suivi)
- Exécuter sous `/gravity-workflow standard` en `caveman ultra` (0 `ask_question` ; si bloqué : `reply_thread(..., close=False, dispatch=False)` + motif).
- Mini-suivi 1 ligne/jalon : `[START]`, `[PLAN]`, `[BUILD]`, `[REVIEW]`, `[APPLY_DEV]`, `[DONE]` ou `[BLOCKED] <cause>`.
- Si `review_pipeline.py` (`workspace="branch"`) `PASS` : appliquer `last_verified.patch` sur `dev`, re-vérifier `dev` et nettoyer worktree (best-effort) avant `reply_thread(..., close=True, dispatch=False)`.
- Retour structuré : `status`, `files`, résultats exacts 3 commandes, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
