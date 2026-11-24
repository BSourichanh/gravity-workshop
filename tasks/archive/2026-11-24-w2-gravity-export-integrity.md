# Task — `gravity` : Export/Import Drive (`bundle.py`), contrôle croisé `AGENTS.md` & docs E2E

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `["2026-11-24-w1-gravity-overview"]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Ajouter `/gravity export` & `/gravity import` (`plugin/core/bundle.py`) : archive ZIP portable horodatée `$GRAVITY_HOME` (via `sqlite3.backup()` à chaud pour `bridge.db`), cible dossier Drive local (`$GRAVITY_HOME/core/sync.json`) ou plugin `gdrive`, remapping chemins locaux à l'import.
2. Durcir `scripts/audit_ecosystem.py` (`INT-01..05`, `INT-08`, contrôle croisé `AGENTS.md` : budgets individuels/cumulés, parité `--check-installed`, contradictions inter-règles, liens/BOM/LF/chemins machine).
3. Aligner `docs/{user-journey,command-cheatsheet,getting-started}.md`, `plugin/skills/gravity/SKILL.md` et `README.md` sur parcours 4 phases (`tasks/`) + `/gravity export|import`.

## Ancres exactes (`<= 3` fichiers code hors tests/docs)
1. `plugin/core/bundle.py` *(NOUVEAU)* + `plugin/scripts/init_env.py :: build_parser (~L1385-1444)`, `main (~L1447-1475)` :
   - **Contrainte critique (`init_env.py` = `1 479 L`, seuil FAIL `audit_ecosystem.py` = `1 500 L`) :** placer toute la logique export/import dans `plugin/core/bundle.py` et garder `init_env.py` **strictement `< 1 500 L`** (extraire au besoin un helper vers `plugin/core/` ou `bundle.py`).
   - Ajouter `--export [--out <dir|zip>] [--include-atelier <path>] [--set-drive-dir <dir>]` et `--import <zip> [--dry-run]`.
   - Exporter données portables `$GRAVITY_HOME` : `metrics/data/`, `metrics/reports/`, `METRICS.md`, `ignored.json`, `bridge/bridge.db` (copie sûre via `sqlite3.backup()`, jamais copie brute WAL), `workflow/workspaces/*/profile.json`, `architect/ateliers.json`.
   - Exclure strictement fichiers machine/locks : `*.lock`, `core/modules.json`, `workflow/live_workspaces.json`, `metrics/session_meta.json`, `bridge/logs/`.
   - Persister dossier Drive local optionnel dans `$GRAVITY_HOME/core/sync.json` ; produire manifeste `manifest.json` (version, sha256, timestamp) pour import `--dry-run` et remapping chemins locaux.
2. `scripts/audit_ecosystem.py` *(extraire helpers dans `scripts/audit_checks.py` *(NOUVEAU)* pour garder `< 800 L`)* :
   - `_audit_root_agents (~L327-347)`, `_audit_rules_d4 (~L350-388)`, `_audit_manifest_and_changelog (~L397-496)`, `audit_repo (~L564-613)`, `audit_ecosystem (~L616-641)` :
   - `INT-01` : valider `plugin/config/module.json` via `validate_module_contract()`, croiser `plugin_name == plugin.json["name"]`, enum `ui.mode` unifié `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}`.
   - `INT-02/03/04/08` : liens Markdown relatifs valides, 0 `file:`, UTF-8 sans BOM + LF exhaustif, détection chemins machine personnels (hors fixtures tests), présence `module.json["commands"]` dans `SKILL.md`/`README.md`.
   - `INT-05` : `--check-installed` comparant `repo/plugin` vs `~/.gemini/config/plugins/<mod>` (parité hash/arbre hors `hooks.json`/`mcp_config.json` adaptés OS).
   - Contrôle croisé `AGENTS.md` : budgets individuels (`<= 2 500 o` / `<= 600 o`) + cumulé des `rules/AGENTS.md` chargés simultanément + détection contradictions connues (ex. interdiction proactive Bridge vs Architect).

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, tests isolés `TemporaryDirectory` (`0` touche `~/.gemini/`).
- Réutiliser `validate_module_contract()` de `plugin/core/registry.py` (zéro duplication).
- Docs mises à jour (`docs/{user-journey,command-cheatsheet,getting-started}.md`, `plugin/skills/gravity/SKILL.md <= 6 000 o`, `README.md`, `plugin/README.md`, `CHANGELOG.md` `[Unreleased]`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `--export` crée ZIP portable valide avec `sqlite3.backup()` et exclut locks/fichiers locaux ; `--import --dry-run` / `--import` restaure proprement
- [ ] `audit_ecosystem.py` exécute `INT-01..05`, `INT-08`, `--check-installed` et contrôle croisé `AGENTS.md`
- [ ] Docs UX (`user-journey`, `command-cheatsheet`, `getting-started`, `SKILL.md`, `CHANGELOG.md`) alignées parcours 4 phases + `tasks/` + export Drive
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
- Retour structuré : `status`, `files`, résultats exacts 3 commandes + `audit_ecosystem.py`, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
