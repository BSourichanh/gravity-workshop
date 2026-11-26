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
| **Gravity Core + SSOT** (`../gravity`) | `v0.3.0` (`b7995a4`) | `854114e` (`+22`) | `refonte/socle` (`9815d61`, M4 DONE) | `0.3.0` | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.5.1` (`d1dc3c9`) | `673a582` (`+14`, WIP `ed9e78e`) | `refonte/socle` (`250d5c2`, M4 DONE) | `0.5.1` | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.4.0` (`658d8b9`) | `cab1056` (`+13`) | `refonte/socle` (M5 EN COURS) | `0.4.0` | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.5.1` (`773f4c6`) | `94bf14c` (`+16`) | `refonte/socle` (M5 EN COURS) | `0.5.1` | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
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
- **Socle normatif (`M1`):** [`00-INDEX.md`](docs/conception/00-INDEX.md) (`12` `SPEC-*` validées dans `specs/`, `gravity_shared` + `SPI-1..4`, directive `SessionStart` `"enabled": false`).
- **Tasks actives (`tasks/`):** `16` tasks restantes (`14` M5 `gravity-workflow`/`gravity-metrics` `W6–W12`, `2` M6 `W16–W17`, voir [`TRACEABILITY.md`](tracking/TRACEABILITY.md)).
- **Archives (`specs/archive/`, `tasks/archive/`):** `47` specs et `129` tasks (`110` pré-refonte/M2 + `5` M3 + `14` M4 `done`, voir [`_RECONCILIATION.md`](specs/archive/_RECONCILIATION.md)).
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Feuille de route (`M4–M6`)

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `archive/pre-refonte-dev` (`+22`/`+14`/`+13`/`+16` commits) et `archive/pre-refonte-wip` (`ed9e78e`, `83a8a7e`) figés en référence RO (`R3`).
- `M3` (`gravity@f870405`) & `M4` (`gravity@9815d61` `188/188` tests, `gravity-architect@250d5c2` `76/76` tests, `TASK-WS-03`) **DONE** sur `refonte/socle`.
- `M5` EN COURS (`gravity-workflow`, `gravity-metrics`) : split `< 800 L` (`collector.py`, `python_ast.py`, `inline_scripts.py`, `profile_engine.py`, `patch_apply.py`), `_shared`, `SPI-1..3`, `SessionStart` `"enabled": false` (`PreInvocation` actif).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes actives (`ROADMAP.md`)
- **M1–M4 DONE (`refonte/socle`):** conception, gouvernance PM, `gravity_shared` (`SPI-4`), `gravity` (`SPI-1`, CLI/audit `< 750 L`), `gravity-architect` (`waves.py`, `atelier_status.py`, `dashboard_provider.py`), `gravity-workshop` (`TASK-WS-03`).
- **M5 EN COURS (`SPEC-WF-01`, `SPEC-MET-01`):** refonte modulaire `gravity-workflow` & `gravity-metrics` (`W6–W12`).
- **M6 Planifié (`SPEC-GOV-03`):** Python 3.10+ nu, Tiers E2E 1–5, `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`.
