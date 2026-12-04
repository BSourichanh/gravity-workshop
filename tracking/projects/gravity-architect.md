# Suivi Projet — Gravity Architect (`gravity-architect`)

<!-- AUTO:START:project-meta:gravity-architect -->
- **Dépôt :** `../gravity-architect`
- **Rôle :** Conception, intégrité écosystème, stockage Hot/Warm/Cold, validation DAG/Spec waves.py et veille
- **Release (`main`) :** `v0.6.0` (`67dd3b5`) — [`CHANGELOG.md`](../../../gravity-architect/CHANGELOG.md)
- **Branche `dev` :** `b5a6001` (`+11` vs `main`, +11 post-`v0.6.0`), manifeste `0.6.0`
- **Installé local :** `0.6.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-12-04`
<!-- AUTO:END:project-meta:gravity-architect -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs sans BOM, `module.json` v1 (`SPI-1` + `SPI-2`), `hooks.json` (`PreInvocation` actif), `_shared/` + `.shared_manifest.json`, `SKILL.md <= 6 000 B`, `0` Bridge.
- **Moteur (`core/`) :** `{waves,io_utils,delta,watches,git_collector,renderers,code_graph}.py` (`<= 642 L`), `Spec ID`/`Spec source == validated`, blast radius restreint aux importeurs + BOM AST, symlinks pré-`.resolve()`.
- **Scripts & SPI (`scripts/`) :** `init_workspace.py`, `atelier_status.py`, `code_graph_audit.py`, `waves.py`, `sync_tracking.py` (`_shared.metrics_captures`), `dashboard_provider.py` (`SPI-1` + `.git/worktrees` sig), `validate.py` (`280 L`), `109/109` tests.

## 2. Dernière release (`v0.6.0` — `2026-11-27`)
- **`v0.6.0` (`67dd3b5`, `main`):** `_shared/` (`SPI-4`), `SPI-1` (`architect`/`health`), `SPI-2`, `waves.py`, `AUD-05-09`, `SPEC-ARCH-02`/`SPEC-DOC-02`, `78/78` tests ([CHANGELOG](../../../gravity-architect/CHANGELOG.md)).
- **`v0.5.1` (`d1dc3c9`):** `--strict` CLI, `plugin/core/`, `77/77` tests.

## 3. Invariants (source unique)
- **`main` post-refonte (`903857c`) ;** **100 % stdlib Python 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) ; `Spec ID`/`Spec source == validated` dans `waves.py`.
- Vérifs : `sync_shared.py --check --repos gravity-architect`, `waves.py --check-waves`, `validate.py --strict`, `agy plugin validate ./plugin`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-architect -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md`](../../tasks/archive/2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md) (`done`)
  - [`2026-12-04-w1-gravity-architect-waves-boilerplate-and-strict-export.md`](../../tasks/archive/2026-12-04-w1-gravity-architect-waves-boilerplate-and-strict-export.md) (`done`)
  - [`2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md`](../../tasks/archive/2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md) (`done`)
  - *(+30 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-architect -->

### Pistes actives
- **Sur `dev` (`62d88b0`, réinstallé) :** `SPEC-AUD-02` (`TASK-AUD-11` : `_shared.metrics_captures`, isolation `env`, `cwd=hook_cwd`, symlinks pré-`.resolve()`, blast radius sans faux positifs, `sig_parts` worktrees, `109/109` tests PASS) + `SPEC-UX-10`. Attente accord humain pour release `main`.
