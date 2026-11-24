# Task — `gravity-workflow` : Fix `PreToolUse` lecture (`AUD-03-03`), mode Bridge autonome & intégrité

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `[]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Corriger faux positif `PreToolUse` `AUD-03-03` sur `python -c` lecture seule ciblant chemins protégés.
2. Fiabiliser exécution autonome sous Bridge : appliquer `last_verified.patch` sur `dev` après `PASS`, re-vérifier `dev`, nettoyer worktree résiduel (best-effort), imposer `caveman ultra` + mini-suivi 1 ligne/jalon, 0 `ask_question`.
3. Durcir `plugin_validator.py` (`INT-01/03/04/06/09`) et compacter `SKILL.md` (`5 996/6 000 o`) vers `references/`.

## Ancres exactes (`<= 3` fichiers code hors tests/docs)
1. `plugin/hooks/policy/python_ast.py` :
   - `_inspect_pass2_ast_nodes (~L1163-1222)` & `_raw_code_hard_deny_check (~L571-587)` — distinguer opérations lecture seule (`read_text`, `read_bytes`, `open(..., 'r')`, `stat`, `exists`, `is_file`, `is_dir`, `glob`, `rglob`, `iterdir`, `listdir`, `scandir`, `splitlines`) vs écriture/mutation/suppression (`write_text`, `write_bytes`, `open` mode `w/a/x/+`, `unlink`, `rmdir`, `rename`, `replace`, `chmod`, `shutil.*`, `os.remove`, `subprocess` mutation) sur chemins `is_harness_protected`. Toujours bloquer mutation ; autoriser lecture pure.
2. `plugin/scripts/validators/plugin_validator.py :: validate_plugin (~L278-445)` :
   - Aligner enum `ui.mode` `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}`.
   - `INT-01/03/04/06/09` : `suggestedPrompts <= 100 c` format `/cmd — résumé` en erreur, BOM/LF complet `.py/.md/.json`, détection chemins machine (hors fixtures tests), égalité `profile.json == default_profile()` (`signals.metrics`) et correspondance `workspace-template/.agents/gravity-workflow/{PROGRESS.md,observability/live_state.json}` vs `init_workspace.py`.
3. `plugin/workflows/review_pipeline.py` :
   - `_safe_save_verified_patch (~L161-174)` & `_read_worktree_patch (~L186-235)` — helper/contrat propre d'application patch vérifié sur workspace appelant + purge worktree best-effort.
   - `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md` — protocole autonome Bridge (`caveman ultra`, mini-suivi `[START]/[PLAN]/[BUILD]/[REVIEW]/[APPLY_DEV]/[DONE|BLOCKED]`, 0 `ask_question`, appliquer `last_verified.patch` sur `dev` + re-vérifier avant `reply_thread`, 0 `commit`/`push`/`tag`).
   - Compacter `plugin/skills/gravity-workflow/SKILL.md` (`<= 6 000 o`, libérer marge >= 400 o via déport `references/`).

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, préserver `gravity` Core (`id: "core"`), 0 `Module XX` dans `plugin/skills/` et `docs/`, `"python3"` dans `hooks.json`.
- Garder `plugin/templates/` et `workspace-template/` strictement synchronisés octet par octet (`plugin_validator.py`).
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/skills/gravity-workflow/SKILL.md <= 6 000 o`, `plugin/skills/caveman/SKILL.md <= 6 000 o`.
- Mettre à jour `CHANGELOG.md` (`[Unreleased]`) et tests isolés `TemporaryDirectory` (`tests/test_validators.py`, `tests/` policy AST `python_ast.py`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `python -c` lecture seule sur chemins protégés autorisé ; écriture/suppression sur chemins protégés bloquée
- [ ] `plugin_validator.py` vérifie `ui.mode`, `suggestedPrompts`, BOM/LF complet, chemins machine, `profile.json`/`PROGRESS.md`/`live_state.json`
- [ ] Protocole Bridge autonome documenté (`last_verified.patch` appliqué sur `dev`, `caveman ultra`, mini-suivi) et `SKILL.md` compacté (`<= 5 600 o` recommandé)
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
