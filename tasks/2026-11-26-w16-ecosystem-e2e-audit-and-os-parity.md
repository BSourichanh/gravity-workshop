# Task — `5 dépôts` : `sync_shared --check`, `audit_ecosystem --strict`, E2E Tiers 1–5 & parité Linux/Windows

- **Task ID :** `TASK-E2E-02`
- **Spec ID :** `SPEC-GOV-03`
- **Spec source :** `specs/2026-11-26-spec-gov-03-ecosystem-e2e-and-audit-gate.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `16`
- **Nom de vague :** `M6 Validation — E2E, Ecosystem Audit & OS Parity`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w15-ecosystem-bare-stdlib-and-unit-tests`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Exécuter la porte finale de validation M6 : `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict` et `--check-installed` (`0 FAIL`, `0 WARN > 800` L hors exemption éventuelle), valider la suite E2E indépendante (`_e2e_suite/`, Tiers 1–4 puis durcissement adversarial Tier 5), vérifier la parité Linux (Snap `/snap/bin/agy`) et Windows (`--fix-python-cmd`, `msvcrt.locking` fail-closed, jonctions NTFS, `cp1252`), vérifier l'intangibilité de `archive/pre-refonte-*`, et préparer le dossier de convergence `refonte/socle -> dev` (et `main` + tags uniquement sur accord humain explicite `Porte 6`).

## Décisions figées
- Décision 1 : Zéro `merge -> main` ni `git tag` sans approbation humaine explicite (`Porte 6`).
- Décision 2 : `0` fichier de code produit modifié (`0/5` code files).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `0` fichier code produit (audit, E2E Tiers 1–5, parité OS et préparation `Porte 6`).
- **Exclu :** toute modification silencieuse du code produit ou des refs `archive/pre-refonte-*`.

## Ancres exactes
- `aucune` *(vérification et audit finaux — 0 fichier code modifié)*

## Invariants à respecter
- `0 FAIL`, `0` monolithe, `0` divergence `--check-installed`, `0` divergence SHA-256 `sync_shared.py --check`, `git fsck --no-dangling` exit `0` sur les 5 dépôts.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_shared.py --check` exit `0`.
- [ ] `audit_ecosystem.py --verify-parallel --strict` et `--check-installed` exit `0` (`0 FAIL`, `0 WARN`).
- [ ] E2E Tiers 1–4 + Tier 5 adversarial `100 %` PASS ; parité Linux (Snap `agy`) & Windows prouvée.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check
  python3 scripts/audit_ecosystem.py --verify-parallel --strict
  python3 scripts/audit_ecosystem.py --check-installed --strict
  ```

## Retour attendu pour l'atelier
Fournir sorties complètes `sync_shared`, `audit_ecosystem` (`--verify-parallel --strict` & `--check-installed`), rapport E2E Tiers 1–5, preuve parité Linux/Windows et checklist `Porte 6` prête pour décision humaine.
