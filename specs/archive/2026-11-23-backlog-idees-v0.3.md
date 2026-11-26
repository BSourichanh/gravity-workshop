# Backlog d'idées futures — Écosystème Gravity (`v0.3+` / `v0.5+`)

- **Date :** 2026-11-24
- **Statut :** `superseded` *(archivé lors de M2 `TASK-WS-01` — éléments retenus absorbés dans `docs/conception/01-cahier-des-charges.md` et les specs M1–M6 ; `gravity-bridge` et `handoffs/` retirés)*
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-metrics` | `gravity-architect`
- **Absorption M2–M6 :**
  - Item 1 (`collector.py` SRP) → `SPEC-MET-01` (`TASK-MET-01a/b`, M5) ; référence historique `gravity-bridge/store.py` retirée.
  - Item 2 (`release_check.py`) → hors lot socle M1–M6 (remis en réserve post-M6).
  - Item 3 (observabilité `metrics`) → `SPEC-MET-01` (`TASK-MET-01/02`, M5).
  - Item 4 (export/import portable `$GRAVITY_HOME`) → déjà livré sous `/gravity export` & `/gravity import` (`core/bundle.py`, porté par `TASK-CORE-03b`, M4 ; ancien libellé `/gravity backup` retiré).
  - Item 5 (garde-fous `/learn` & `evals`) → `SPEC-WF-01` (`TASK-WF-04c`, M5).
  - Item 6 (pont `gravity-bridge` / `handoffs/`) → **retiré** (remplacé par `tasks/` + `wave_plan_v1` + `swarm_wave.py`, `SPEC-ARCH-01` / `SPEC-WF-01`).
  - Item 7 (CI Linux + Windows) → `SPEC-GOV-03` (`TASK-E2E-02`, M6).

---

## 1. Règle de priorisation (YAGNI)

Les pistes ci-dessous étaient mises en réserve derrière le lot antérieur dans [`ECOSYSTEM.md`](../../ECOSYSTEM.md). Elles sont désormais archivées (`superseded`) au profit du dossier de conception `docs/conception/00..05` et des specs canoniques M2–M6.

---

## 2. Pistes prioritaires (historique assaini)

### 1. Découpage SRP des monolithes critiques (`> 1 500 L`)
- **Besoin :** solder les erreurs `audit_ecosystem.py --strict` sur `gravity-metrics/plugin/metrics/collector.py` (`3 588 L` sur `archive/pre-refonte-dev`) et `python_ast.py` (`1 976 L`) — *(note : l'ancienne mention `gravity-bridge/plugin/core/store.py` est retirée suite au retrait de `gravity-bridge`)*.
- **Périmètre envisagé :** repris sous `TASK-MET-01` et `TASK-WF-01` (`M5`).

### 2. Audit pré-release multi-repos (`gravity/scripts/release_check.py`)
- **Besoin :** coordonner proprement les releases des 5 dépôts autonomes sans oubli de branche, version, tag ou worktree résiduel.
- **Périmètre envisagé (100 % lecture seule) :** vérifications `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest` ; aucun `git commit`, `git push` ou `git tag` automatique. *(En réserve post-M6.)*

### 3. Observabilité avancée `gravity-metrics` & comparateur A/B
- **Besoin :** mesurer objectivement le ROI réel des optimisations et éliminer les faux positifs d'audit. *(Repris dans `SPEC-MET-01` / `TASK-MET-01..02`.)*

### 4. Sauvegarde / transfert portable de `$GRAVITY_HOME` *(ex-brouillon `/gravity backup`, livré en `core/bundle.py`)*
- **Besoin :** transférer ou sauvegarder proprement l'état centralisé (`metrics`, `workflow`, `architect`) entre machines sans corruption.
- **Statut :** livré dans `gravity/plugin/core/bundle.py` (`--export` / `--import`), porté sur `refonte/socle` via `TASK-CORE-03b` (`SPEC-CORE-02`).

---

## 3. Pistes moyen terme

### 5. Pont léger `/learn` natif & `evals/cases.json` (`gravity-workflow` + `gravity`)
- **Principe (Natif d'abord) :** conserver `/learn` natif sans doublon `/gravity-workflow learn` ; validation `AGENTS.md <= 2 500 o` et `evals/cases.json` couverts dans `SPEC-WF-01` / `SPEC-CORE-02`.

### 6. Pont `gravity-architect` -> `tasks/` *(anciennement libellé `gravity-bridge` / `handoffs/`, RETIRÉ)*
- **Statut :** retiré définitivement ; remplacé par `tasks/` + `core/waves.py` (`wave_plan_v1`) + `workflows/swarm_wave.py`.

### 7. Matrice CI GitHub Actions standardisée (Linux + Windows)
- Parité Linux + Windows vérifiée en `M6` (`TASK-E2E-02`).

---

## 4. Idées écartées (Garde-fou YAGNI)
- **Générateur de 6e plugin (`scaffold_module.py`)** · **Daemon complexe inter-modules** · **Auto-dispatch/auto-merge `main`** · **Doublon `/gravity-workflow learn`**.

---

## 5. Critères d'activation (historique)
Archivé (`superseded`) le `2026-11-26` — remplacé par [`ECOSYSTEM.md`](../../ECOSYSTEM.md) et [`docs/conception/05-gouvernance-pm-et-plan-execution.md`](../../docs/conception/05-gouvernance-pm-et-plan-execution.md).
