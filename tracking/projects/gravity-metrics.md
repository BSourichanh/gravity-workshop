# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte métriques Antigravity, coûts/tokens, signaux session-metrics (SPI-3) et lecteur RO audits/agents/
- **Release (`main`) :** `v0.6.0` (`1811006`) — [`CHANGELOG.md`](../../../gravity-metrics/CHANGELOG.md)
- **Branche `dev` :** `b4f2623` (`+21` vs `main`, +21 post-`v0.6.0`), manifeste `0.6.0`
- **Installé local :** `0.6.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-12-04`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.6.0`), `module.json` v1 (`metrics`, `ui.mode: "none"`, `target: "gravity"`), `PreInvocation` (`/gravity-metrics`), `Stop` (`stop_auto_record.py` actif, fail-safe), `SessionStart` (`"enabled": false`), `SKILL.md`.
- **Hooks & Moteur (`metrics/`, `hooks/`, `scripts/`) :** `pre_invocation_metrics`, `stop_auto_record` (`keep_active=True`), `prompt_classifier`, `transcript_index`, `collector`, `milestone_analyzer`, `pricing`, `history` (`diaulos`), `store` (`reports/` confinés), `purge`, `provider_cache`, `continuous_phases`, `diaulos_metrics`, `audits_reader`, `dashboard_provider` (`794 L`, `include_pending`), `146/146` tests.

## 2. Dernière release (`v0.6.0` — `2026-11-27`)
- **`v0.6.0` (`1811006`, `main`):** `_shared/` (`SPI-4`), `SPI-1` (`metrics`/`health`/`live-meta`), `SPI-2`/`SPI-3`, `collector` en 5 modules `< 750 L`, `SPEC-ARCH-02`/`SPEC-DOC-02`, `87/87` tests ([CHANGELOG](../../../gravity-metrics/CHANGELOG.md)).
- **`v0.5.1` (`773f4c6`):** `--strict` CLI, docs UX.

## 3. Invariants (source unique)
- **`main` post-refonte (`917085b`) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; 100 % stdlib Python 3.10+ ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1`/`SPI-2`/`SPI-3` ; `"python3"` ; RO `audits/agents/`.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-metrics -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-12-04-w1-metrics-autorecord-and-workspace-filter.md`](../../tasks/archive/2026-12-04-w1-metrics-autorecord-and-workspace-filter.md) (`done`)
  - [`2026-12-04-w1-metrics-perf-contracts-and-confinement.md`](../../tasks/archive/2026-12-04-w1-metrics-perf-contracts-and-confinement.md) (`done`)
  - [`2026-12-04-w4-metrics-workspace-purge-and-record-ws.md`](../../tasks/archive/2026-12-04-w4-metrics-workspace-purge-and-record-ws.md) (`done`)
  - *(+53 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- **Sur `dev` (`b4f2623`, réinstallé) :** `SPEC-AUD-02` (`TASK-AUD-08` : `include_pending=False` SPI `595 ms` / `28,8 ms` in-proc, `diaulos` persisté, `cache_hit_rate_pct`, `purge --workspace`, confinement `store.py`, `keep_active=True` atomique, `146/146` tests PASS) + `SPEC-UX-12`/`DIA-01`. Attente accord humain pour release `main`.
