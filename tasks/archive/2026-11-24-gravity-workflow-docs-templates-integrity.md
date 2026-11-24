# Handoff — `gravity-workflow` : Alignement docs cycle global, templates & `plugin_validator.py`

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-24-docs-templates-ecosystem-integrity.md`
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
1. Lever les contradictions `P0`/`P1`/`P2` entre la documentation et le comportement réel `v0.4.0` (`DOC-01`, `DOC-04`, `DOC-10`, `DOC-15`, `TPL-10`).
2. Corriger la dérive templates vs générateurs Python (`TPL-05`, `TPL-06`, `TPL-09`) sur `profile.json`, `04-release-checklist.md` et `PROGRESS.md` (dans `plugin/templates/` et `workspace-template/`).
3. Durcir `plugin/scripts/validators/plugin_validator.py` (`INT-01`, `INT-03`, `INT-04`, `INT-06`, `INT-09`).

## Décisions figées
- Garder `plugin/templates/` et `workspace-template/` strictement synchronisés (vérifié byte-for-byte par `plugin_validator.py`).
- Ne pas introduire de `hooks.json` ou de règle `AGENTS.md` supplémentaire dans `plugin/rules/` (exception SRP documentée).

## Périmètre
- **Inclus :**
  - `docs/safety-and-hooks.md`, `docs/evals-and-learning.md`, `docs/architecture.md`, `docs/validation-and-development.md`, `docs/README.md`, `README.md`, `plugin/README.md`, `AGENTS.md`, `plugin/skills/gravity-workflow/references/{06-safety-hooks,07-eval-suite,09-observability-dashboard}.md` (`DOC-01`, `DOC-04`, `DOC-10`, `DOC-15`, `TPL-10`) :
    - Refléter le fonctionnement global sans `init` de `session_start_caveman.py` et `stop_session_logger.py`, le stockage centralisé `$GRAVITY_WORKFLOW_HOME/workspaces/<slug>-<sha256_8>/` (`runs.jsonl`, `live_state.json`, `evals/report.*`), et retirer toute mention de `verification: unsafe` lu par `post_tool_format.py` ou d'axe `slow`/`fast`.
    - Corriger `docs/README.md:28` (lien cassé `../gravity/` et `"future UI unifiée"` -> `"hôte UI MCP App unifié"`) et `AGENTS.md:8` (lien hors-dépôt `../gravity/`).
    - Passer `README.md:179` à `v0.4.0`, remplacer `uninstall.py` par `install.py --uninstall` / `--workspace-only` dans `plugin/README.md`, compléter `docs/architecture.md` (`skills/caveman/references/style-examples.md`, `observability/metrics_signals.py`), clarifier `pace`/`verification` dans `docs/validation-and-development.md`, et corriger `agy plugin validate . --strict` dans `09-observability-dashboard.md:42`.
  - Templates (`TPL-05`, `TPL-06`, `TPL-09`) dans `plugin/templates/` + `workspace-template/` + `init_workspace.py` si libellé ajusté :
    - `profile.json` : ajouter `signals.metrics: {"available": false, "sample_count": 0}` aligné sur `profile_engine.default_profile()`.
    - `04-release-checklist.md` : remplacer `(12/12 PASS)` par `(100 % PASS)` (+ `[manual]` si présents), noter `python3`/`python`, ajouter puce sync `CHANGELOG.md` + docs/templates + liens/UTF-8/LF.
    - `PROGRESS.md` / `init_workspace.py` : clarifier `(8 étapes + 1 bonus)` face aux 9 cases.
  - `plugin/scripts/validators/plugin_validator.py` (`INT-01`, `INT-03`, `INT-04`, `INT-06`, `INT-09`) :
    - Ajouter `"transition-mcp"` à l'enum `ui.mode`.
    - Vérifier `suggestedPrompts <= 100` c et format `/cmd — résumé` en erreur, BOM/LF complet sur tous `.py`/`.md`/`.json`, et détection de fuite de chemins machine personnels (hors fixtures de tests).
    - Vérifier que `profile.json == default_profile()` et que `workspace-template/.agents/gravity-workflow/{PROGRESS.md,observability/live_state.json}` correspondent aux sorties de `init_workspace.py`.
  - `CHANGELOG.md` (`[Unreleased]`) & tests dans `tests/test_validators.py`.
- **Exclu :** tout `commit`/`push`/`tag`.

## Fichiers probables
- `docs/{README,architecture,safety-and-hooks,evals-and-learning,validation-and-development}.md`
- `README.md`, `plugin/README.md`, `AGENTS.md`, `CHANGELOG.md`
- `plugin/skills/gravity-workflow/references/{06-safety-hooks,07-eval-suite,09-observability-dashboard}.md`
- `plugin/templates/.agents/{gravity-workflow/profile.json,rules/04-release-checklist.md}` & `workspace-template/.agents/...`
- `plugin/scripts/init_workspace.py`, `plugin/scripts/validators/plugin_validator.py`, `tests/test_validators.py`

## Invariants à respecter
- **Branche `dev` uniquement** (0 `commit`, 0 `git push`, 0 `tag` autonome).
- KISS/YAGNI/DRY/SOLID/CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF ; préserver `gravity` Core (`id: "core"`), 0 `Module XX` dans `plugin/skills/` et `docs/` ; `"python3"` dans `hooks.json` ; `AGENTS.md <= 2 500 o`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `DOC-01`, `DOC-04`, `DOC-10`, `DOC-15`, `TPL-05`, `TPL-06`, `TPL-09`, `TPL-10` résolus sans dérive
- [ ] `plugin_validator.py` vérifie `ui.mode`, `suggestedPrompts <= 100 c`, BOM/LF complet, chemins machine et égalité `profile.json`/`PROGRESS.md`/`live_state.json`
- [ ] `CHANGELOG.md` (`[Unreleased]`) et liens relatifs synchronisés
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir : fichiers modifiés, résultats exacts des 5 commandes de vérification, entrée `CHANGELOG.md` proposée et `file_refs` relatifs (`<= 20`, 0 sous-dispatch si `depth >= 1`).
