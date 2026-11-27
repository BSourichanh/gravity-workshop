# Suivi Projet — Gravity Architect (`gravity-architect`)

<!-- AUTO:START:project-meta:gravity-architect -->
- **Dépôt :** `../gravity-architect`
- **Rôle :** Conception, intégrité écosystème, stockage Hot/Warm/Cold, validation DAG/Spec waves.py et veille
- **Release (`main`) :** `v0.6.0` (`67dd3b5`) — [`CHANGELOG.md`](../../../gravity-architect/CHANGELOG.md)
- **Branche `dev` :** alignée sur `main` (`67dd3b5`), manifeste `0.6.0`
- **Installé local :** `0.6.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-architect -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs sans BOM, `module.json` v1 (`SPI-1` + `SPI-2`), `hooks.json` (`PreInvocation` actif), `_shared/` + `.shared_manifest.json`, `SKILL.md <= 160c` EN, `0` Bridge.
- **Moteur (`core/`) :** `{waves,io_utils,delta,watches,git_collector,renderers}.py` (`<= 625 L`), `Spec ID`/`Spec source == validated`, `wave_name`, liens directs `CHANGELOG.md` (0 `archives/`), `_shared.{atomic_io,file_lock}`.
- **Scripts & SPI (`scripts/`) :** `init_workspace.py`, `atelier_status.py` (`AUD-05-09`), `sync_tracking.py` (244 L), `dashboard_provider.py` (`SPI-1` `--view health`), `validate.py` (242 L), `78/78` tests.

## 2. Dernière release (`v0.6.0` — `2026-11-27`)
- **`v0.6.0` (`67dd3b5`, `main`):** `_shared/` (`SPI-4`), `SPI-1` (`architect`/`health`), `SPI-2`, `waves.py`, `AUD-05-09`, `SPEC-ARCH-02`/`SPEC-DOC-02`, `78/78` tests ([CHANGELOG](../../../gravity-architect/CHANGELOG.md)).
- **`v0.5.1` (`d1dc3c9`):** `--strict` CLI, `plugin/core/`, `77/77` tests.

## 3. Invariants (source unique)
- **`main` post-refonte (`903857c`, `archive/pre-refonte-dev` `673a582` / WIP `ed9e78e` RO) ;** **100 % stdlib Python 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) ; `Spec ID`/`Spec source == validated` dans `waves.py`.
- Vérifs : `sync_shared.py --check --repos gravity-architect`, `waves.py --check-waves`, `validate.py --strict`, `agy plugin validate ./plugin`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-architect -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-27-w1-architect-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-architect-spi-health-and-p1.md) (`2026-11-27` — done`)
  - [`2026-11-27-w3-architect-hexagonal-ddd-templates.md`](../../tasks/archive/2026-11-27-w3-architect-hexagonal-ddd-templates.md) (`2026-11-27` — done`)
  - [`2026-11-27-w4-architect-docs-and-templates.md`](../../tasks/archive/2026-11-27-w4-architect-docs-and-templates.md) (`2026-11-27` — done`)
  - *(+21 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-architect -->

### Pistes actives
- **Aligné `main` (`v0.6.0` @ `67dd3b5`, réinstallé) :** `SPEC-ARCH-02` & `SPEC-DOC-02` livrées sur `main` et taguées `v0.6.0` ; `78/78` tests PASS.
