# Task — `gravity-metrics` : Analytique vagues (`AUD-03-01`/`05`), `validate.py` & docs (`DOC-02`/`09`)

- **Vague :** `2`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `["2026-11-24-w1-metrics-lifecycle-fix"]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Corriger faux positifs `duplicate_role_spawns` sur enfants Bridge (`AUD-03-01`) et jalons multi-vagues (`AUD-03-05`) dans `collector.py`.
2. Durcir `validate.py` (`INT-01/03/04/06`) : enum `ui.mode`, `suggestedPrompts` erreur bloquante, BOM/LF complet, chemins machine.
3. Corriger contradictions `DOC-02` (`plugin.json:10` lecture seule) & `DOC-09` (`v0.5.1`, retrait mentions au futur, `SessionStart`), et libérer marge dans `plugin/rules/AGENTS.md` (`560/600 o`).

## Ancres exactes (`<= 2` fichiers code hors tests/docs)
1. `plugin/metrics/collector.py` *(changements bornés pour limiter croissance monolithe)* :
   - `dup_groups_map (~L2620-2653)` — exclure `source == "bridge"` (ou regrouper en intégrant `bridge_thread_id` / `source` afin que N dispatches Bridge vers N dépôts distincts ne comptent pas comme `duplicate_role_spawns`, fix `AUD-03-01`).
   - `_compute_session_milestones (~L2117-2298)` — aligner jalons sur les 4 phases (`Conception`, `Planification`, `Production`, `Validation`) + multi-vagues : ne pas figer `verif_step` au 1er callback si une nouvelle vague Bridge suit ; garder compatibilité JSON si absence de vague (`AUD-03-05`).
2. `plugin/scripts/validate.py :: validate_plugin (~L645-807)` :
   - `INT-01/03/04/06` : valider `ui.mode` contre `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}`, passer `suggestedPrompts != 3` + `<= 100 c` + format `/cmd — résumé` en erreur bloquante, scanner UTF-8 sans BOM + LF sur tous `.py/.md/.json`, détecter fuites chemins personnels OS (répertoires utilisateurs Windows/macOS/Linux et URI `file:`, hors fixtures tests).
3. Docs & manifests (`DOC-02`, `DOC-09`) :
   - `plugin/plugin.json` : corriger `suggestedPrompts[0]` en formulation lecture seule stricte (`<= 100 c`, ex. `"/gravity-metrics — Ouvrir le dashboard coûts/cache en lecture seule"`).
   - `README.md`, `plugin/README.md`, `plugin/config/module.json`, `AGENTS.md`, `plugin/skills/gravity-metrics/SKILL.md` (`<= 6 000 o`), `plugin/rules/AGENTS.md` (`<= 600 o`, mentionner auto-start `/gravity-architect "<instruction>"` + `cli.py start` en restant sous budget) : aligner `v0.5.1`, retirer mentions au futur (`"future unified UI host"`, `"futurs signaux"`...), documenter `SessionStart` (`session_start_metrics.py`, `session_meta.json`).

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **jamais `/metrics`**, 0 fichier workspace, 0 `.html` disque, `"python3"` dans `hooks.json`/`mcp_config.json`, `cli.py add` exige UUID ou `--latest`, `--gravity-window`, 0 terme interdit.
- Tests isolés `TemporaryDirectory` couvrant `dup_groups_map` (enfants Bridge distincts = `0` duplicate), `_compute_session_milestones` multi-vagues, `validate.py` (`INT-01/03/04/06`).
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md <= 600 o`, `SKILL.md <= 6 000 o`. `CHANGELOG.md` (`[Unreleased]`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] Enfants Bridge multi-dépôts ne génèrent `0` faux positif `duplicate_role_spawns` (`AUD-03-01`)
- [ ] Jalons `_compute_session_milestones` gèrent Vague 1 -> Vague 2 -> Validation (`AUD-03-05`)
- [ ] `DOC-02`, `DOC-09`, `INT-01/03/04/06`, `rules/AGENTS.md <= 600 o`, `CHANGELOG.md` (`[Unreleased]`) synchronisés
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
- Retour structuré : `status`, `files`, résultats exacts 3 commandes, taille octets `rules/AGENTS.md`, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
