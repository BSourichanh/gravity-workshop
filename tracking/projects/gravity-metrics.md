# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte métriques Antigravity, coûts/tokens, signaux session-metrics (SPI-3) et lecteur RO audits/agents/
- **Release (`main`) :** `v0.6.0` (`1811006`) — [`CHANGELOG.md`](../../../gravity-metrics/CHANGELOG.md)
- **Branche `dev` :** `e2488bd` (`+3` vs `main`, +3 post-`v0.6.0`), manifeste `0.6.0`
- **Installé local :** `0.6.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.6.0`), `module.json` v1 (`metrics`, `ui.mode: "none"`, `target: "gravity"`), `PreInvocation` (`/gravity-metrics`), `Stop` (`stop_auto_record.py` actif, fail-safe), `SessionStart` (`"enabled": false`), `SKILL.md`.
- **Hooks & Moteur (`metrics/`, `hooks/`, `scripts/`) :** `prompt_classifier` (`/gravity` consultatifs exclus), `transcript_index` (`verif_step` préservé), `milestone_analyzer` (4 phases + intervalle scellé), `pricing` (`build_analytics` 4 axes), `history` (`build_recorded_index`, résolution récente), `audits_reader` (`linked_metrics`), `dashboard_provider` (`787 L` `< 800 L`), `97/97` tests.

## 2. Dernière release (`v0.6.0` — `2026-11-27`)
- **`v0.6.0` (`1811006`, `main`):** `_shared/` (`SPI-4`), `SPI-1` (`metrics`/`health`/`live-meta`), `SPI-2`/`SPI-3`, `collector` en 5 modules `< 750 L`, `SPEC-ARCH-02`/`SPEC-DOC-02`, `87/87` tests ([CHANGELOG](../../../gravity-metrics/CHANGELOG.md)).
- **`v0.5.1` (`773f4c6`):** `--strict` CLI, docs UX.

## 3. Invariants (source unique)
- **`main` post-refonte (`917085b`, `archive/pre-refonte-dev` `94bf14c` RO) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; 100 % stdlib Python 3.10+ ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1`/`SPI-2`/`SPI-3` ; `"python3"` ; RO `audits/agents/`.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-metrics -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-27-w2-metrics-auto-close-and-analytics.md`](../../tasks/archive/2026-11-27-w2-metrics-auto-close-and-analytics.md) (`done`)
  - [`2026-11-27-w2-metrics-dashboard-provider-pending-remove.md`](../../tasks/archive/2026-11-27-w2-metrics-dashboard-provider-pending-remove.md) (`2026-11-27` — done`)
  - [`2026-11-27-w4-metrics-docs-and-manifests.md`](../../tasks/archive/2026-11-27-w4-metrics-docs-and-manifests.md) (`2026-11-27` — done`)
  - *(+37 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- **Sur `dev` (`e2488bd`, +3 post-`v0.6.0`, réinstallé) :** `TASK-UX-01`/`04` (`SPEC-UX-01`) + `TASK-UX-07` (`SPEC-UX-02` index `live-meta` léger, résolution récente, filtres `pending`/`ignored`) intégrées ; `97/97` tests PASS. Release `main` sur accord humain.
