# Suivi Projet — Gravity Architect (`gravity-architect`)

<!-- AUTO:START:project-meta:gravity-architect -->
- **Dépôt :** `../gravity-architect`
- **Rôle :** Conception, intégrité écosystème, stockage Hot/Warm/Cold, validation DAG/Spec waves.py et veille
- **Release (`main`) :** `v0.5.1` (`9a77eac`) — [`CHANGELOG.md`](../../../gravity-architect/CHANGELOG.md)
- **Branche `dev` :** `ca37891` (`+16` vs `main`, +23 post-`v0.5.1`), manifeste `0.5.1`
- **Installé local :** `0.5.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-architect -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs sans BOM, `module.json` v1 (`SPI-1` + `SPI-2`), `hooks.json` (`PreInvocation` actif), `_shared/` + `.shared_manifest.json`, `SKILL.md <= 160c` EN, `0` Bridge.
- **Moteur (`core/`) :** `{waves,io_utils,delta,watches,git_collector,renderers}.py` (`<= 625 L`), `Spec ID`/`Spec source == validated`, `wave_name`, liens directs `CHANGELOG.md` (0 `archives/`), `_shared.{atomic_io,file_lock}`.
- **Scripts & SPI (`scripts/`) :** `init_workspace.py`, `atelier_status.py` (`AUD-05-09`), `sync_tracking.py` (244 L), `dashboard_provider.py` (`SPI-1`, 538 L), `validate.py` (242 L), `77/77` tests.

## 2. Dernière release (`v0.5.1` — `2026-11-24`)
- **`v0.5.1` (`d1dc3c9`, `main` refonte `903857c`) :** découpage SRP `plugin/core/`, `waves.py`, `SPI-1`/`SPI-2`, `_shared/`, `77/77` tests ([CHANGELOG](../../../gravity-architect/CHANGELOG.md)).
- **`0.5.0` / `0.4.0` :** garde-fou dépôt produit, D4, `audits/code/`, `/gravity-architect audit`.

## 3. Invariants (source unique)
- **`main` post-refonte (`903857c`, `archive/pre-refonte-dev` `673a582` / WIP `ed9e78e` RO) ;** **100 % stdlib Python 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) ; `Spec ID`/`Spec source == validated` dans `waves.py`.
- Vérifs : `sync_shared.py --check --repos gravity-architect`, `waves.py --check-waves`, `validate.py --strict`, `agy plugin validate ./plugin`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-architect -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-26-w8-architect-core-wip-and-locks.md`](../../tasks/archive/2026-11-26-w8-architect-core-wip-and-locks.md) (`done`)
  - [`2026-11-26-w9-architect-spi-dashboard-and-module.md`](../../tasks/archive/2026-11-26-w9-architect-spi-dashboard-and-module.md) (`done`)
  - [`2026-11-27-w3-architect-hexagonal-ddd-templates.md`](../../tasks/archive/2026-11-27-w3-architect-hexagonal-ddd-templates.md) (`2026-11-27` — done`)
  - *(+19 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-architect -->

### Pistes actives
- **Post-M6 (`main` @ `4053ef5`, réinstallé) :** `SPEC-DOC-01` (gabarits `spec-template.md` / `audit-code-template.md` Hexagonal/DDD alignés atelier) ; `77/77` tests, `waves.py` & `SPI-1`/`SPI-2` OK.
