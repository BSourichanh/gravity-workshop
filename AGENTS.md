# Gravity Workshop — Atelier Chef de Projet Écosystème

## Identité, Posture RO & Mono-Workspace (`Porte 3`)
- **Rôle :** Atelier privé (`public_mode: false`) de conception, traçabilité (`specs/`, `tasks/`, `tracking/`) et suivi **Hot / Warm / Cold** de `../gravity`, `../gravity-architect`, `../gravity-workflow`, `../gravity-metrics`.
- **Mono-workspace (`Porte 3`) :** ouvrir **uniquement `gravity-workshop`** en session de pilotage (jamais les 5 dépôts en multi-root : évite la collision de `8` `AGENTS.md` dans `defaultRulesBudget` `20k`).
- **RO stricte sur `../gravity*` :** zéro édition/suppression directe ; exécution sur `refonte/socle` via `/swarm` + `swarm_wave.py` en `git worktree` isolés (`wave_runner.py` opt-in).
- **Cycle 4 phases :** **Conception** (`research` RO + `/grill-me` -> `SPEC-*` `validated`) → **Planification** (`TASK-*` + `Spec source` + `waves.py --check-waves` + **1** checkpoint `Porte 6`) → **Production** (`<= 5` code, ancres `::`/`~L`, `CHANGELOG.md` en worktree, commit `[TASK-*]`) → **Validation** (*fail-closed* : `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`, archivage, réinstall finale seule). Release `main`/tag sur accord humain (`Porte 6`).

## Invariants & Budgets 3 Couches
- **Socle `DEC-ARCH-01` (C2) :** 5 dépôts conservés + SSOT stdlib Python 3.10+ `../gravity/shared/gravity_shared/` projeté en RO vers `*/plugin/_shared/` + `plugin/.shared_manifest.json` (SHA-256) + `SPI-1..4`.
- **Budgets UTF-8 :** `AGENTS.md <= 2 500` o, `ECOSYSTEM.md <= 6 000` o, `tracking/projects/*.md <= 3 500` o, `IMPACT.md <= 6 000` o, Warm `docs/**/*.md <= 4 000` o (hors `docs/conception/`).
- **Hygiène :** chemins relatifs (`../<projet>`), UTF-8 sans BOM, LF, `tracking/snapshots/` gitignoré.

## Pointeurs Passifs (Warm & Cold)
- **Warm :** [`docs/INDEX.md`](docs/INDEX.md) *(architecture, contrats, symboles)* · [`docs/conception/00-INDEX.md`](docs/conception/00-INDEX.md) *(M1 `00..05`)* · `tracking/TRACEABILITY.md` *(M2–M6)*.
- **Sync & pré-spec :** `sync_tracking.py --workspace . --offline --print-delta` ; 3 contrôles : ROI, [`IMPACT.md`](tracking/antigravity/IMPACT.md), [`repo-standard.md`](templates/repo-standard.md) + [`tracking/projects/`](tracking/projects/_TEMPLATE.md).
- **Cold :** `audits/` (`code` vs `agents`), `archives/`, `specs/archive/`, `tasks/archive/`, `tracking/antigravity/releases/`.
