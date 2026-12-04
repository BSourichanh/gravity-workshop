# Task — `gravity` : Purge `workspace` MCP & seuil `512 Ko` sur `test_mcp_server.py`

- **Task ID :** `TASK-UX-38`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-5`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `4`
- **Nom de vague :** `Bouclage Purge Workspace, Contrat MCP & Garde-Fou Tests`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w3-gravity-ui-history-and-app-wiring`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Aligner le contrat MCP `gravity_metrics_action` (`api.py` & `tools_schema.py`) pour autoriser et valider `scope="workspace"` avec paramètre `workspace` non vide, et mettre à jour le seuil résiduel `150 * 1024` dans `tests/test_mcp_server.py` vers `512 * 1024`.

## Décisions figées
- Décision 1 : Ajouter `"workspace"` à `ALLOWED_PURGE_SCOPES` dans `plugin/dashboard/api.py` et à `enum` de `scope` sur `gravity_metrics_action` dans `plugin/mcp/tools_schema.py`.
- Décision 2 : Dans `api.py::run_metrics_cli_action`, lorsque `clean_action == "purge"` et `clean_scope == "workspace"`, exiger `workspace` non vide (sinon erreur propre `{"ok": False, ...}`) et propager `params["workspace"] = clean_ws`.
- Décision 3 : Dans `tests/test_mcp_server.py (~L284)`, remplacer `150 * 1024` par `512 * 1024` (cohérent avec `MCP_HTML_WARN_BYTES = 512 * 1024`) et ajouter un test pour `gravity_metrics_action` `scope="workspace"`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/api.py` *(code)*
  - `plugin/mcp/tools_schema.py` *(code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*`, `plugin/scripts/validate.py`, `../gravity-metrics/*`.

## Ancres exactes
- `plugin/dashboard/api.py (~L26-L31, ~L175-L185)` — *ajouter `"workspace"` à `ALLOWED_PURGE_SCOPES` et valider/propager `workspace` non vide dans `run_metrics_cli_action`*
- `plugin/mcp/tools_schema.py (~L237-L241)` — *ajouter `"workspace"` à `enum` de `gravity_metrics_action.properties.scope`*
- `tests/test_mcp_server.py (~L284, ~L1150-L1173)` — *passer le seuil HTML `150 * 1024 -> 512 * 1024` et tester `gravity_metrics_action` `scope="workspace"` (nominal + rejet `workspace=""`)*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, chaque `.py < 800 L`, `EXPECTED_MCP_TOOLS` intact (`11` outils), UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `gravity_metrics_action` accepte `scope="workspace"` avec `workspace` non vide et rejette proprement `workspace=""` (`AC-5`).
- [ ] `tests/test_mcp_server.py` aligné sur `512 * 1024` et suite complète `unittest` verte (`AC-3`, `AC-5`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés et résultat exact des vérifications.
