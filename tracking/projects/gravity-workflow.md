# Suivi Projet — Gravity Workflow (`gravity-workflow`)

<!-- AUTO:START:project-meta:gravity-workflow -->
- **Dépôt :** `../gravity-workflow`
- **Rôle :** Harnais multi-agents, orchestration Swarm/run_workflow, garde-fous fail-closed, evals et /caveman
- **Release (`main`) :** `v0.4.0` (`b3b1b89`) — [`CHANGELOG.md`](../../../gravity-workflow/CHANGELOG.md)
- **Branche `dev` :** `5fcc74a` (`+17` vs `main`, +33 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-workflow -->

---

## 1. Architecture actuelle
- **Orchestrateur (`plugin/`) :** 9 champs, `module.json` v1 (`workflow`, `ui.mode: "none"`), hooks `PreToolUse`/`PostToolUse`/`Stop` actifs + `SessionStart` `harness-session-caveman` (`"enabled": false` ; `/caveman` & script préservés), 3 profils (`evo`, `--no-verify`), `evals`.
- **Pipelines (`wave_runner.py`, `review_pipeline.py`, `patch_apply.py`) :** `run_workflow` `parallel` *fail-isolated* en worktrees (`$GRAVITY_HOME/workflow/worktrees/`), skip `Planner` sur `plan_file`, watchdogs `900s`/`360s`, auto-apply `dev` + `try/finally` cleanup.
- **Garde-fous & install (`hooks/policy/`, `validators/`, `install.py`, `tests/`) :** `PreToolUse` (`8` modules `python_ast*.py < 650 L`, `3` modules `inline_scripts`), `_shared/`, `tests/` (`111/111` + `80/80`).

## 2. Dernière release (`v0.4.0` — `2026-11-24`)
- **`v0.4.0` (`658d8b9`, `main` refonte `39eb9be`) :** `test_unit.py` (`75/75`), `hooks/policy/` modulaire, `_shared/`, `SPI-1`/`SPI-3`, `SessionStart` off ([CHANGELOG](../../../gravity-workflow/CHANGELOG.md)).
- **`0.3.0` (`c2f5fbc`) :** 3 profils, `$GRAVITY_HOME/workflow`, `evo`, `metrics_signals.py`.

## 3. Invariants (source unique)
- **`main` post-refonte (`39eb9be`, `archive/pre-refonte-dev` `cab1056` RO) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1` / `SPI-3` ; `"python3"` (`hooks.json`).
- Vérifs : `plugin/scripts/validate.py --strict`, `validate.py --workspace workspace-template --strict`, `plugin/scripts/test_unit.py`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-workflow -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-27-w1-workflow-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-workflow-spi-health-and-p1.md) (`2026-11-27` — done`)
  - [`2026-11-27-w3-workflow-hexagonal-ddd-rules.md`](../../tasks/archive/2026-11-27-w3-workflow-hexagonal-ddd-rules.md) (`2026-11-27` — done`)
  - [`2026-11-27-w4-workflow-docs-alignment.md`](../../tasks/archive/2026-11-27-w4-workflow-docs-alignment.md) (`2026-11-27` — done`)
  - *(+27 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-workflow -->

### Pistes actives
- **Post-M6 (`dev` @ `5fcc74a`, réinstallé) :** `SPEC-ARCH-02` (`SPI-1` `health`, branche fail-closed, `_shared.atomic_io`) & `SPEC-DOC-02` (alignement `docs/` 16 modules `policy/`, `SPI-3`) livrées ; `111/111` + `80/80` tests PASS.
