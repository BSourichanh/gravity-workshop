# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte de métriques Antigravity, coûts/tokens et futurs signaux d'optimisation pour le mode auto
- **Release (`main`) :** `v0.5.1` (`773f4c6`) — [`gravity-metrics-CHANGELOG.md`](../../archives/changelogs/gravity-metrics-CHANGELOG.md)
- **Branche `dev` :** `94bf14c` (`+16` vs `main`, +16 post-`v0.5.1`), manifeste `0.5.1`
- **Installé local :** `0.5.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.5.1`), `module.json` v1 (`metrics`, `ui.mode: "none"`, `target: "gravity"`), hooks `PreInvocation` (`/gravity-metrics` -> handoff `open_gravity_dashboard` `view="metrics"`) + `SessionStart` (exclut worktrees), `rules/AGENTS.md` (`<= 560 B`), `SKILL.md`. Serveur MCP/UI autonome retiré.
- **Hooks & Moteur (`metrics/`, `hooks/`, `scripts/`) :** `workspace_resolver` (normalisation `/swarm`, `atelier` vs `code`), `technical_signals`, `pricing`, `lifecycle`, `collector` (`AUD-04-09a/b`, `0` lecture `bridge.db`), `history`, `store`, `audits_reader`, `cli.py` (`--json`, `--from-step`, `update-meta`/`ignore`).

## 2. Dernière release (`v0.5.1` — `2026-11-24`)
- **`v0.5.1` (`main`, `773f4c6`) :** UX, `--strict` (`install.py` `11/11`), `68/68` tests ([CHANGELOG](../../archives/changelogs/gravity-metrics-CHANGELOG.md)).
- **`0.5.0` / `0.4.3` :** P0 audits/cache `< 5 ms`, cycle hybride + `SessionStart`.

## 3. Invariants (source unique)
- **`refonte/socle`** (base `main`, archive `dev` `94bf14c` RO) ; **KISS/YAGNI/DRY/SOLID/CUPID** ; 100 % stdlib Python 3.10+ ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1`/`SPI-2`/`SPI-3` ; `"python3"` ; RO `audits/agents/`.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-metrics -->
- **Tasks en attente (`tasks/`) :** en cours de génération M2–M6 (`TASK-WS-01` réconciliation).
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w2-gravity-metrics-cli-and-reports-wording.md`](../../tasks/archive/2026-11-25-w2-gravity-metrics-cli-and-reports-wording.md) (`done`)
  - [`2026-11-25-w2-gravity-metrics-retire-mcp.md`](../../tasks/archive/2026-11-25-w2-gravity-metrics-retire-mcp.md) (`done`)
  - [`2026-11-25-w3-gravity-metrics-mcp-update-and-ui.md`](../../tasks/archive/2026-11-25-w3-gravity-metrics-mcp-update-and-ui.md) (`done`)
  - *(+23 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- `DEC-ARCH-01` (`refonte/socle`, M5) : split SRP `collector.py` (`3 588 L` -> 5 modules `< 750 L`), adoption `_shared` (`file_lock` fail-closed, `atomic_io`, `signal_bus` `SPI-3`), `SPI-2` `capture_policy`, `SPI-1` `dashboard_provider.py`, retrait MCP legacy `main`.
