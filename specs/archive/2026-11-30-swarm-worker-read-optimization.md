# Optimisation du coût de lecture des workers Swarm

- **Spec ID :** `SPEC-WF-02`
- **Date :** 2026-11-30
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity-workflow`
- **Tasks :** [`2026-11-30-w1-workflow-swarm-read-optimization.md`](../../tasks/archive/2026-11-30-w1-workflow-swarm-read-optimization.md)

---

## 1. Problème & Critères de succès

80 à 90 % du coût en tokens d'une vague `/swarm` provient des lectures cumulées des workers :
- les builders relisent la `Spec source`, des modules entiers de 500–800 lignes et l'intégralité de `CHANGELOG.md` sur de nombreux tours séquentiels ;
- les reviewers `pro` relisent à la fois le `.patch` (limité à `-U3`) et les fichiers complets du worktree pour retrouver le contexte.

### Critères d'acceptation mesurables
- **`AC-1` (Briefs anti-lectures parasites & batching) :**
  - `_build_builder_brief` (`<= 700` car.) interdit la lecture de `Spec source` et du dépôt racine, impose la lecture fenêtrée (`StartLine`/`EndLine`, `CHANGELOG.md` `L1..40`) et le batching parallèle (`read_file` T1 → `edit_file` T2 → 1 commande vérif/tests), tout en conservant `git commit/push/tag` et `[Caveman: ...]`.
  - Le brief reviewer généré par `extract_wave_diffs` impose l'audit *patch-first* (`.patch` + plan uniquement, worktree fenêtré uniquement sur hunk ambigu, zéro lecture `Spec source`) tout en conservant `"Audite explicitement le fichier \`.patch\` extrait"`.
- **`AC-2` (Contexte diff `-U6` configurable) :**
  - `_read_worktree_patch` dans `patch_apply.py` accepte `context_lines: int = 3` (rétro-compatible : passe `("diff",)` si `3`, sinon `("diff", f"-U{max(0, int(context_lines))}")`).
  - `swarm_wave.py::extract_wave_diffs` utilise `DEFAULT_DIFF_CONTEXT_LINES = 6` par défaut, surchargeable via CLI `diff --context-lines <N>`.
- **`AC-3` (Context Pack AST déterministe `0` token) :**
  - Nouveau module `plugin/workflows/context_pack.py` (`< 260` L, 100 % stdlib Python 3.10+, séparation domaine pur / adapteur I/O) appelé par `swarm_wave.py prepare` (désactivable via `--no-context-pack`).
  - Parse les ancres `::symbole` / `~L<start>[-L<end>]` depuis `plan_file`, extrait via `ast.parse` les imports + symboles ciblés / plages fusionnées numérotées `L<n>:` + `CHANGELOG.md` `L1..40` si présent dans les cibles, borne la sortie à `24 000` octets, rejette path traversal & symlinks (`write_text_atomic`), retourne `None` proprement si `0` ancre résoluble (100 % rétro-compatible), expose `context_packs` dans le JSON `prepare` et `Ctx:` dans le brief builder, et est nettoyé de façon idempotente dans `cleanup_wave`.
- **`AC-4` (Option `--verify-summary` non-bloquante préservant `Porte 5`) :**
  - `swarm_wave.py diff` accepte `--verify-summary` répétable (`<TASK_ID>=<TEXT>` ou `<TEXT>` si `1` tâche), sanitizé sur 1 ligne (`<= 240` car.), injecté dans le brief reviewer avec la mention obligatoire `non vérifié à froid, ne dispense pas de l'audit du patch`.

## 2. Capacités existantes vérifiées

- `waves.py` (`gravity-architect`) impose déjà `<= 5` fichiers code et les ancres hybrides `::` / `~L` dans `plan_file` : aucune modification de `wave_plan_v1` ni de `gravity-architect` requise.
- `swarm_wave.py` (`448` L) et `patch_apply.py` (`538` L) disposent déjà de `write_text_atomic`, `_sanitize_name`, `MAX_BUILDER_BRIEF_CHARS = 700` et du nettoyage de worktrees ; `plugin/scripts/validators/plugin_validator.py` liste explicitement `WORKFLOW_LOCAL_MODULES`.
- Contrôle `IMPACT.md` (`App v2.35.2` / `CLI v1.5.16`) : compatible nativement avec `/swarm`, le sandboxing Linux/Windows et le repli Snap `/snap/bin/agy` (les packs vivent sous `wt_base`).

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Complet dans `gravity-workflow`** (`context_pack.py` + `swarm_wave.py` + `patch_apply.py` + `plugin_validator.py`) | 0 changement de schéma `wave_plan_v1`, 100 % rétro-compatible, couvre les 4 sources de sur-lecture | 4 fichiers code (`<= 5`), 1 nouveau module `< 260` L à tester | **Retenue** |
| **B — Quick win seul** (briefs + `-U6` sans Context Pack AST) | Très faible delta code | Laisse subsister les relectures exploratoires côté builder | Rejetée |
| **C — Enrichir `wave_plan_v1` côté `gravity-architect`** | Ancres déjà structurées en JSON | Couplage multi-dépôts inutile (YAGNI) alors que `plan_file` porte déjà les ancres | Rejetée |

## 4. Architecture retenue

- **Frontière domaine pur / adapteur I/O (`context_pack.py`) :**
  - Domaine pur (sans FS) : `parse_task_anchors`, `extract_python_slices`, `extract_text_slices`.
  - Adapteur I/O mince : `build_context_pack` avec vérification `relative_to(wt_path)`, rejet anti-symlink et écriture atomique via `write_text_atomic`.
- **Stockage & cycle de vie :**
  - Packs écrits sous `<worktree_base>/swarm-wave-<wave_slug>-ctx/<safe_tid>.md`.
  - Chemin persisté dans `context_pack_path` de `state.json`, exposé dans `context_packs` en sortie de `prepare_wave`, et supprimé (avec le dossier `-ctx` s'il est vide) par `cleanup_wave`.
- **Comportement fail-closed & dégradation gracieuse :**
  - Path traversal (`..` ou chemin absolu) ignoré ; symlink refusé (`ValueError` via `write_text_atomic`) ; `SyntaxError` Python replié sur plages `~L` ; `0` ancre résoluble -> retourne `None` sans erreur ; budget `MAX_BUILDER_BRIEF_CHARS = 700` garanti même avec `Ctx:`.
- **Plan de tests :**
  - Nouvelle suite unitaire `tests/test_context_pack.py` + enrichissement de `tests/test_swarm_wave.py`.
  - Vérifications obligatoires : `validate.py --strict`, `validate.py --workspace workspace-template --strict`, `test_unit.py`, `unittest discover -s tests`.

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md), [`templates/repo-standard.md`](../templates/repo-standard.md), [`tracking/antigravity/IMPACT.md`](../tracking/antigravity/IMPACT.md) et [`docs/contracts/wave-execution-contract.md`](../docs/contracts/wave-execution-contract.md).
- Invariants préservés : 100 % stdlib Python 3.10+, tous modules `plugin/**/*.py < 800` L, UTF-8 sans BOM, LF, `"context_pack"` ajouté à `WORKFLOW_LOCAL_MODULES` dans `plugin/scripts/validators/plugin_validator.py`, et `Porte 5` intacte (revue à froid non dispensée par `--verify-summary`).

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-WF-05` | `1` | `gravity-workflow` | [`2026-11-30-w1-workflow-swarm-read-optimization.md`](../tasks/2026-11-30-w1-workflow-swarm-read-optimization.md) | Briefs anti-lectures/batching, diff `-U6`, Context Pack AST `context_pack.py` et `--verify-summary` |
