# Backlog d'idées futures — Écosystème Gravity (`v0.3+` / `v0.5+`)

- **Date :** 2026-11-24
- **Statut :** `backlog`
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-metrics` | `gravity-bridge` | `gravity-architect`
- **Handoffs :** aucun *(idées en réserve — à cadrer au fil des lots après stabilisation des releases courantes)*

---

## 1. Règle de priorisation (YAGNI)

Les pistes ci-dessous sont volontairement **mises en réserve** derrière la clôture du lot courant (`docs`, `templates`, `intégrité`, tests `dev` et releases `dev -> main`) dans [`ECOSYSTEM.md`](../ECOSYSTEM.md). Elles ne doivent être ni implémentées par anticipation, ni découpées en `handoffs/` sans cadrage dédié.

---

## 2. Pistes prioritaires (post-release courante)

### 1. Découpage SRP des monolithes critiques (`> 1 500 L`)
- **Besoin :** solder les 2 erreurs `audit_ecosystem.py --strict` restantes : `gravity-metrics/plugin/metrics/collector.py` (`3 078 L`) et `gravity-bridge/plugin/core/store.py` (`2 098 L`).
- **Périmètre envisagé :** découpe en sous-modules SRP cohésifs en conservant les façades publiques et 100 % des tests existants verts.

### 2. Audit pré-release multi-repos (`gravity/scripts/release_check.py`)
- **Besoin :** coordonner proprement les releases des 5 dépôts autonomes sans oubli de branche, version, tag ou worktree résiduel.
- **Périmètre envisagé (100 % lecture seule) :**
  - Vérifier sur chacun des 5 dépôts : branche active (`dev`), présence de `main` locale alignée sur `origin/main`, absence de worktrees résiduels et cohérence `plugin/plugin.json` / `CHANGELOG.md` / tags.
  - Exécuter les 3 vérifications obligatoires par dépôt (`validate.py --strict`, `agy plugin validate ./plugin --strict`, suite `unittest`).
  - Générer la checklist `dev -> main` + tags annotés `vX.Y.Z` et les notes de release consolidées.
- **Garde-fou :** strictement aucun `git commit`, `git push` ou `git tag` automatique.

### 3. Observabilité avancée `gravity-metrics` & comparateur A/B
- **Besoin :** mesurer objectivement le ROI réel des optimisations (`SKILL.md`, `rules`, boucle `metrics -> workflow auto`) et éliminer les faux positifs d'audit (`gt_entities`, `duplicate_role_spawns`, sur-pondération des phases).
- **Périmètre envisagé :**
  - Affiner les détecteurs `metrics`, ajouter `cli.py compare --before ... --after ...` et une vue comparative dédiée dans la MCP App `open_gravity_dashboard`.
  - Ajouter des seuils optionnels dans `$GRAVITY_HOME/metrics/budgets.json` (cache hit minimal, contexte max, plafond USD) affichés en badges lecture seule.

### 4. Sauvegarde / transfert portable de `$GRAVITY_HOME` (`/gravity backup`)
- **Besoin :** transférer ou sauvegarder proprement l'état centralisé (`metrics`, `bridge`, `workflow`, `architect`) entre machines sans corruption.
- **Périmètre envisagé :** option `init_env.py --backup <archive.zip>` 100 % stdlib (`zipfile` + `sqlite3.backup()` WAL-safe pour `bridge.db`), excluant caches temporaires et secrets, avec contrôle d'intégrité à la génération.

---

## 3. Pistes moyen terme

### 5. Pont léger `/learn` natif & `evals/cases.json` (`gravity-workflow` + `gravity`)
- **Principe (Natif d'abord) :** conserver 100 % la commande slash native **`/learn`** d'Antigravity (déjà référencée dans `gravity-workflow/plugin/skills/gravity-workflow/references/08-session-learning.md`) sans doublon `/gravity-workflow learn` ni hook `PreToolUse` bloquant.
- **Garde-fous passifs :**
  - `gravity-workflow` (`validate.py --workspace`) : contrôler le budget `AGENTS.md <= 2 500 o`, avertir/bloquer tout second fichier `trigger: always_on` dans `.agents/rules/` (hors `01-safety-boundaries.md`), et valider la syntaxe et la whitelist AST des prédicats `auto_checks` dans `.agents/gravity-workflow/evals/cases.json`.
  - `gravity` (`/gravity doctor` / `init_env.py --check`) : alerte lecture seule si des règles globales (`~/.gemini/config/rules/`, `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`) ajoutent une taxe `always_on` inter-sessions.
- **Pont léger (`evals/cases.json`) :** helper CLI non-interactif 100 % stdlib (`eval_checks.py --add-case` / `/gravity-workflow evals add`) validant l'unicité d'ID `CASE-XX` et la whitelist AST avant écriture UTF-8 LF dans `.agents/gravity-workflow/evals/cases.json`.

### 6. Pont `gravity-architect` <-> `gravity-bridge` (handoffs sans copier-coller)
- **Besoin :** fluidifier la transmission des `handoffs/*.md` entre l'atelier `gravity-workshop` et les dépôts suivis tout en gardant un découplage strict.
- **Périmètre envisagé (zéro import Python croisé) :**
  - Poster un handoff validé dans un fil `gravity-bridge` vers le dépôt cible avec **validation humaine explicite obligatoire** avant tout `dispatch=true`.
  - Lors de `/gravity-architect sync`, lecture optionnelle SQLite en lecture seule (`?mode=ro` sur `$GRAVITY_HOME/bridge/bridge.db`) de l'état des fils associés dans `ECOSYSTEM.md`.

### 7. Matrice CI GitHub Actions standardisée (Linux + Windows)
- Workflow `.github/workflows/ci.yml` minimal commun aux 5 dépôts (`ubuntu-latest` + `windows-latest`, Python 3.10 & 3.12) exécutant `validate.py --strict`, `unittest` et `audit_ecosystem.py --strict`.

---

## 4. Idées écartées à ce stade (Garde-fou YAGNI)

- **Générateur de 6e plugin (`scaffold_module.py`) :** inutile tant qu'aucun 6e module concret n'est acté.
- **Bus d'événements / daemon complexe inter-modules :** fichiers JSONL/SQLite sous `$GRAVITY_HOME` suffisants.
- **Auto-dispatch en chaîne ou auto-merge vers `main` :** contraire aux garde-fous de validation humaine explicite (`dispatch=true`, releases taguées).
- **Doublon `/gravity-workflow learn` :** inutile face au `/learn` natif ; se limiter aux garde-fous passifs et au pont orthogonal `/gravity-workflow evals add`.

---

## 5. Critères d'activation future

Une piste de ce backlog ne passe en spécification active (`draft` -> `validated`) que si les 3 conditions suivantes sont réunies :
1. **Besoin confirmé sur l'écosystème courant** après clôture du lot courant dans [`ECOSYSTEM.md`](../ECOSYSTEM.md).
2. **Respect des invariants écosystème** : 100 % stdlib Python 3.10+, zéro couplage runtime inter-dépôts, stockage centralisé sous `$GRAVITY_HOME`, séparation stricte `gravity-workshop`.
3. **Cadrage `/grill-me /gravity-architect` dédié** (critères de succès, tests isolés `TemporaryDirectory`, impacts docs/validateurs) avant génération de tout `handoff`.
