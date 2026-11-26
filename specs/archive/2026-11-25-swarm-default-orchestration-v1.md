# Bascule Swarm Optimisé par Défaut & Opt-in `run_workflow` (v1)

- **Date :** 2026-11-25
- **Statut :** `superseded` *(archivé M2 `TASK-WS-01` — Vagues 3–4 livrées sur `archive/pre-refonte-dev` ; alignement docs `gravity` absorbé dans `SPEC-CORE-02` / `TASK-CORE-04`)*
- **Projets impactés :** `gravity-workflow` | `gravity-architect` | `gravity` *(absorbé `TASK-CORE-04`)* *(et clôture `gravity-workshop`)*
- **Tasks :**
  - Vague 3 : [`2026-11-25-w1-workflow-execution-engine.md`](../../tasks/archive/2026-11-25-w1-workflow-execution-engine.md) (`done`), [`2026-11-25-w1-architect-swarm-default.md`](../../tasks/archive/2026-11-25-w1-architect-swarm-default.md) (`done`), [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](../../tasks/archive/2026-11-25-w1-gravity-core-docs-swarm-default.md) (`superseded` -> `TASK-CORE-04`)
  - Vague 4 : [`2026-11-25-w2-workflow-swarm-wave-cli.md`](../../tasks/archive/2026-11-25-w2-workflow-swarm-wave-cli.md) (`done`)

---

## 1. Problème & Critères de succès

Jusqu'ici, les skills et guides `gravity-architect`, `gravity-workflow` et `gravity` plaçaient `run_workflow` (`wave_runner.py` / `review_pipeline.py`) comme moteur d'exécution par défaut en Phase 3 Production, reléguant `swarm` en repli. Or `swarm` natif Antigravity apporte :
- visibilité temps réel sur le Swarm Board et arrêt/reprise granulaires par worker ;
- isolation naturelle des pannes (1 worker en échec n'annule pas les autres) ;
- conservation de l'état `waiting` à `0` token permettant des remédiations à cache chaud ;
- épinglage explicite des modèles par rôle (builders rapides, vérifieur indépendant cross-model sur `standard`/`deep`).

### Critères de succès mesurables
1. **Moteur par défaut :** `profile_engine.py` expose `execution_engine: "swarm"` (`VALID_EXECUTION_ENGINES = ("swarm", "run_workflow")`, CLI `--engine`), avec parité stricte `plugin/templates/.agents/gravity-workflow/profile.json` ↔ `workspace-template/.agents/gravity-workflow/profile.json` ↔ `default_profile()`.
2. **Helper CLI déterministe (`0` token LLM) :** `plugin/workflows/swarm_wave.py` (`100 %` stdlib, `< 450 L`) orchestre le cycle `prepare` / `diff` / `apply` / `cleanup` sur `wave_plan_v1` avec worktrees détachés isolés sur `../<repo>`, briefs publics ultra-compacts (`<= 700` chars) et calcul adaptatif de la topologie reviewer.
3. **Cohérence écosystème & budgets :** `gravity-architect`, `gravity-workflow` et `gravity` docs basculent sur Swarm optimisé par défaut tout en gardant `run_workflow` en opt-in explicite (`--engine run_workflow`) et pour `/gravity-workflow evals`. Budgets Hot respectés (`SKILL.md <= 6 000 o`, `templates/AGENTS.md <= 2 500 o`), `audit_ecosystem.py --verify-parallel --strict` vert à 100 %.

---

## 2. Capacités existantes vérifiées & 3 contrôles

1. **ROI / KISS / YAGNI / Natif d'abord :** Antigravity fournit nativement `swarm` (`title`, `models`, `add`, `workspace`, `kill`) et `gravity-metrics` trace déjà `mode="swarm"` et ses 4 jalons. `patch_apply.py` fournit déjà `create_repo_worktree`, `_read_worktree_patch`, `_safe_save_verified_patch`, `apply_verified_patch`, `cleanup_worktree_best_effort` et `BUILDER_HYGIENE_DIRECTIVE`. `swarm_wave.py` réutilise directement ces primitives sans réinvention.
2. **Compatibilité Antigravity (`IMPACT.md`) :** en atelier multi-dépôts (`gravity-workshop`), `swarm(workspace="share")` clone le workspace racine et non `../<repo>` — `swarm_wave.py` isole chaque dépôt cible dans `$GRAVITY_HOME/workflow/worktrees/`. En mono-dépôt, `workspace="share"` est utilisé nativement.
3. **Standard (`repo-standard.md`) :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé dans manifests, découpage `<= 5` fichiers code par task, `gravity-architect` découplé des noms de scripts internes de `gravity-workflow`.

---

## 3. Options & Arbitrage (`/grill-me`, 4 décisions actées)

| Décision | Option retenue | Alternatives rejetées | Motivation |
|---|---|---|---|
| **D1 — Portée** | Bascule `swarm` par défaut dans `gravity-architect`, `gravity-workflow` et `profile_engine.py` (`execution_engine="swarm"`, `--engine`), `run_workflow` conservé en opt-in & `evals`. | Skills seuls sans `profile_engine.py` ; retrait complet `wave_runner.py` ; blocage `PreToolUse`. | Rend le choix observable/configurable par workspace sans casser les workflows ou evals existants. |
| **D2 — Worktrees & briefs** | Nouveau helper CLI `workflows/swarm_wave.py` (`prepare`/`diff`/`apply`/`cleanup`) sur `wave_plan_v1` en multi-dépôts ; `workspace="share"` natif en mono-dépôt. | Extensions ad hoc dans `patch_apply.py` ; commandes git manuelles dans briefs. | Déterminisme `0` token, briefs publics ultra-compacts, séparation nette vs `run_workflow`. |
| **D3 — Topologie Swarm** | Builders rapides (`Hydrogen`/`3.8 Flash` via `swarm models`), cache chaud (`waiting`) + `kill` post-apply ; Reviewer à froid (0 `fork`) adaptatif : `1` reviewer mutualisé rapide (`quick`) vs `1` reviewer/tâche modèle critique (`standard`/`deep` si `allow_pro=true`) ; 0 `@monitor` défaut. | `1` reviewer unique pour tout ; `@monitor` auto dès 3 tâches. | Équilibre coût/quota et indépendance critique sur les lots à risque. |
| **D4 — Périmètre & dogfooding** | `gravity-workflow`, `gravity-architect`, docs `gravity` Core (0 modif `gravity-metrics`), clôture `gravity-workshop` et dogfooding Swarm optimisé dès Phase 3. | Ignorer docs `gravity` Core ; auditer `gravity-metrics`. | Cohérence documentaire complète et validation réelle immédiate. |

---

## 4. Architecture retenue

```text
Root (gravity-workshop, RO sur ../gravity*)
  └─ waves.py --export-wave <N> -> wave_plan_v1.json
  └─ python swarm_wave.py prepare --wave-plan wave_plan_v1.json --json
       ├─ crée git worktree détaché par dépôt ($GRAVITY_HOME/workflow/worktrees/)
       ├─ génère builder_briefs (<= 700 chars, pointeurs plan_file/worktree, Caveman, hygiène)
       └─ calcule reviewer_topology (quick: 1 mutualisé flash | standard/deep: 1/tâche critique)
  └─ swarm(models) + swarm(title) + swarm(add) builders en parallèle (modèle rapide)
  └─ python swarm_wave.py diff --state <state.json> --json
       └─ extrait .patch + génère reviewer_briefs (pointeurs .patch + plan_file)
  └─ swarm(add) reviewers à froid (0 fork) -> remédiation cache chaud si FAIL (max 1)
  └─ python swarm_wave.py apply --state <state.json> --tasks <PASS_IDS> --json
       └─ apply_verified_patch sur dev + cleanup_worktree_best_effort
  └─ swarm(kill) workers + commit local dev (Root seul)
```

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md), [`gravity-architect.md`](../../tracking/projects/gravity-architect.md) et [`gravity.md`](../../tracking/projects/gravity.md) :
  - `gravity-workflow` : `profile.json` parity (`plugin/templates/` == `workspace-template/` == `default_profile()`), stdlib 100 %, `SKILL.md <= 6 000 o`.
  - `gravity-architect` : `SKILL.md <= 6 000 o`, `templates/AGENTS.md <= 2 500 o`, aucun token interdit (`wave_runner.py`, `last_verified.patch`, etc.) dans `plugin/` ou `README.md`.
  - `gravity` : docs et `SKILL.md` alignés sans couplage dur.

---

## 6. Découpage en tasks (`2` vagues : `3` & `4`, `4` tasks)

1. [`2026-11-25-w1-workflow-execution-engine.md`](../../tasks/archive/2026-11-25-w1-workflow-execution-engine.md) — *Vague 3 (`done`) — `gravity-workflow` (`standard`, `5` code) : `execution_engine="swarm"` dans `profile_engine.py`, fallback `patch_apply.py`, validateur et parité `profile.json`.*
2. [`2026-11-25-w1-architect-swarm-default.md`](../../tasks/archive/2026-11-25-w1-architect-swarm-default.md) — *Vague 3 (`done`) — `gravity-architect` (`quick`, `0` code) : bascule Swarm par défaut dans `SKILL.md`, `workflows-and-hygiene.md`, `templates/AGENTS.md`, READMEs et tests.*
3. [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](../../tasks/archive/2026-11-25-w1-gravity-core-docs-swarm-default.md) — *Vague 3 (`superseded` -> `TASK-CORE-04`) — `gravity` (`quick`, `0` code) : alignement documentaire Swarm par défaut et `run_workflow` opt-in.*
4. [`2026-11-25-w2-workflow-swarm-wave-cli.md`](../../tasks/archive/2026-11-25-w2-workflow-swarm-wave-cli.md) — *Vague 4 (`done`) — `gravity-workflow` (`standard`, `1` code, dép. `w1-workflow-execution-engine`) : helper CLI `workflows/swarm_wave.py`, tests `test_swarm_wave.py`, skills et docs.*
