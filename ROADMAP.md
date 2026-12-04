# Roadmap — Écosystème Gravity (`DEC-ARCH-01` · `M1–M6` `DONE`)

Référentiel complet : [`docs/conception/05-gouvernance-pm-et-plan-execution.md`](docs/conception/05-gouvernance-pm-et-plan-execution.md).

## Jalons du programme de refonte (`main` post-merge `refonte/socle`)

| Jalon | Périmètre | Statut |
|---|---|---|
| **M1 — Préservation Git & Conception** | Snapshot immuable `archive/pre-refonte-*` (+65 commits `dev` + WIP) + dossier [`docs/conception/00..05`](docs/conception/00-INDEX.md) + décision `DEC-ARCH-01` Option C2 (`4.90/5.00`). | **DONE** (`refonte/conception` @ `e36789a`) |
| **M2 — Gouvernance PM, Anti-Dérive & Base Git** | Branche `refonte/socle` + `.gitattributes`, budgets Hot/Warm, réconciliation pré-refonte, `Spec ID`/`Spec source == validated` dans `waves.py` (`TASK-WS-01/02`, `TASK-ARCH-01`), specs & tasks `M2–M6`. | **DONE** (`refonte/socle` @ `3c041d9`) |
| **M3 — Socle partagé `gravity_shared` (`SPI-4`)** | Primitives 100 % stdlib Python 3.10+ (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `transcript_reader`, `installer_core`, `validator_core`, `signal_bus`) + `scripts/sync_shared.py` (SHA-256). | **DONE** (`gravity@f870405`, `63/63` + `4/4` tests) |
| **M4 — Refonte `gravity`, `gravity-architect`, `gravity-workshop`** | Dispatcher `SPI-1`, décomposition `init_env.py`/`validate.py`, `audit_ecosystem.py` + `audit_checks.py`, portage `core/bundle.py`/`updater.py`, durcissement `waves.py`/`sync_tracking.py`, alignement `TASK-WS-03`. | **DONE** (`gravity@5c5403b` `191/191`, `architect@bcc8255` `77/77`) |
| **M5 — Refonte `gravity-workflow` & `gravity-metrics`** | Décomposition SRP `< 800 L` (`python_ast*.py` en 8 modules, `inline_scripts.py`, `profile_engine.py`, `patch_apply.py`, `collector.py`), adoption `_shared` + `SPI-1..3`, `SessionStart` `"enabled": false` (`PreInvocation` actif), retrait legacy. | **DONE** (`gravity-metrics@095939e` `81/81`, `gravity-workflow@1cb32d6` `106/106` + `75/75`) |
| **M6 — Validation finale & Clôture `main`** | `530/530` tests unitaires Python 3.10+ nu, `444/444` E2E Tiers 1–4 + Tier 5 adversarial (`_e2e_suite/`), parité Linux/Windows, `sync_shared --check`, `audit_ecosystem --verify-parallel --strict` (`12/12`), `--check-installed` (`4/4` `OK+INST`), merge `--ff-only` `refonte/socle -> main` & réinstall locale. | **DONE (`VICTORY CONFIRMED`)** (`gravity@d7ce83c`, `workflow@39eb9be`, `metrics@917085b`, `architect@903857c`, `workshop@c4e3db5`) |

## Règles de transition Git (`R3`)
- `refonte/socle` a été fusionnée `--ff-only` dans `main` sur les 5 dépôts sur accord humain explicite (`Porte 6`), et les 4 plugins ont été réinstallés localement (`~/.gemini/config/plugins/`).

## Backlog d'idées (post-M6)
- **`gravity-ui` *(Phase 1 Conception — `SPEC-UI-01` `draft`)* :**
  - **Dossier de conception :** [`docs/conception/gravity-ui/00-INDEX.md`](docs/conception/gravity-ui/00-INDEX.md) (`00..04`) · **Spécification :** [`SPEC-UI-01`](specs/2026-12-04-gravity-ui-module.md) (`draft`).
  - **Architecture retenue (`DEC-UI-01..05`) :** 5e dépôt plugin autonome `../gravity-ui` (`DEC-ARCH-01`, `ui.mode: "mcp-app"`, `_shared` SHA-256, `$GRAVITY_HOME/ui/`), hybride **MCP App `aux_pane`** (`sendMessage` / `updateModelContext` / persistance eager) + **reverse-proxy loopback stdlib `127.0.0.1:<P>`** monté à `/` (mode navigateur synchronisé) + **SSOT JS `Cibler UI`** réutilisable en artefact `generative_ui`.
  - **Périmètre v1 :** prototypes `srcdoc` & apps `localhost`, multi-viewports (`Fluide`, `1280`, `768`, `375`, `aux_pane 420/760`), switch thème/scénarios, marqueurs `#1..#N`, inspecteur visuel léger + contraste WCAG 2.1, format `[UX-PIN]` v2 hybride (`+ Styles` opt-in), `SPI-1` (`dashboard_provider.py`) & `SPI-2` (`capture_policy`). *(Backlog v2 : historique versions & comparaison A/B.)*
