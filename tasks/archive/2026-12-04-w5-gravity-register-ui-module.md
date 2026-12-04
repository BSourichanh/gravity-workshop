# Task — `gravity` : Enregistrement du 5e module `gravity-ui` (`5/5`)

- **Task ID :** `TASK-UI-06`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-5`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `5`
- **Nom de vague :** `CLI, SPI-1 & enregistrement écosystème 5/5`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w4-gravity-ui-mcp-server-and-loopback-proxy`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Inscrire le 5e dépôt `gravity-ui` dans les scripts de coordination écosystème de `../gravity` (`sync_shared.py`, `ecosystem_install.py`, `audit_ecosystem.py`) et leurs tests unitaires afin d'activer la vérification `_shared` SHA-256 `5/5`, l'installation coordonnée `--tier 3` / `--modules` et l'audit parallèle `5/5` `OK+INST`.

## Décisions figées
- Décision 1 : Ajouter `"gravity-ui"` dans `scripts/sync_shared.py::DEFAULT_REPOS (~L26)`.
- Décision 2 : Ajouter `"gravity-ui"` dans `scripts/ecosystem_install.py::TOPOLOGICAL_ORDER (~L22-L33)` (automatiquement couvert par `TIERS[3] = TOPOLOGICAL_ORDER`).
- Décision 3 : Ajouter `"gravity-ui"` dans `scripts/audit_ecosystem.py::DEFAULT_REPOS (~L59)` et porter `VERIFY_PARALLEL_MAX_WORKERS` à `5` (`~L60`) pour auditer les 5 dépôts sans file d'attente inutile.
- Décision 4 : Mettre à jour les tests unitaires `tests/test_sync_shared.py`, `tests/test_ecosystem_install.py`, `tests/test_audit_ecosystem.py` pour couvrir les 5 dépôts sans casser les fixtures temporaires.

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `scripts/sync_shared.py` *(code)*
  - `scripts/ecosystem_install.py` *(code)*
  - `scripts/audit_ecosystem.py` *(code)*
  - `tests/test_sync_shared.py` *(test, non-code)*
  - `tests/test_ecosystem_install.py` *(test, non-code)*
  - `tests/test_audit_ecosystem.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** toute modification du serveur MCP ou du Dashboard Core dans ce dépôt (l'intégration `SPI-1` et `mcp-app` étant déjà dynamiques)

## Ancres exactes
- `scripts/sync_shared.py::DEFAULT_REPOS (~L26)` — *ajouter `"gravity-ui"` au tuple des dépôts synchronisés*
- `scripts/ecosystem_install.py::TOPOLOGICAL_ORDER (~L22-L33)` — *ajouter `"gravity-ui"` dans l'ordre topologique (tiers 3)*
- `scripts/audit_ecosystem.py::DEFAULT_REPOS (~L59-L61)` — *ajouter `"gravity-ui"` dans `DEFAULT_REPOS` et ajuster `VERIFY_PARALLEL_MAX_WORKERS = 5`*
- `tests/test_sync_shared.py` — *couvrir 5 dépôts dont `gravity-ui`*
- `tests/test_ecosystem_install.py` — *couvrir `TOPOLOGICAL_ORDER` / `TIERS[3]` avec `gravity-ui`*
- `tests/test_audit_ecosystem.py` — *couvrir `DEFAULT_REPOS` 5 dépôts*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_shared.py`, `ecosystem_install.py` et `audit_ecosystem.py` reconnaissent tous `"gravity-ui"` dans les 5 dépôts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir diff exact des 3 scripts + tests, résultat complet des tests et confirmation de l'entrée `CHANGELOG.md`.
