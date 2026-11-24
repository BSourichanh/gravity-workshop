# Task — `gravity-architect` : `/gravity-architect` vide 0-token, hygiène `INT-07` & `SKILL.md` 4 phases

- **Vague :** `2`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `["2026-11-24-w1-architect-tasks-waves"]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. `/gravity-architect` vide -> rendu 0-token `PreInvocation` (`atelier_status.py`) : specs actives, `tasks/` par vague, état Bridge RO (`?mode=ro` sur `bridge.db`), alertes hygiène — **0 écriture, 0 capture metrics**.
2. Adapter `install.py` + `validate.py` pour `hooks.json` Windows (`fix_python_cmd`) et durcir `INT-01/03/06/07` (drift `_TEMPLATE.md`, liens cassés/`file:`, budgets `AGENTS.md`).
3. Refondre `SKILL.md` (`<= 6 000 o`) + `references/` autour cycle **4 phases** (`Conception -> Planification -> Production -> Validation`), ancres `research`, `core/waves.py`, 1 seul checkpoint, dogfooding (réinstall fin Validation uniquement).

## Ancres exactes (`<= 5` fichiers code hors tests/docs)
1. `plugin/scripts/atelier_status.py` *(NOUVEAU)* :
   - Lecture seule pure (`0` écriture atelier) : résout workspace courant, collecte specs actives + `tasks/` par vague/statut (`io_utils`), sonde Bridge SQLite en `?mode=ro` (`$GRAVITY_BRIDGE_HOME/bridge.db` > `$GRAVITY_HOME/bridge/bridge.db` si présent : threads `open`, jobs `queued|claimed|dispatched`), vérifie alertes hygiène (`ECOSYSTEM.md`/`AGENTS.md` budgets, liens, drift), affiche markdown compact + actions suggérées (`reprendre`, `"/gravity-architect <instruction>"`, `sync`).
2. `plugin/hooks/pre_invocation_architect.py` *(NOUVEAU)* + `plugin/hooks.json` *(NOUVEAU, emplacement racine plugin standard validé par `agy`)* :
   - Hook `PreInvocation` 0-token (`terminationBehavior: "terminate"`, `metadata.user_markdown`) actif **uniquement** sur `/gravity-architect` sans argument (vide) et `invocationNum == 0`.
   - Source `plugin/hooks.json` garde `"python3"`.
3. `install.py :: install_copy (~L218-322)` + `plugin/scripts/validate.py :: validate_plugin (~L513-544)`, `main (~L547-576)` :
   - Ajouter helper `fix_python_cmd()` (`--no-fix-python` support) pour réécrire `"python3"` dans `hooks.json` installé sur Windows (source reste `"python3"`).
   - `validate.py` (`INT-01/03/06`) : enum `ui.mode` unifié (conserver tolérance `"native-mcp-app"` uniquement si test existant l'exige ou mettre test à jour aligné), SemVer strict, types `displayName`/`author`/`homepage`/`repository`, `suggestedPrompts <= 100 c` `/cmd — résumé` en erreur, BOM/LF complet `.py/.json/.md` + `10` `REQUIRED_TEMPLATES`, validation `plugin/hooks.json`.
4. `plugin/scripts/sync_tracking.py :: main (~L196-236)` *(et `plugin/core/delta.py` si helper hygiène ajouté ; rester `<= 650 L`/module)* :
   - `INT-07` : alerte informative non bloquante si `_TEMPLATE.md` atelier (`specs/_TEMPLATE.md`, `tasks/_TEMPLATE.md`, `audits/code/_TEMPLATE.md`, `tracking/projects/_TEMPLATE.md`) dérive de `plugin/templates/`, si lien relatif cassé ou `file:` apparaît en Hot/`audits/*/README.md`, ou si budget `AGENTS.md` / `ECOSYSTEM.md` dépassé.
5. `plugin/skills/gravity-architect/SKILL.md` (`<= 6 000 o`) + `references/` + `plugin/rules/AGENTS.md` (`<= 600 o`) :
   - Décrire strictement : vide = état consultatif (`0` capture), `"<instruction>"` = 4 phases (`Conception` `research`+`/grill-me`+`/plan` -> `Planification` ancres `research` + `tasks/` + `core/waves.py` + `1` checkpoint via artefact `RequestFeedback=True` **et/ou `ask_question` explicite** car bouton `Proceed` absent sur certaines surfaces -> `Production` Bridge `batch_id` + mini-checkpoint `dev` -> `Validation` `verify_commands` + commit/push `dev` + archive + docs écosystème + réinstall fin Validation uniquement + récap + `metrics archive`).

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **0 `shell=True`**, **0 fuite chemin/projet tiers**, **aucun atelier suivi Git**, **`plugin/core/` `<= 650 L`**.
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md <= 600 o`, `SKILL.md <= 6 000 o`.
- `README.md`, `plugin/README.md`, `CHANGELOG.md` (`[Unreleased]`) synchronisés ; tests isolés `TemporaryDirectory` (`atelier_status`, `pre_invocation_architect` 0-token vs args, `fix_python_cmd`, `INT-07` drift/liens).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `/gravity-architect` vide rend état consultatif + Bridge RO + alertes à `0` token (`invocationNum == 0`) ; `/gravity-architect "<instruction>"` passe au LLM
- [ ] `install.py` adapte `hooks.json` sous Windows ; source garde `"python3"`
- [ ] `sync_tracking.py` remonte alertes `INT-07` ; `validate.py` applique `INT-01/03/06` ; `SKILL.md <= 6 000 o`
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
- Retour structuré : `status`, `files`, résultats exacts 3 commandes, taille octets `SKILL.md` + `rules/AGENTS.md`, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
