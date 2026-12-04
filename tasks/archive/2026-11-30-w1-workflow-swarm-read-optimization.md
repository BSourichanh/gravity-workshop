# Task — `gravity-workflow` : Optimisation lectures workers Swarm (briefs, -U6, Context Pack AST, --verify-summary)

- **Task ID :** `TASK-WF-05`
- **Spec ID :** `SPEC-WF-02`
- **Spec source :** `specs/archive/2026-11-30-swarm-worker-read-optimization.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Optimisation lectures workers Swarm`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Réduire le coût de lecture en tokens des builders et reviewers `/swarm` sans modifier `wave_plan_v1` ni `gravity-architect` :
1. Resserrer les briefs builder et reviewer pour supprimer les lectures parasites (`Spec source`, fichiers complets, `CHANGELOG.md` entier) et imposer le batching parallèle.
2. Passer le contexte `git diff` extrait par `swarm_wave.py diff` à `-U6` par défaut (configurable).
3. Générer un Context Pack AST déterministe (`0` token LLM) dans `swarm_wave.py prepare` via `plugin/workflows/context_pack.py`, nettoyé automatiquement par `cleanup_wave`.
4. Ajouter l'option `--verify-summary` sur `swarm_wave.py diff` pour transmettre un résumé de vérification non-bloquant au reviewer tout en préservant intégralement la `Porte 5`.

## Décisions figées
- **Décision 1 :** Garder `wave_plan_v1` et `gravity-architect` inchangés ; parser les ancres directement depuis `plan_file` dans `plugin/workflows/context_pack.py`.
- **Décision 2 :** Séparer dans `context_pack.py` (`< 260` L) le domaine pur (`parse_task_anchors`, `extract_python_slices`, `extract_text_slices`) de l'adapteur I/O (`build_context_pack` avec `relative_to`, anti-symlink et `write_text_atomic`), avec `DEFAULT_MAX_PACK_BYTES = 24_000`, `CHANGELOG_HEAD_LINES = 40`, repli `~L` si `SyntaxError`, et retour `None` si `0` ancre résoluble.
- **Décision 3 :** Conserver la rétro-compatibilité de `_read_worktree_patch(..., context_lines: int = 3)` dans `patch_apply.py` (`("diff",)` si `3`, sinon `("diff", f"-U{max(0, int(context_lines))}")`), et utiliser `DEFAULT_DIFF_CONTEXT_LINES = 6` dans `swarm_wave.py::extract_wave_diffs`.
- **Décision 4 :** Sanitiser `--verify-summary` sur 1 ligne (`<= 240` car.) et injecter systématiquement la mention `non vérifié à froid, ne dispense pas de l'audit du patch`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/workflows/context_pack.py` *(nouveau, code)*
  - `plugin/workflows/swarm_wave.py` *(code)*
  - `plugin/workflows/patch_apply.py` *(code)*
  - `plugin/scripts/validators/plugin_validator.py` *(code)*
  - `tests/test_context_pack.py` *(nouveau, test)*
  - `tests/test_swarm_wave.py` *(test)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `gravity-architect`, `gravity`, `gravity-metrics`, schéma `wave_plan_v1`, `hooks/`, `_shared/`.

## Ancres exactes
- `plugin/workflows/context_pack.py::build_context_pack (~L1-L260)` — *nouveau module stdlib pur (`parse_task_anchors`, `extract_python_slices`, `extract_text_slices`, `build_context_pack`, `DEFAULT_MAX_PACK_BYTES = 24_000`, `CHANGELOG_HEAD_LINES = 40`, anti-traversal, `write_text_atomic`)*
- `plugin/workflows/patch_apply.py::_read_worktree_patch (~L181-L220)` — *ajouter paramètre `context_lines: int = 3` (`("diff",)` si `3`, sinon `("diff", f"-U{max(0, int(context_lines))}")`)*
- `plugin/workflows/swarm_wave.py::_COMPACT_HYGIENE (~L15-L22)` — *constante `DEFAULT_DIFF_CONTEXT_LINES = 6` + hygiène compacte anti-`Spec source` / `StartLine`/`EndLine` / `CHANGELOG` `L1..40` / batching parallèle*
- `plugin/workflows/swarm_wave.py::_build_builder_brief (~L143-L161)` — *intégrer `Ctx:` optionnel + directives anti-lectures/batching en respectant strictement `<= 700` car., `git commit/push/tag` et `[Caveman:`*
- `plugin/workflows/swarm_wave.py::prepare_wave (~L189-L250)` — *paramètre `generate_context_pack: bool = True`, génération dans `<wt_base>/swarm-wave-<wave_slug>-ctx/<safe_tid>.md`, stockage `context_pack_path` dans `state.json` et `context_packs` dans le retour*
- `plugin/workflows/swarm_wave.py::extract_wave_diffs (~L270-L324)` — *paramètres `context_lines: int = DEFAULT_DIFF_CONTEXT_LINES` et `verify_summaries: Optional[Dict[str, str]] = None`, brief reviewer patch-first conservant `"Audite explicitement le fichier \`.patch\` extrait"` et mention `non vérifié à froid` si summary fourni*
- `plugin/workflows/swarm_wave.py::cleanup_wave (~L365-L392)` — *supprimer les fichiers `context_pack_path` (et dossier `-ctx` vide) de façon idempotente et anti-symlink*
- `plugin/workflows/swarm_wave.py::main (~L398-L445)` — *CLI flags `prepare --no-context-pack`, `diff --context-lines <N>`, `diff --verify-summary <TASK_ID=TEXT|TEXT>` (répétable)*
- `plugin/scripts/validators/plugin_validator.py::WORKFLOW_LOCAL_MODULES (~L56-L63)` — *ajouter `"context_pack"` dans `WORKFLOW_LOCAL_MODULES`*
- `tests/test_context_pack.py` — *nouvelle suite unitaire complète sur le domaine pur + adapteur I/O (AST, fusion plages, `SyntaxError`, `CHANGELOG.md` `L1..40`, troncature, path traversal, symlinks, 0 ancre -> `None`)*
- `tests/test_swarm_wave.py` — *tests briefs `<= 700` car. (avec/sans `Ctx:`), génération + cleanup Context Pack, `--no-context-pack`, `-U6` par défaut vs `--context-lines 3`, brief reviewer patch-first et `--verify-summary` (`non vérifié à froid`)*
- `CHANGELOG.md` — *entrée `[Unreleased]` (`### Added` / `### Changed`) en worktree*

## Invariants à respecter
- Branche cible `dev`, 100 % stdlib Python 3.10+, tous les modules `plugin/**/*.py < 800` L (`context_pack.py < 260` L), UTF-8 sans BOM, LF.
- Zéro `git commit`, `git push` ou `git tag` dans le worktree.
- Ne casser aucune assertion existante de `tests/test_swarm_wave.py` (`len(brief) <= 700`, `"git commit/push/tag"`, `"[Caveman:"`, `"SECRET_INLINE_MARKER"` absent, `"Audite explicitement le fichier \`.patch\` extrait"` présent).
- Ne jamais affaiblir `Porte 5` : `--verify-summary` reste informatif avec mention `non vérifié à froid, ne dispense pas de l'audit du patch`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `AC-1` : Briefs builder (`<= 700` car.) et reviewer conformes anti-lectures parasites + batching.
- [x] `AC-2` : `_read_worktree_patch(..., context_lines=3)` rétro-compatible et `extract_wave_diffs` à `-U6` par défaut (`--context-lines` CLI).
- [x] `AC-3` : `context_pack.py` déterministe, borné à `24 000` o, anti-traversal/anti-symlink, intégré dans `prepare_wave` (`--no-context-pack`) et nettoyé dans `cleanup_wave`.
- [x] `AC-4` : `--verify-summary` sanitizé (`<= 240` car., 1 ligne) dans `diff` avec mention `non vérifié à froid, ne dispense pas de l'audit du patch`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
