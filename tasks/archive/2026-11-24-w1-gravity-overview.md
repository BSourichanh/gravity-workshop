# Task — `gravity` : Parcours `/gravity` vide 0-token (`--overview`), sonde Windows & fix `ateliers.json`

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `[]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. `/gravity` sans argument -> état `$GRAVITY_HOME` + santé réelle modules (`[OK]/[WARN]/[ERR]`) + liste complète commandes (`help`) à **0 token** via `PreInvocation`.
2. Ajouter sonde App Windows (`winreg`) dans `_detect_antigravity_app_version()` (fin `unknown` sur Windows).
3. Étendre `fix_python_cmd()` + `install_copy()` à `hooks.json` pour Windows.
4. Réparer test `dev` cassé (`73/74`) dans `tests/test_dashboard_providers.py` (`gravity_home=g_home`).
5. Aligner docs (`DOC-05`, `DOC-06`, `TPL-10`) : `0.3.0`, hôte UI MCP App unifié, `gravity-workflow` `ui.mode: "none"`.

## Ancres exactes (`<= 4` fichiers code hors tests/docs)
1. `plugin/scripts/init_env.py` :
   - `_detect_antigravity_app_version (~L440-504)` — ajouter sonde Windows `winreg` (`HKCU\...\Uninstall`, `HKLM`) avant `snap`/`dpkg-query`.
   - `_collect_doctor_warnings (~L507-563)` — sonder santé réelle RO : `architect/ateliers.json`, `bridge/bridge.db` + sidecars `online`, `metrics` store, `workflow` hooks, serveur MCP `dashboard`.
   - `_print_guide_report (~L899-931)` — lever troncature silencieuse `MAX_GUIDE_LINES = 20`.
   - `build_parser (~L989-1043)` & `main (~L1046-1073)` — ajouter `--overview` combinant état `$GRAVITY_HOME` + santé réelle `[OK]/[WARN]/[ERR]` + `help` complet classé par parcours.
2. `plugin/hooks/pre_invocation_gravity.py` *(NOUVEAU)* + `plugin/hooks/hooks.json` *(NOUVEAU)* :
   - Hook `PreInvocation` 0-token (`terminationBehavior: "terminate"`, `metadata.user_markdown`) actif **uniquement** sur `/gravity` sans argument (`invocationNum == 0`) via `init_env.py --overview`.
   - Source `hooks.json` doit garder `"python3"` (portable POSIX/Windows).
3. `plugin/scripts/validate.py` + `install.py` :
   - `plugin/scripts/validate.py :: fix_python_cmd (~L129-167)` — réécrire `"python3"` dans `hooks.json` sur copie installée Windows (comme `mcp_config.json`).
   - `plugin/scripts/validate.py :: validate_plugin (~L810-848)` — `INT-01..06` : `plugin.json` 9 champs, SemVer strict, `suggestedPrompts` (`3`, `<= 100 c`, `/cmd — résumé`) en erreur bloquante, BOM/LF complet, liens relatifs + rejet `file:`, fuite chemins machine.
   - `install.py :: install_copy (~L283-407)` — appeler `fix_python_cmd` sur `hooks.json` installé (respecter `--no-fix-python`).
4. `tests/test_dashboard_providers.py :: test_architect_discovery_precedence_and_code_audit_isolation (~L865-901)` :
   - Passer `gravity_home=g_home` à tous appels `api.get_architect_state(...)` (jamais lire `~/.gemini/gravity/`).
   - Ajouter tests unitaires isolés (`TemporaryDirectory`) : `--overview`, sonde `winreg` mockée, hook 0-token (`invocationNum == 0` vs `> 0`, `/gravity` vide vs args), `fix_python_cmd` `hooks.json`.

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé dans sources `hooks.json` / `mcp_config.json`.
- Zéro dépendance codée en dur vers modules compagnons (découverte par contrat `config/module.json` + sondes légères RO).
- Budgets : `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md <= 600 o`, `plugin/skills/gravity/SKILL.md <= 6 000 o`.
- Docs alignées (`DOC-05`, `DOC-06`, `TPL-10`) : `README.md`, `plugin/README.md`, `AGENTS.md`, `plugin/skills/gravity/SKILL.md`, `plugin/plugin.json`, `docs/{module-contract,architecture,roadmap,README,troubleshooting-and-lifecycle}.md`, `CHANGELOG.md` (`[Unreleased]`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `/gravity` vide rend instantanément état + santé réelle modules + `help` complet via `PreInvocation` (`0` token)
- [ ] `_detect_antigravity_app_version()` détecte Antigravity sur Windows (`winreg` mockable)
- [ ] `install.py` + `fix_python_cmd()` réécrivent `hooks.json` pour Windows ; source reste `"python3"`
- [ ] `test_architect_discovery_precedence_and_code_audit_isolation` passe isolé (`0` accès `~/.gemini/`)
- [ ] Docs (`DOC-05/06`, `TPL-10`), `CHANGELOG.md` (`[Unreleased]`) et liens relatifs synchronisés (0 chemin machine, 0 `file:`)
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
