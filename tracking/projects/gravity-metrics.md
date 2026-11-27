# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte métriques Antigravity, coûts/tokens, signaux session-metrics (SPI-3) et lecteur RO audits/agents/
- **Release (`main`) :** `v0.5.1` (`98d9bc5`) — [`CHANGELOG.md`](../../../gravity-metrics/CHANGELOG.md)
- **Branche `dev` :** `aa5b2b6` (`+19` vs `main`, +29 post-`v0.5.1`), manifeste `0.5.1`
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
  - [`2026-11-26-w9-metrics-install-validate-cli-resolver.md`](../../tasks/archive/2026-11-26-w9-metrics-install-validate-cli-resolver.md) (`done`)
  - [`2026-11-27-w1-metrics-remove-lifecycle-cleanup.md`](../../tasks/archive/2026-11-27-w1-metrics-remove-lifecycle-cleanup.md) (`2026-11-27` — done`)
  - [`2026-11-27-w2-metrics-dashboard-provider-pending-remove.md`](../../tasks/archive/2026-11-27-w2-metrics-dashboard-provider-pending-remove.md) (`2026-11-27` — done`)
  - *(+32 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- **Post-M6 (`main` @ `031f11c`, réinstallé) :** `SPEC-MET-06` (`detail_slug`, `purge_lifecycle_state`, `--purge-state`/`--if-exists`, `dashboard_provider.py` filtrage `list_pending_sessions` & orphelins) ; `85/85` tests PASS.
