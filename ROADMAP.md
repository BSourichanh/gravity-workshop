# Roadmap — Écosystème Gravity (`DEC-ARCH-01` · `M1–M6`)

Référentiel complet : [`docs/conception/05-gouvernance-pm-et-plan-execution.md`](docs/conception/05-gouvernance-pm-et-plan-execution.md).

## Jalons du programme de refonte (`refonte/socle`)

| Jalon | Périmètre | Statut |
|---|---|---|
| **M1 — Préservation Git & Conception** | Snapshot immuable `archive/pre-refonte-*` (+65 commits `dev` + WIP) + dossier [`docs/conception/00..05`](docs/conception/00-INDEX.md) + décision `DEC-ARCH-01` Option C2 (`4.90/5.00`). | **DONE** (`refonte/conception` @ `e36789a`) |
| **M2 — Gouvernance PM, Anti-Dérive & Base Git** | Branche `refonte/socle` + `.gitattributes`, budgets Hot/Warm, réconciliation pré-refonte, `Spec ID`/`Spec source == validated` dans `waves.py` (`TASK-WS-01/02`, `TASK-ARCH-01`), specs & tasks `M2–M6`. | **DONE** (`refonte/socle` @ `3c041d9`) |
| **M3 — Socle partagé `gravity_shared` (`SPI-4`)** | Primitives 100 % stdlib Python 3.10+ (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `transcript_reader`, `installer_core`, `validator_core`, `signal_bus`) + `scripts/sync_shared.py` (SHA-256). | **DONE** (`gravity@f870405`, `63/63` + `4/4` tests) |
| **M4 — Refonte `gravity`, `gravity-architect`, `gravity-workshop`** | Dispatcher `SPI-1`, décomposition `init_env.py`/`validate.py`, `audit_ecosystem.py` + `audit_checks.py`, portage `core/bundle.py`/`updater.py`, durcissement `waves.py`/`sync_tracking.py`, alignement `TASK-WS-03`. | **DONE** (`gravity@9815d61` `188/188`, `architect@250d5c2` `76/76`) |
| **M5 — Refonte `gravity-workflow` & `gravity-metrics`** | Décomposition SRP `< 800 L` (`python_ast.py`, `inline_scripts.py`, `profile_engine.py`, `patch_apply.py`, `collector.py`), adoption `_shared` + `SPI-1..3`, `SessionStart` `"enabled": false` (`PreInvocation` actif), retrait legacy. | **TERMINÉ** (`refonte/socle` : `gravity-metrics@ab17e65`, `gravity-workflow@7fc618a`) |
| **M6 — Validation finale & E2E** | Suites unitaires 5 dépôts Python 3.10+ nu, Tiers E2E 1–5, parité Linux/Windows, `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`. | **EN COURS** *(porte de vérification)* |

## Règles de transition Git (`R3`)
- `archive/pre-refonte-dev`, `archive/pre-refonte-wip`, `archive/pre-refonte-main` restent immuables en référence lecture seule.
- `main` reste figée jusqu'à validation humaine explicite (`Porte 6`) en clôture M6.
