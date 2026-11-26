# `gravity` CLI décomposé (`init_env`, `bundle`, `updater`), `install`/`validate` minces & `audit_ecosystem`

- **Spec ID :** `SPEC-CORE-02`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity`
- **Tasks :** [`2026-11-26-w11-gravity-cli-doctor-overview-hook.md`](../tasks/archive/2026-11-26-w11-gravity-cli-doctor-overview-hook.md), [`2026-11-26-w12-gravity-bundle-and-updater.md`](../tasks/archive/2026-11-26-w12-gravity-bundle-and-updater.md), [`2026-11-26-w13-gravity-install-validate-and-manifest.md`](../tasks/archive/2026-11-26-w13-gravity-install-validate-and-manifest.md), [`2026-11-26-w14-gravity-audit-ecosystem-and-install.md`](../tasks/archive/2026-11-26-w14-gravity-audit-ecosystem-and-install.md)

---

## 1. Problème & Critères de succès
- **Problème (`#1–#4`, `#6–#10`, `#29`, § 5.1):** Sur `main` et `archive/pre-refonte-dev`, `init_env.py` atteint `864`/`1 420` L (WARN `> 800` L), `validate.py` `896`/`1 066` L, `install.py` `660`/`826` L, `audit_ecosystem.py` `823`/`1 016` L ; `core/{bundle,updater}.py`, `hooks/pre_invocation_gravity.py` et `scripts/audit_checks.py` manquent sur `main` ; `audit_ecosystem.py` doit suivre les délégations AST dans `_shared/` (`TASK-CORE-05` carryover M1).
- **Exigences & contrats couverts :** `R4`, `AC-4`, `AC-5`, `AC-6`, `#1–#4`, `#6–#10`, `#29`, `EC-1`, `EC-4`, `EC-6`, `C1–C5`, `C10–C12`, `SPI-1..SPI-4`.
- **Résultat mesurable :**
  1. `init_env.py` (`< 500` L) délègue le diagnostic à `core/doctor.py` (`< 550` L) et le guide/overview à `core/overview.py` (`< 400` L) ; `core/registry.py` propage `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) dans `core/modules.json` ; `hooks/pre_invocation_gravity.py` utilise `_shared.hook_runtime`.
  2. `core/bundle.py` (`EC-4`) et `core/updater.py` (`_shared` sync check) portés de `dev` sur `_shared.{atomic_io,file_lock,path_safety}` (`< 750` L).
  3. `install.py` (`~70` L) et `plugin/scripts/validate.py` (`< 350` L) délèguent à `_shared.{installer_core,validator_core}` ; `config/module.json` déclare `SPI-1`/`SPI-3` ; `hooks.json` activé ; `workflow_provider.py` supprimé.
  4. `scripts/audit_ecosystem.py` (`< 750` L) + `scripts/audit_checks.py` (`< 750` L) + `scripts/ecosystem_install.py` vérifient `sync_shared.py --check`, les contrats AST délégués dans `plugin/_shared/{installer_core,validator_core}.py`, `SPI-1..3`, la propreté `gravity-studio` et `AUD-05-09`.

## 2. Capacités existantes vérifiées
- `gravity/plugin/scripts/init_env.py` (`864` L `[main]` / `1 420` L `[dev]`), `core/registry.py` (`303` L), `install.py` (`660` L), `validate.py` (`896` L), `scripts/audit_ecosystem.py` (`823` L), `scripts/ecosystem_install.py` (`529` L).
- Sources `[dev]` : `core/{bundle,updater}.py`, `hooks/pre_invocation_gravity.py`, `plugin/hooks.json`, `scripts/audit_checks.py`.
- Carryover M1 (`sub_orch_m1/handoff.md:59`) : adaptation AST `_audit_install_cli`, `_audit_validate_contract` et `collect_validator_sources` vers `_shared/`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Scission SRP `< 750` L en 4 vagues séquentielles (`W11..W14`)** | Résorbe 100 % des WARN/FAIL monolithes, préserve tous les drapeaux CLI et tests existants | Exige mise à jour coordonnée des imports dans les tests | **Retenue** |
| B — Garder `init_env.py` et `audit_ecosystem.py` > 800 L | Moins de fichiers | Échoue `audit_ecosystem.py --strict` et `AC-6` | Rejetée |

## 4. Architecture retenue
- **`TASK-CORE-03a` (`W11`) :** `scripts/init_env.py`, `core/doctor.py`, `core/overview.py`, `core/registry.py`, `hooks/pre_invocation_gravity.py`.
- **`TASK-CORE-03b` (`W12`) :** `core/bundle.py`, `core/updater.py` (appuyés sur `_shared`).
- **`TASK-CORE-04` (`W13`) :** `install.py`, `plugin/scripts/validate.py`, `plugin/config/module.json`, `plugin/hooks.json`, suppression finale de `workflow_provider.py`.
- **`TASK-CORE-05` (`W14`) :** `scripts/audit_ecosystem.py`, `scripts/audit_checks.py`, `scripts/ecosystem_install.py`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Tous les scripts restent 100 % stdlib Python 3.10+ et compatibles Linux (Snap) et Windows.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-CORE-03a` | `11` *(done)* | `gravity` | [`2026-11-26-w11-gravity-cli-doctor-overview-hook.md`](../tasks/archive/2026-11-26-w11-gravity-cli-doctor-overview-hook.md) | Scinder `init_env.py` (`doctor.py`, `overview.py`), `registry.py` (`SPI-1/2`), `pre_invocation_gravity.py` |
| `TASK-CORE-03b` | `12` *(done)* | `gravity` | [`2026-11-26-w12-gravity-bundle-and-updater.md`](../tasks/archive/2026-11-26-w12-gravity-bundle-and-updater.md) | Porter et durcir `core/bundle.py` (`EC-4`) et `core/updater.py` sur `_shared` |
| `TASK-CORE-04` | `13` *(done)* | `gravity` | [`2026-11-26-w13-gravity-install-validate-and-manifest.md`](../tasks/archive/2026-11-26-w13-gravity-install-validate-and-manifest.md) | Slimmer `install.py` (`~70` L) & `validate.py` (`< 350` L) sur `_shared`, `module.json`, `hooks.json`, retrait `workflow_provider.py` |
| `TASK-CORE-05` | `14` *(done)* | `gravity` | [`2026-11-26-w14-gravity-audit-ecosystem-and-install.md`](../tasks/archive/2026-11-26-w14-gravity-audit-ecosystem-and-install.md) | Rééquilibrer `audit_ecosystem.py` + `audit_checks.py` (`_shared` AST, `check_shared_sync`, `SPI-1..3`, `AUD-05-09`) & `ecosystem_install.py` |
