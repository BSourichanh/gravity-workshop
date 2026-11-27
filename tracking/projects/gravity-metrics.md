# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte métriques Antigravity, coûts/tokens, signaux session-metrics (SPI-3) et lecteur RO audits/agents/
- **Release (`main`) :** `v0.5.1` (`917085b`) — [`CHANGELOG.md`](../../../gravity-metrics/CHANGELOG.md)
- **Branche `dev` :** `94bf14c` (`+16` vs `main`, +16 post-`v0.5.1`), manifeste `0.5.1`
- **Installé local :** `0.5.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.5.1`), `module.json` v1 (`metrics`, `ui.mode: "none"`, `target: "gravity"`), `PreInvocation` actif (`/gravity-metrics` -> `open_gravity_dashboard`) ; `SessionStart` (`session_start_metrics.py`) isolé `"enabled": false` dans `hooks.json`, `rules/AGENTS.md` (`<= 560 B`), `SKILL.md`.
- **Hooks & Moteur (`metrics/`, `hooks/`, `scripts/`) :** `workspace_resolver` (normalisation `/swarm`, `atelier` vs `code`), `technical_signals`, `pricing`, `lifecycle`, `collector` (`AUD-04-09a/b`, `0` lecture `bridge.db`), `history`, `store`, `audits_reader`, `cli.py` (`--json`, `--from-step`, `update-meta`/`ignore`).

## 2. Dernière release (`v0.5.1` — `2026-11-24`)
- **`v0.5.1` (`773f4c6`, `main` refonte `917085b`) :** UX, `collector` en 5 modules `< 750 L`, `SPI-1..3`, `_shared/`, `81/81` tests ([CHANGELOG](../../../gravity-metrics/CHANGELOG.md)).
- **`0.5.0` / `0.4.3` :** P0 audits/cache `< 5 ms`, cycle hybride + `SessionStart` (désactivé `"enabled": false`).

## 3. Invariants (source unique)
- **`main` post-refonte (`917085b`, `archive/pre-refonte-dev` `94bf14c` RO) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; 100 % stdlib Python 3.10+ ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1`/`SPI-2`/`SPI-3` ; `"python3"` ; RO `audits/agents/`.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-metrics -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-26-w7-metrics-locks-atomic-and-signals.md`](../../tasks/archive/2026-11-26-w7-metrics-locks-atomic-and-signals.md) (`done`)
  - [`2026-11-26-w8-metrics-hooks-spi-and-audits.md`](../../tasks/archive/2026-11-26-w8-metrics-hooks-spi-and-audits.md) (`done`)
  - [`2026-11-26-w9-metrics-install-validate-cli-resolver.md`](../../tasks/archive/2026-11-26-w9-metrics-install-validate-cli-resolver.md) (`done`)
  - *(+30 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- **M1–M6 DONE (`main` @ `917085b`, réinstallé localement) :** split `collector.py` (`5` modules), `_shared` (`file_lock` fail-closed, `signal_bus` `SPI-3`), `SPI-1`/`SPI-2`, `SessionStart` `"enabled": false`, `81/81` tests (`VICTORY CONFIRMED`).
