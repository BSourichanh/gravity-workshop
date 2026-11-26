# Écosystème Gravity (`DEC-ARCH-01` · `refonte/socle`)

<!-- AUTO:START:ecosystem-meta -->
- **Atelier :** `gravity-workshop` *(privé, RO stricte sur `../gravity*`, mono-workspace `Porte 3`)*
- **Snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-11-26)* · **CLI `agy` :** `1.5.17`
- **Charte :** [`AGENTS.md`](AGENTS.md) · **Conception M1 :** [`docs/conception/00-INDEX.md`](docs/conception/00-INDEX.md) · **Warm :** [`docs/INDEX.md`](docs/INDEX.md) · **Cold :** [`archives/README.md`](archives/README.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis (`DEC-ARCH-01` Option C2)

<!-- AUTO:START:ecosystem-projects -->
| Projet | Base `main` | Archive `dev` (`+commits`) | Branche cible | Installé | Fiche |
|---|---|---|---|---|---|
| **Gravity Core + SSOT** (`../gravity`) | `v0.3.0` (`b7995a4`) | `854114e` (`+22`) | `refonte/socle` | `0.3.0` | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.5.1` (`d1dc3c9`) | `673a582` (`+14`, WIP `ed9e78e`) | `refonte/socle` | `0.5.1` | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.4.0` (`658d8b9`) | `cab1056` (`+13`) | `refonte/socle` | `0.4.0` | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.5.1` (`773f4c6`) | `94bf14c` (`+16`) | `refonte/socle` | `0.5.1` | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
<!-- AUTO:END:ecosystem-projects -->

## 2. Veille Antigravity

<!-- AUTO:START:ecosystem-antigravity -->
| Surface | Dernière release | Suivies | Détails |
|---|---|---|---|
| **App / CLI** | `v2.35.2` / `v1.5.16` | 5 dernières | [`app.md`](tracking/antigravity/releases/app.md) · [`cli.md`](tracking/antigravity/releases/cli.md) |
| **IDE / Ext / SDK** | `v2.8.0` / `v1.13.0` / `v0.1.24` | 5 dernières | [`ide.md`](tracking/antigravity/releases/ide.md) · [`sdk.md`](tracking/antigravity/releases/sdk.md) |
<!-- AUTO:END:ecosystem-antigravity -->

Impacts : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Socle normatif (`M1`):** [`00-INDEX.md`](docs/conception/00-INDEX.md) (`12` `SPEC-*`, `M1–M6`, `gravity_shared` + `SPI-1..4`).
- **Specs & Tasks actives (`specs/`, `tasks/`):** en cours de génération M2 post-assainissement (`TASK-WS-01` / `TASK-ARCH-01`).
- **Archives (`specs/archive/`, `tasks/archive/`):** `47` specs et `108` tasks pré-refonte réconciliées (`superseded`, voir [`_RECONCILIATION.md`](specs/archive/_RECONCILIATION.md)).
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Feuille de route (`M2–M6`)

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `archive/pre-refonte-dev` (`+22`/`+14`/`+13`/`+16` commits) et `archive/pre-refonte-wip` (`ed9e78e`, `83a8a7e`) figés en référence RO (`R3`).
- `M2` (`refonte/socle`): assainissement budgets Hot/Warm (`TASK-WS-01`) et garde-fous `waves.py` (`TASK-ARCH-01`).
- Cibles `M3–M5` : extraction `gravity/shared/gravity_shared/` (`sync_shared.py --check`), `SPI-1..3`, décomposition `< 800 L` (`collector.py`, `python_ast.py`, `inline_scripts.py`, `init_env.py`, `profile_engine.py`, `patch_apply.py`).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes actives (`ROADMAP.md`)
- **M2 (`TASK-WS-01/02`, `TASK-ARCH-01`):** gouvernance PM, traçabilité `Spec -> Task -> Wave`, validation `waves.py --check-waves`.
- **M3 (`SPEC-SHARED-01..03`):** socle `gravity_shared` 100 % stdlib Python 3.10+ (Linux/Windows) & `sync_shared.py`.
- **M4–M6:** portage & refonte modulaire des 4 plugins, puis E2E Tiers 1–5 + `audit_ecosystem.py --verify-parallel --strict --check-installed`.
