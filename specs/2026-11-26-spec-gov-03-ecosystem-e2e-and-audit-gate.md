# Vérification finale écosystème, Python 3.10+ nu, E2E & parité Linux/Windows

- **Spec ID :** `SPEC-GOV-03`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics` | `gravity-workshop`
- **Tasks :** [`2026-11-26-w15-ecosystem-bare-stdlib-and-unit-tests.md`](../tasks/2026-11-26-w15-ecosystem-bare-stdlib-and-unit-tests.md), [`2026-11-26-w16-ecosystem-e2e-audit-and-os-parity.md`](../tasks/2026-11-26-w16-ecosystem-e2e-audit-and-os-parity.md)

---

## 1. Problème & Critères de succès
- **Problème (`R4`, `AC-4`, `AC-5`, `AC-6`):** Les suites unitaires et l'audit écosystème doivent être prouvés à 100 % après la dernière modification en environnement Python 3.10+ nu (0 dépendance tierce), avec validation E2E Tiers 1–5, contrôle `--check-installed`, absence totale de monolithes (`0 FAIL`, `0 WARN > 800` L hors exemption `mcp/ui/*.py`) et parité Linux (Snap `agy`) / Windows.
- **Exigences & contrats couverts :** `R3`, `R4`, `AC-3..AC-6`, `#34`, `#35`, `EC-1..EC-6`, `C1–C12`, `SPI-1..SPI-4`, `F1–F6`, `Porte 5`, `Porte 6`.
- **Résultat mesurable :**
  1. `100 %` des tests unitaires des 5 dépôts passent en environnement Python 3.10+ isolé (`python3 -I` / venv nu 0 paquet tiers) avec vérification AST `sys.stdlib_module_names`.
  2. `sync_shared.py --check` retourne `0` ; `audit_ecosystem.py --verify-parallel --strict` et `--check-installed` retournent `0` (`0 FAIL`, `0` monolithe, `0` référence active `gravity-studio`/`gravity-bridge`).
  3. Suite E2E indépendante Tiers 1–4 + durcissement adversarial Tier 5 passent à 100 %, incluant parité Linux (Snap `/snap/bin/agy`) et Windows (`--fix-python-cmd`, `msvcrt.locking` fail-closed, jonctions NTFS, `cp1252`).
  4. Préparation propre de la convergence `refonte/socle -> dev` (et `merge -> main` + tags SemVer uniquement après accord humain explicite `Porte 6`).

## 2. Capacités existantes vérifiées
- Suites unitaires dans les 4 dépôts de code + `_e2e_suite/` (piste E2E indépendante).
- `gravity/scripts/audit_ecosystem.py`, `gravity/scripts/sync_shared.py` (`M3`), `gravity-architect/plugin/core/waves.py` (`M2`/`M4`).
- Conception M1 : [`docs/conception/01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (§ 3, § 6.1), [`02-userflows.md`](../docs/conception/02-userflows.md) (`F1–F6`), [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) (§ 3.2, § 5 M6).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Vérification en deux vagues M6 (`W15` Python 3.10+ nu + AST, `W16` E2E Tiers 1–5 + audit strict + parité OS)** | Isole clairement le contrôle stdlib/unitaire du contrôle d'intégration et de parité OS | Aucun risque sur le code produit (0 fichier produit édité) | **Retenue** |
| B — S'appuyer uniquement sur les tests unitaires locaux | Plus rapide | Ne prouve ni l'absence de dépendance tierce ni la parité Snap/Windows ni l'E2E | Rejetée |

## 4. Architecture retenue
- **Lot 1 (`TASK-E2E-01`, `W15`) :** exécution systématique des suites `unittest` en Python 3.10+ isolé sans `site-packages` tiers, balayage AST stdlib, contrôle d'absence de références actives `gravity-studio`/`gravity-bridge` et validation `waves.py --check-waves`.
- **Lot 2 (`TASK-E2E-02`, `W16`) :** contrôle `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict` et `--check-installed`, validation de la suite E2E Tiers 1–5, contrôles parité Linux/Windows et préparation du dossier de release pour accord humain `Porte 6`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/_TEMPLATE.md`](../tracking/projects/_TEMPLATE.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Aucune branche `archive/pre-refonte-*` modifiée ; aucun `merge -> main` ni `git tag` sans validation humaine explicite (`Porte 6`).

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-E2E-01` | `15` | `gravity` *(écosystème)* | [`2026-11-26-w15-ecosystem-bare-stdlib-and-unit-tests.md`](../tasks/2026-11-26-w15-ecosystem-bare-stdlib-and-unit-tests.md) | Exécution 100 % `unittest` en Python 3.10+ nu, analyse AST stdlib, propreté refs legacy |
| `TASK-E2E-02` | `16` | `gravity` *(écosystème)* | [`2026-11-26-w16-ecosystem-e2e-audit-and-os-parity.md`](../tasks/2026-11-26-w16-ecosystem-e2e-audit-and-os-parity.md) | `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`, E2E Tiers 1–5, parité Linux/Windows & dossier `Porte 6` |
