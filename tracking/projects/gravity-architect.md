# Suivi Projet — Gravity Architect (`gravity-architect`)

<!-- AUTO:START:project-meta:gravity-architect -->
- **Dépôt :** `../gravity-architect`
- **Rôle :** Conception, intégrité écosystème, stockage Hot/Cold, veille plateforme et contrôle de mise à niveau
- **Release (`main`) :** `v0.5.1` (`d1dc3c9`) — [`gravity-architect-CHANGELOG.md`](../../archives/changelogs/gravity-architect-CHANGELOG.md)
- **Branche `dev` :** `673a582` (`+14` vs `main`, +14 post-`v0.5.1`), manifeste `0.5.1`
- **Installé local :** `0.5.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity-architect -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 100 % stdlib Python 3, 9 champs sans BOM, `module.json` v1 (`architect`), `rules/AGENTS.md`, `SKILL.md` + `workflows-and-hygiene.md` (cycle 4 phases 100 % natif `wave_runner.py`/`/swarm`, routage `quick`/`standard`, `0` Bridge actif, `/compact > 250k`).
- **Moteur (`sync_tracking.py`, `core/waves.py`) :** registre `ateliers.json` (MRU max 20), planification par vagues disjointes (`<= 5` fichiers code/task, ancres `::`/`~L`), `privacy.public_mode`, `editorial_state.json`.
- **Bootstrap & validation (`scripts/`) :** `init_workspace.py` (`--discover`/`--add`), `atelier_status.py` (`PreInvocation` RO sans sonde `bridge.db`) & `validate.py --strict`.

## 2. Dernière release (`v0.5.1` — `2026-11-24`)
- **`v0.5.1` (`main`, `d1dc3c9`) :** découpage SRP `plugin/core/` (`6` modules `<= 610 L`), alignement UX, `install --strict` (`11/11`), `audit_ecosystem PASS`, `35/35` tests ([CHANGELOG](../../archives/changelogs/gravity-architect-CHANGELOG.md)).
- **`0.5.0` / `0.4.0` :** garde-fou dépôt produit, D4, `audits/code/`, `/gravity-architect audit`.

## 3. Invariants (source unique)
- **`refonte/socle`** (base `main`, archive `dev` `673a582` / WIP `ed9e78e` RO) ; **100 % stdlib Python 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) ; `Spec ID`/`Spec source == validated` dans `waves.py`.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-architect -->
- **Tasks en attente (`tasks/`) :** en cours de génération M2–M6 (`TASK-WS-01` réconciliation).
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w1-gravity-architect-wave-names.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-wave-names.md) (`superseded -> TASK-ARCH-03a`)
  - [`2026-11-25-w1-architect-swarm-default.md`](../../tasks/archive/2026-11-25-w1-architect-swarm-default.md) (`done`)
  - [`2026-11-25-w1-gravity-architect-dip-wave-plan.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-dip-wave-plan.md) (`done`)
  - [`2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-phase4-ro-and-swarm-briefs.md) (`done`)
  - *(+13 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-architect -->

### Pistes actives
- `DEC-ARCH-01` (`refonte/socle`) : `TASK-ARCH-01` (M2 : portage `waves.py`/`atelier_status.py` + durcissement `Spec source` & `AUD-05-09`) ; M4 : `_shared` + `SPI-1` `dashboard_provider.py` + liens `CHANGELOG.md` WIP `ed9e78e`.
