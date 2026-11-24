# Task — `gravity-metrics` : Auto-start `/gravity-architect`, nommage `NFKD`, `cli start` & fix `esc`

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `[]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Démarrer session Gravity/metrics automatiquement et de façon idempotente sur `/gravity-architect "<instruction>"` (jamais sur `/gravity-architect` vide ni sous-commandes maintenance).
2. Ajouter `cli.py start` et corriger bugs nommage explicite (`_GRAVITY_LEADING_AXES_RE`, `slugify_label` `NFKD`, `suggest_auto_label`).
3. Réparer test `dev` cassé (`75/76`) `test_markdown_view_no_loop_on_gt_entities` (`ReferenceError: esc`) et isoler `ANTIGRAVITY_BRAIN_DIR` dans `validate.py`.

## Ancres exactes (`<= 5` fichiers code hors tests/docs)
1. `plugin/hooks/pre_invocation_metrics.py :: main (~L439-500)` :
   - Intercepter `^/gravity-architect(?::gravity-architect)?\s+(?!(?:init|add|sync|status|archive|audit)\b)(.+)` (ignorer vide et sous-commandes maintenance).
   - Garde double idempotence : **uniquement** `invocationNum == 0` ET jamais écraser si capture active ouverte existe déjà pour `cid`.
   - Dériver label explicite nettoyé (`NFKD` + suppression commandes + `4-5` mots clés, préfixe `architect-<slug>` ou `<slug>`) et appeler `start_active_capture(..., overwrite=False)` avant `emit_passthrough()`.
2. `plugin/metrics/lifecycle.py :: start_active_capture (~L165-192)` & `plugin/scripts/cli.py :: build_parser (~L311-394)`, `main (~L397-401)` :
   - Ajouter `overwrite: bool = False` dans `start_active_capture()` (si `False` et `cid` déjà actif, retourner capture existante sans écraser `start_step`/`label`).
   - Ajouter sous-commande `cli.py start <cid> -l "<label>" [--step N] [--workspace .]`.
3. `plugin/metrics/collector.py` :
   - `_GRAVITY_LEADING_AXES_RE (~L61-65)` — boucler pour retirer toutes `/cmd` en tête (`gravity*`, `boost`, `grill-me`, `plan`, `caveman`) + mots-clés `quick|standard|deep|evo|init|add|sync|status|archive|audit|dashboard|help`.
   - `slugify_label (~L494-507)` — normaliser accents via `unicodedata.normalize("NFKD", ...)` ASCII avant slugification (`"créer"` -> `"creer"`, `"écosystème"` -> `"ecosysteme"`).
   - `suggest_auto_label (~L522-554)` — étendre à `4-5` mots clés explicites.
4. `plugin/scripts/validate.py :: _run_hook_dry_runs (~L328-445)` :
   - Isoler `ANTIGRAVITY_BRAIN_DIR` sur `TemporaryDirectory` dans les dry-runs hooks (éviter scan `~/.gemini/antigravity/brain` + timeouts `5s`).
5. `tests/test_lifecycle_and_ux_v050.py :: test_markdown_view_no_loop_on_gt_entities (~L448-473)` *(vérifier compatibilité avec `plugin/mcp/ui/markdown_view.py :: MARKDOWN_VIEW_JS (~L4-37)` et `plugin/mcp/ui/app_js.py :: esc (~L89-96)`)* :
   - Définir `esc` dans le harnais Node du test (aligné sur `app_js.py:89` ; ne pas dupliquer sous `escapeHtml`) et vérifier non-double-échappement `&gt;`.

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **jamais `/metrics`**, 0 fichier workspace, 0 `.html` disque, `"python3"` dans `hooks.json`/`mcp_config.json`, `cli.py add` exige UUID ou `--latest`, `--gravity-window`, 0 terme interdit.
- Tests isolés `TemporaryDirectory` (0 touche `~/.gemini/`) couvrant `pre_invocation_metrics` (`invocationNum=0` vs `>0`, non-écrasement, commandes vides/maintenance ignorées), `cli.py start`, `slugify_label` `NFKD`, `_GRAVITY_LEADING_AXES_RE`, `test_markdown_view_no_loop_on_gt_entities`.
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md <= 600 o`, `SKILL.md <= 6 000 o`. `CHANGELOG.md` (`[Unreleased]`) mis à jour.

## Critères d'acceptation & Vérifications (intacts)
- [ ] `/gravity-architect "<instruction>"` démarre capture metrics idempotente (`invocationNum == 0`, non-écrasement) avec label explicite `NFKD`
- [ ] `/gravity-architect` vide et `/gravity-architect status|sync|archive|init|add|audit` NE démarrent pas de capture
- [ ] `cli.py start` fonctionne ; `test_markdown_view_no_loop_on_gt_entities` passe (`76/76+`) ; `validate.py` isole `ANTIGRAVITY_BRAIN_DIR`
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
