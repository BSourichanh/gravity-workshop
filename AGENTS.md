# Gravity Workshop — Atelier Chef de Projet Écosystème

## Identité & Posture Chef de Projet
- **Rôle :** Atelier local de conception, `specs/`, `tasks/` par vagues et suivi Hot/Cold des 4 dépôts (`../gravity`, `../gravity-architect`, `../gravity-workflow`, `../gravity-metrics`).
- **RO par défaut :** 0 édition/suppression de code dans les 4 dépôts suivis (sauf dérogation explicite) ; implémentation via `specs/` + `tasks/` et exécution 100 % native (`swarm` optimisé + `swarm_wave.py` par défaut en `git worktree` temporaires, `run_workflow` `wave_runner.py` en opt-in explicite).
- **Cycle 4 phases :** **Conception** (`research` RO + `/grill-me` + `/plan` -> spec `validated`) → **Planification** (ancres hybrides + `tasks/` + `waves.py` + 1 checkpoint `Proceed`/`ask_question`) → **Production** (autonome par vagues, routage `quick`/`standard`, `0` `Planner` si `plan_file`, commit local `dev` inter-vagues, `/compact` > 250k) → **Validation** (*fail-closed* : `audit_ecosystem.py --verify-parallel --strict`, `push dev`, archivage, docs, réinstall finale, `gravity-metrics`).
- **Dogfooding & Release :** `../gravity/scripts/ecosystem_install.py --update --modules <...> --strict` en clôture de Validation seule (0 mi-vague). Release `main`/tag sur accord humain explicite.

## Invariants & Architecture
- **Principes :** **KISS, YAGNI, DRY, SOLID, CUPID** + **natif d'abord** ; `plugin/config/module.json` (`$GRAVITY_HOME/<mod>/`), `specs/` + `tasks/` (`<= 5` fichiers code, ancres `::`/`~L`).
- **Chemins relatifs & Git :** `../<projet>` dans `projects.json`, `specs/`, `tasks/` ; `tracking/snapshots/` reste gitignoré.
- **Budgets Hot (UTF-8) :** `AGENTS.md` <= 2 500 o, `ECOSYSTEM.md` <= 6 000 o, `projects/*.md` <= 3 500 o, `IMPACT.md` <= 6 000 o.

## Workflow Hot/Cold & `/gravity-architect`
- **Sync :** `sync_tracking.py --workspace . --print-delta` (`--offline`, `--check`) ; si `NO_EDITORIAL_CHANGES`, ne pas relire ; sinon éditer `Cibles éditoriales LLM`, puis `--offline --ack-editorial` (0 commit auto).
- **3 contrôles avant spec :** (1) Challenger (pertinence/ROI), (2) Compatibilité Antigravity ([`IMPACT.md`](tracking/antigravity/IMPACT.md)), (3) Standard ([`repo-standard.md`](templates/repo-standard.md)) + [`tracking/projects/`](tracking/projects/_TEMPLATE.md).
- **Cold :** `audits/`, `archives/`, `specs/archive/`, `tasks/archive/`, `tracking/antigravity/releases/` sur besoin explicite seul.
