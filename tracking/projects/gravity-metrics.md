# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte métriques Antigravity, coûts/tokens, signaux session-metrics (SPI-3) et lecteur RO audits/agents/
- **Release (`main`) :** `v0.6.0` (`1811006`) — [`CHANGELOG.md`](../../../gravity-metrics/CHANGELOG.md)
- **Branche `dev` :** alignée sur `main` (`1811006`), manifeste `0.6.0`
- **Installé local :** `0.6.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.6.0`), `module.json` v1 (`metrics`, `ui.mode: "none"`, `target: "gravity"`), `PreInvocation` actif (`/gravity-metrics` -> `open_gravity_dashboard`) ; `SessionStart` (`session_start_metrics.py`) isolé `"enabled": false` dans `hooks.json`, `rules/AGENTS.md` (`<= 560 B`), `SKILL.md`.
- **Hooks & Moteur (`metrics/`, `hooks/`, `scripts/`) :** `workspace_resolver` (normalisation `/swarm`, `atelier` vs `code`), `technical_signals`, `pricing`, `lifecycle`, `collector` (`AUD-04-09a/b`, `0` lecture `bridge.db`), `history`, `store`, `audits_reader`, `cli.py` (`--json`, `--from-step`, `update-meta`/`ignore`).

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
  - [`2026-11-27-w1-metrics-spi-health-and-live-meta.md`](../../tasks/archive/2026-11-27-w1-metrics-spi-health-and-live-meta.md) (`2026-11-27` — done`)
  - [`2026-11-27-w2-metrics-dashboard-provider-pending-remove.md`](../../tasks/archive/2026-11-27-w2-metrics-dashboard-provider-pending-remove.md) (`2026-11-27` — done`)
  - [`2026-11-27-w4-metrics-docs-and-manifests.md`](../../tasks/archive/2026-11-27-w4-metrics-docs-and-manifests.md) (`2026-11-27` — done`)
  - *(+34 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- **Aligné `main` (`v0.6.0` @ `1811006`, réinstallé) :** `SPEC-ARCH-02` & `SPEC-DOC-02` livrées sur `main` et taguées `v0.6.0` ; `87/87` tests PASS.
