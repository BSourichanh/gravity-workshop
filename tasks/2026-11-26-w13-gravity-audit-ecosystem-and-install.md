# Task — `gravity` : Rééquilibrage `audit_ecosystem.py`, `audit_checks.py` (`_shared` AST, `SPI`, `AUD-05-09`) & `ecosystem_install.py`

- **Task ID :** `TASK-CORE-05`
- **Spec ID :** `SPEC-CORE-02`
- **Spec source :** `specs/2026-11-26-spec-core-02-cli-decomposition-and-audit.md`
- **Acceptance Criteria Covered :** `AC-5`, `AC-6`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `13`
- **Nom de vague :** `M4 Gravity — Ecosystem Audit & Install`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w12-gravity-install-validate-and-manifest`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Porter `scripts/audit_checks.py` (`599` L `[dev]`) et rééquilibrer `scripts/audit_ecosystem.py` (`823` L `[main]` / `1 016` L `[dev]` -> `< 750` L chacun) ; adapter `_audit_install_cli`, `_audit_validate_contract` et `collect_validator_sources` (`sub_orch_m1/handoff.md:59`) pour suivre les contrats délégués dans `plugin/_shared/{installer_core,validator_core}.py` ; ajouter `check_shared_sync` (SHA-256), la validation `SPI-1..3`, le contrôle propreté `gravity-studio` et la détection R2 (`AUD-05-09`) ; mettre à jour `scripts/ecosystem_install.py` pour exécuter `sync_shared.py --check` au préalable.

## Décisions figées
- Décision 1 : `audit_ecosystem.py` et `audit_checks.py` restent `< 750` L chacun (`0` WARN `--strict`).
- Décision 2 : L'inspection AST des 11 flags `install.py` et des invariants `validate.py` inspecte `plugin/_shared/{installer_core,validator_core}.py` lorsque `install.py`/`validate.py` sont des lanceurs minces.
- Décision 3 : `ecosystem_install.py` échoue en fail-closed si `sync_shared.py --check` détecte un écart SHA-256.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `scripts/audit_ecosystem.py` *(code, 1/5)*
  - `scripts/audit_checks.py` *(code, 2/5)*
  - `scripts/ecosystem_install.py` *(code, 3/5)*
  - `tests/test_audit_ecosystem.py`, `tests/test_ecosystem_install.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** fichiers de `gravity-architect`, `gravity-workflow`, `gravity-metrics`.

## Ancres exactes
- `scripts/audit_ecosystem.py::_audit_install_cli (~L153-L823)` — *suivre délégation AST vers `plugin/_shared/installer_core.py` et `validator_core.py` (`~L226`), rééquilibrer `< 750` L (réf. `[dev] ~L123-L142`)*
- `scripts/audit_checks.py::collect_validator_sources (~L1-L599)` — *new file sur `refonte/socle` : portage `[dev] ~L63-L599` + `check_shared_sync`, `SPI-1..3`, propreté `gravity-studio`, garde `AUD-05-09`, Snap non caché*
- `scripts/ecosystem_install.py::orchestrate (~L234-L529)` — *appeler `sync_shared.py --check` avant installation topologique (réf. `[dev] ~L217-L550`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 750` L par script, support `--verify-parallel`, `--strict`, `--check-installed`, `--json`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `audit_ecosystem.py` et `audit_checks.py` chacun `< 750` L.
- [ ] Tests unitaires couvrant délégation AST `_shared/`, échec sur divergence SHA-256 et détection `gravity-studio`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_audit_ecosystem.py tests/test_ecosystem_install.py
  ```

## Retour attendu pour l'atelier
Fournir tailles finales, résumé des nouveaux checks (`_shared` AST, SHA-256, `SPI-1..3`, `AUD-05-09`), résultats tests et confirmation `CHANGELOG.md`.
