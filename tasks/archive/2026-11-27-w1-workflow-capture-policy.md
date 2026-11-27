# Task — `gravity-workflow` : Déclarer `capture_policy` (`SPI-2`) dans `module.json`

- **Task ID :** `TASK-UX-02`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-1`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fondations continuité session & capture`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
`gravity-workflow` ne déclare pas encore de `capture_policy` (`SPI-2`) dans `plugin/config/module.json`, ce qui empêche l'auto-démarrage de capture à 0 token lors d'un `/gravity-workflow <tâche>` et laisse la fenêtre remonter jusqu'à un `/gravity` antérieur. Ce lot ajoute la déclaration `capture_policy` alignée sur le contrat `SPI-2` (`gravity-architect`).

## Décisions figées
- Déclarer `capture_policy` dans `plugin/config/module.json` avec `commands: ["/gravity-workflow"]`, `exclude_subcommands: ["status", "evals", "init", "help"]`, `consultative_bypass: true`, `label_prefix: "workflow"`.
- Conserver tous les champs existants du contrat `module.json` v1 inchangés.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/config/module.json` *(code)*
  - `tests/test_module_contract.py` *(test, non-code — si existant ou nouveau test ciblé `capture_policy`)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** hooks `gravity-workflow`, `observability/`, `workflows/`.

## Ancres exactes
- `plugin/config/module.json (~L1-L41)` — *ajouter le bloc `capture_policy` conforme au schéma `SPI-2`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- JSON valide UTF-8 sans BOM, LF, strictement conforme à `gravity/plugin/core/registry.py::validate_module_contract`.
- Commandes `validate.py --strict`, `test_unit.py` et `unittest` à 100 % PASS.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/config/module.json` déclare `capture_policy` valide (`SPI-2`) pour `/gravity-workflow` en excluant `status`, `evals`, `init`, `help`.
- [ ] Un test unitaire vérifie la présence et la structure de `capture_policy` dans `plugin/config/module.json`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
