# Task — `5 dépôts` : Suites unitaires Python 3.10+ nu, analyse AST stdlib & propreté legacy

- **Task ID :** `TASK-E2E-01`
- **Spec ID :** `SPEC-GOV-03`
- **Spec source :** `specs/2026-11-26-spec-gov-03-ecosystem-e2e-and-audit-gate.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `16`
- **Nom de vague :** `M6 Validation — Bare Python 3.10+ & Unit Tests`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune` *(M4 `2026-11-26-w15-workshop-post-m4-alignment` & M5 `2026-11-26-w12-workflow-spi-evals-and-cleanup`, `2026-11-26-w12-metrics-retire-hook-runtime` archivées `done`)*
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Exécuter `100 %` des suites unitaires des 5 projets refondus dans un environnement **Python 3.10+ nu** (`python3 -I` / venv vide avec 0 dépendance tierce installée) après la dernière modification de code, valider par analyse AST que 100 % des imports restent dans `sys.stdlib_module_names` (ou modules locaux / `_shared.*`) avec compatibilité Python 3.10, et confirmer la propreté complète vis-à-vis de `gravity-studio` et `gravity-bridge` actifs.

## Décisions figées
- Décision 1 : Aucun fichier de code produit modifié (`0/5` code files) ; toute régression détectée remonte une tâche corrective tracée avant clôture.
- Décision 2 : Exécution sans `site-packages` tiers (`python3 -I` ou venv nu) prouvant `R4` / `AC-4`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `0` fichier code produit (vérification transverse `unittest` + AST + propreté sur les 5 dépôts).
- **Exclu :** toute édition directe du code produit.

## Ancres exactes
- `aucune` *(vérification pure — 0 fichier code modifié)*

## Invariants à respecter
- 0 dépendance tierce à l'exécution et aux tests (`AC-4`), 100 % `unittest` PASS (`AC-5`), branches `archive/pre-refonte-*` intouchées (`AC-3`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `100 %` PASS de `unittest` sur `gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics` en environnement Python 3.10+ nu.
- [ ] Analyse AST stdlib 100 % verte (`0` import tiers hors garde-fou `_is_workflow_runtime()`).
- [ ] `0` référence active `gravity-studio`/`gravity-bridge` hors archives Cold et classement historique documenté `workspace_resolver.py`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir décompte exact des tests exécutés/passés par dépôt, trace environnement Python nu et rapport AST/propreté.
