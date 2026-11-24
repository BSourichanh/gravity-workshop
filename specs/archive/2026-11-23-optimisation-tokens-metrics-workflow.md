# Optimisation tokens et boucle metrics → workflow

- **Date :** 2026-11-23
- **Statut :** `done`
- **Projets impactés :** `tous (5 modules)` *(principalement `gravity-workflow`, `gravity-metrics`, `gravity`, `gravity-bridge`, `gravity-architect`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Ordre programme :** **3/6** *(prérequis Phases 1–2 livrés sur `dev` — cf. [`archive/2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md`](2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md) et [`archive/2026-11-23-notes-export-init-agents-principes.md`](2026-11-23-notes-export-init-agents-principes.md))*
- **Handoffs :** [`gravity-workflow`](../../../handoffs/archive/2026-11-23-gravity-workflow-tokens-signals.md), [`gravity-bridge`](../../handoffs/archive/2026-11-23-gravity-bridge-tokens-callbacks.md), [`gravity`](../../handoffs/archive/2026-11-23-gravity-core-tokens-d4.md), [`gravity-metrics`](../../handoffs/archive/2026-11-23-gravity-metrics-rules-d4.md), [`gravity-architect`](../../handoffs/archive/2026-11-23-gravity-architect-rules-d4.md)

---

## 1. Problème & Critères de succès

### Problème
L'analyse du snapshot local met en évidence deux gisements importants de gaspillage de tokens et un maillon d'architecture encore purement déclaratif :
1. **Boucle `metrics → workflow auto` non câblée :** `gravity-workflow/plugin/config/module.json` déclare `signals.consumes: ["session-metrics"]` et `gravity/docs/architecture.md` décrit cette boucle adaptative pour `v0.2.0`, mais **aucune ligne de code Python** dans `gravity-workflow` ne lit `$GRAVITY_HOME/metrics/data/history.jsonl`.
2. **Surcharge de `SKILL.md` à l'invocation *(tailles post-Phases 1–2)* :**
   - `gravity-workflow/plugin/skills/gravity-workflow/SKILL.md` pèse **15 323 o (140 lignes)** chargés d'un seul bloc alors que `references/00..09` existent déjà pour le chargement progressif.
   - `gravity-workflow/plugin/skills/caveman/SKILL.md` pèse **6 317 o** (`81 L`, exemples inline détaillés).
   - `gravity-bridge/plugin/skills/gravity-bridge/SKILL.md` pèse **6 892 o** (`58 L`, payloads détaillés inline).
   - `gravity-architect/plugin/skills/gravity-architect/SKILL.md` pèse **6 162 o** (`70 L`, au-dessus du plafond `6 000 o`).
   - `gravity/plugin/skills/gravity/SKILL.md` (`2 001 o`) impose `--json` indenté (`~6,5 Ko`) sur `/gravity` et `/gravity init` au lieu de la sortie texte compacte (`~900 o`, **Note 6 ventilée**).
3. **Coût permanent à chaque tour des `plugin/rules/AGENTS.md` :** après Phase 2, les 4 règles globales pèsent **`3 616 o` cumulés** (`gravity-metrics` `1 115 o`, `gravity` `963 o`, `gravity-architect` `889 o`, `gravity-bridge` `649 o`), injectés à chaque tour.

### Critères de succès mesurables
1. **Boucle `metrics → workflow auto` opérationnelle et bornée :** `gravity-workflow/plugin/observability/metrics_signals.py` lit `$GRAVITY_HOME/metrics/data/history.jsonl` en lecture seule sur les **5 dernières sessions archivées du projet** (`status == "archived"` ou absent pour rétrocompatibilité, excluant les sessions `active` incomplètes) et applique un ajustement strictement borné entre **`-5` et `+10` points** dans `compute_score()` tout en guidant `choose_evo_caveman()`.
2. **Dégradation gracieuse 100 % fail-safe :** si `gravity-metrics` n'est pas installé, si `history.jsonl` est absent/corrompu ou si le projet a `< 2` sessions archivées, `0` erreur et `0` impact sur le routage existant ; zéro import Python de `gravity-metrics`.
3. **Réduction mesurée des `SKILL.md` & `init_env.py` :**
   - `gravity-workflow/SKILL.md` : `15 323 o` → **`<= 6 000 o`**.
   - `caveman/SKILL.md` : `6 317 o` → **`<= 3 000 o`**.
   - `gravity-bridge/SKILL.md` : `6 892 o` → **`<= 3 500 o`**.
   - `gravity-architect/SKILL.md` : `6 162 o` → **`<= 5 800 o`** *(plafond D4 `<= 6 000 o`)*.
   - `gravity/SKILL.md` *(Note 6)* : sortie texte compacte (`init_env.py --status`, `init_env.py`, `init_env.py --check`, `~900 o`, fichier `<= 1 800 o`) par défaut ; `--json` réservé à `/gravity modules` et aux appels programmatiques.
4. **Cure permanente sur les 4 `plugin/rules/AGENTS.md` (D4) :** `3 616 o` → **`<= 2 000 o` cumulés** (cible éditoriale **`<= 600 o` par règle**, promotion `> 600 o` en `report.warn` dans `validate.py --strict`, plafond strict bloquant **`<= 1 000 o`**, prose française claire, `0` invariant perdu) + consolidation `AGENTS.md` racine (`<= 1 650 o`) sur `gravity-bridge` et `gravity-metrics`.
5. **Correctif `gravity-bridge` callback intermédiaire (`close=false`) :** notification appelant sur réponse cible `close=false` uniquement lorsqu'elle clôt un job outbound actif (`completed_job_ids`), sans poser `callback_dispatched_at` pour préserver le callback final à la clôture `close=true`.

---

## 2. Capacités existantes vérifiées

| Brique existante | Constat vérifié sur le snapshot local | Réutilisation / Point d'attention |
|---|---|---|
| `gravity-workflow/plugin/observability/profile_engine.py` | Stockage centralisé `$GRAVITY_HOME/workflow/workspaces/<hash>/` et **`evo` comportemental consultatif** (`standard ↔ deep`, sans seuil `< 80` fichiers ni chute `flash_lite`, introduits par [`2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md`](2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md)). | **Prérequis obligatoire :** `metrics_signals.py` alimente la recommandation `standard ↔ deep` (sans jamais muter silencieusement ni rétrograder vers `flash_lite`). |
| `gravity-workflow/plugin/observability/caveman_protocol.py` (`117 L`) | `choose_evo_caveman(current_level, signals, clean_streak)` (L39) arbitre entre `lite` et `full` selon erreur/deny/eval et `clean_streak`. | Point d'ancrage idéal pour déclencher `full` en mode `auto` quand le contexte/coût output mesuré est élevé et le régime sain. |
| `gravity-metrics/plugin/metrics/history.py` (`to_session_record` `v0.4.3`) | Écrit des lignes JSONL avec `schema_version`, `status` (`active` vs `archived`), `archived_at`, `project`, `gravity_profile`, `execution_mode`, `bridge_children_count`, `error_rate_pct`, `cache_hit_rate_pct`, `max_context_tokens`, `cost_usd`, `cost_output_usd`, `cost_2027_usd`, `duplicate_spawns`, `rewind_calls`, `interrupted_agents`. | Contrat stable ; filtrer impérativement sur `status` (`"archived"` ou absent/vide) pour exclure les sessions `active` incomplètes. |
| `gravity-workflow/plugin/skills/gravity-workflow/references/00..09` | 10 fiches de référence existent déjà dans le plugin, vérifiées par `EXPECTED_REFERENCES` dans `validators/base.py` (L30). | Permet de désengorger `SKILL.md` immédiatement sans créer d'architecture parallèle. |
| `gravity-workflow/plugin/scripts/validators/plugin_validator.py` (L249) | Liste `local_mods = {"validators", "state_writer", "profile_engine", ...}` en dur pour le contrôle stdlib-only. | **Piège vérifié :** ajouter `"metrics_signals"` à `local_mods` dès sa création. |
| Specs liées | [`archive/2026-11-23-notes-export-onboarding-ecosysteme.md`](2026-11-23-notes-export-onboarding-ecosysteme.md) (Notes 6 & 8) ; [`2026-11-23-notes-export-init-agents-principes.md`](2026-11-23-notes-export-init-agents-principes.md) (budgets D4). | Alignement direct des plafonds d'octets (`<= 600 o` avert. / `<= 1 000 o` strict). |

---

## 3. Options & Arbitrage (décisions `/grill-me`)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **1. Boucle `metrics → workflow auto`** | **Adaptateur lecture seule isolé (`metrics_signals.py`)** sur les **5 dernières sessions du projet** : poids borné **`-5` à `+10` pts max** dans `compute_score()` (erreurs / `rewind_calls` / `duplicate_spawns` / `max_context_tokens` / `cache_hit_rate_pct`) + déclenchement **`Caveman full`** en mode `auto` si contexte/output élevé sans erreur, en préservant l'hystérésis `±1 palier`. | Mode consultatif seul dans `status` ; bascule autoritaire vers `low`/`caveman ultra` sur un seuil USD rigide (trop brutal et dépendant du modèle/tarif). |
| **2. Cure tokens `SKILL.md` & `rules`** | **Double cure progressive sans style télégraphique :** `gravity-workflow/SKILL.md` `<= 6 Ko`, `caveman/SKILL.md` `<= 3 Ko`, `gravity-bridge/SKILL.md` `<= 3,5 Ko`, sortie texte compacte par défaut dans `gravity/SKILL.md` (Note 6), et les 4 `plugin/rules/AGENTS.md` compactés sous la cible **`<= 600 o` (`<= 2 000 o` cumulés, strict `<= 1 000 o` D4)**. | Alléger `gravity-workflow/SKILL.md` seul ; compression télégraphique (risque d'ambiguïté sur les règles fail-closed). |

---

## 4. Architecture retenue

### 4.1 Adaptateur lecture seule `gravity-workflow/plugin/observability/metrics_signals.py`

Nouveau module 100 % stdlib (zéro dépendance ni import depuis `gravity-metrics`) :

1. **Résolution du fichier `history.jsonl` :**
   - `$GRAVITY_METRICS_HOME/data/history.jsonl` si défini et non vide,
   - sinon `$GRAVITY_HOME/metrics/data/history.jsonl`,
   - sinon `~/.gemini/gravity/metrics/data/history.jsonl`.
   - *(Possibilité d'injecter un chemin explicite en paramètre pour les tests unitaires.)*
2. **Lecture bornée et tolérante :**
   - Si le fichier n'existe pas ou dépasse une borne raisonnable, lecture plafonnée des dernières lignes (`MAX_TAIL_LINES` / `MAX_SCAN_BYTES`) ; toute ligne JSON invalide ou non-dict est ignorée silencieusement.
3. **Filtrage par projet, statut (`v0.4.3`) & fenêtre :**
   - Exclure les sessions non finalisées : ne retenir que les lignes où `status` vaut `"archived"` ou est absent/vide (rétrocompatibilité `v0.2`–`v0.4.1`) — **ignorer `status == "active"`** (session `pending` encore incomplète).
   - Correspondance déterministe sur le champ `project` normalisé (insensible à la casse, correspondance sur `workspace_root.name` ou chemin résolu).
   - Sélection des **`window_size = 5` dernières sessions archivées** triées chronologiquement (`ended_at` / `archived_at` / `added_at`).
   - Seuil minimal : si `sample_count < 2`, retourne `available: False` (évite de sur-réagir à une session isolée).
4. **Payload retourné :**
   ```python
   {
       "available": True,
       "sample_count": int,
       "avg_error_rate_pct": float,
       "avg_cache_hit_rate_pct": float,
       "max_context_tokens": int,
       "recent_duplicate_spawns": int,
       "recent_rewind_calls": int,
       "recent_interrupted_agents": int,
       "recent_bridge_sessions": int,  # nb sessions avec bridge_children_count > 0
       "high_output_cost_ratio": float,  # part cost_output_usd / cost_usd
   }
   ```

### 4.2 Intégration bornée dans `profile_engine.py` & `caveman_protocol.py`

- **`collect_signals()` (`profile_engine.py`) :** appelle `collect_metrics_signals(ws_root)` dans un bloc protégé ; stocke le résultat sous `signals["metrics"]`.
- **`compute_score(signals, clean_streak)` (`profile_engine.py`) :** calcule un ajustement `metrics_delta` **borné strictement dans `[-5, +10]`** pour le score consultatif `standard ↔ deep` (jamais de chute vers `quick`/`flash_lite`) :
  - **Qualité / friction (`+5` max) :** si `avg_error_rate_pct >= 15.0` ou `recent_rewind_calls >= 3` → `+5` pts (`facteur: "metrics: erreurs/rewinds"`).
  - **Orchestration / bloat (`+5` max) :** si `recent_duplicate_spawns >= 2` ou `max_context_tokens >= 180_000` → `+5` pts (`facteur: "metrics: bloat/spawns"`).
  - **Efficacité prouvée (`-5` max) :** uniquement si `sample_count >= 3`, `avg_error_rate_pct <= 3.0`, `avg_cache_hit_rate_pct >= 75.0`, `recent_duplicate_spawns == 0`, `recent_rewind_calls == 0` et aucune alerte courante → `-5` pts (`facteur: "metrics: cache/stabilité"`).
  - *Invariant :* alimente `suggested_profile` (`standard` | `deep`) sous `$GRAVITY_HOME/workflow/workspaces/<hash>/` sans mutation silencieuse.
- **`choose_evo_caveman(current_level, signals, clean_streak)` (`caveman_protocol.py`) :**
  - Conserve intacte la règle de sécurité : en cas de `session_error`, `guard_deny_recent > 0` ou `eval_pass_rate < 1.0`, retourne toujours `"lite"` (clarté prioritaire).
  - Sinon, si `metrics.get("available")` et (`max_context_tokens >= 150_000` ou `high_output_cost_ratio >= 0.35`), active `"full"` avec motif explicite (ex. `"caveman full (contexte/output élevé mesuré par metrics)"`), sans jamais activer `"ultra"` en automatique.
- **Visibilité utilisateur :** `/gravity-workflow status` affiche 1 ligne synthétique quand `metrics.available` est `True` (ex. `Signaux Metrics (5 sess.) : cache 84 %, err 2.1 %, delta -5 pts`).

### 4.3 Cure progressive des `SKILL.md` (`references/` à la demande)

| Skill | Avant (post-Ph. 2) | Plafond cible | Ce qui reste dans `SKILL.md` | Ce qui migre dans `references/` |
|---|---|---|---|---|
| `gravity-workflow` | `15 323 o` (`140 L`) | **`<= 6 000 o`** | Contraintes absolues, grammaire 3 axes compacte, commandes CLI `profile_engine.py`, micro-carte 3 lignes, table de routage vers `references/00..09`. | Tableaux détaillés modèles/paliers, exemples étendus, blocs `status`/`evals` détaillés (vers `05-workflows-and-routing.md`, `07-eval-suite.md`, etc.). |
| `caveman` | `6 317 o` (`81 L`) | **`<= 3 000 o`** | Grammaire d'invocation, CLI `profile_engine.py`, invariants absolus (jamais modifier code/diffs/erreurs/prompts), règles ROI sous-agents + `/caveman commit`/`compress`. | Tableaux d'exemples FR/EN détaillés et comparatifs verbeux (vers `skills/caveman/references/style-examples.md`). |
| `gravity-bridge` | `6 892 o` (`58 L`) | **`<= 3 500 o`** | Règles strictes (activation explicite uniquement, validation humaine `dispatch=true`, interdiction sous-dispatch `depth >= 1`, `notify_caller` y compris sur `close=false`) + table 1 ligne par outil MCP. | Exemples détaillés de payloads JSON et scénarios étendus `send/take/reply` (vers `skills/gravity-bridge/references/examples.md`). |
| `gravity-architect` | `6 162 o` (`70 L`) | **`<= 5 800 o`** | Toutes sous-commandes (`init..audit`, `--max-stdout-bytes`, `--max-changelog-lines`), posture lecture seule et protection `<!-- AUTO -->`. | Compression éditoriale ~400 o de formulations redondantes (passage sous plafond D4 `<= 6 000 o`). |
| `gravity` *(Note 6)* | `2 001 o` (`25 L`) | **`<= 1 800 o`** | Remplacer `--json` par la sortie texte compacte (`init_env.py --status`, `init_env.py`, `init_env.py --check`, `~900 o` au lieu de `~6,5 Ko`) sur `/gravity`, `/gravity init`, `/gravity doctor`. | `--json` complet conservé uniquement pour `/gravity modules` et les appels scriptés. |

### 4.4 Compaction des 4 `plugin/rules/AGENTS.md` (cible `<= 600 o`, strict `<= 1 000 o`, D4)

Chaque règle reste en **prose française claire sans frontmatter YAML**, tout en supprimant les redondances d'explications couvertes par les `SKILL.md` :

| Règle globale | Actuel (post-Ph. 2) | Cible | Invariants obligatoirement conservés |
|---|---|---|---|
| `gravity/plugin/rules/AGENTS.md` | `963 o` | **`<= 520 o`** | Distinction `gravity` (`/gravity`) vs `gravity-workflow` (`/gravity-workflow`, `/caveman`) ; exécution non-interactive `scripts/init_env.py` (`--status`, `--check`, `--migration-plan`, `--json`) ; stockage sous `$GRAVITY_HOME` (0 fichier workspace) ; legacy en lecture seule stricte. |
| `gravity-metrics/plugin/rules/AGENTS.md` | `1 115 o` | **`<= 520 o`** | Capture `PreInvocation` sur `/gravity-metrics` + `open_metrics_dashboard` (jamais `/metrics`) ; `SessionStart` + auto-archivage `/gravity-architect archive` ; analyse sur `$GRAVITY_METRICS_HOME/METRICS.md` ou `scripts/cli.py` non-interactif (`add <UUID>` / `--latest`, `archive`, `pending`, `list`, `inspect`, `remove`) ; stockage centralisé. |
| `gravity-architect/plugin/rules/AGENTS.md` | `889 o` | **`<= 520 o`** | Périmètre `/gravity-architect` (atelier Hot/Cold, `audits/code/` strictement séparé d'`audits/agents/`, lecture seule hors atelier) ; posture stricte uniquement dans un atelier initialisé ; scripts exécutés depuis le plugin installé (`sync_tracking.py`, `init_workspace.py`). |
| `gravity-bridge/plugin/rules/AGENTS.md` | `649 o` | **`<= 420 o`** | Invocation stricte uniquement sur `/gravity-bridge` (0 appel MCP proactif hors commande) ; feu vert humain explicite avant `dispatch=true` / `dispatch_thread` ; zéro sous-dispatch en `depth >= 1` (`dispatch=false`). |
| **Total permanent à chaque tour** | **`3 616 o`** | **`<= 1 980 o`** | **Économie >= 45 % sur chaque tour de toutes les conversations Antigravity.** |

- Mettre à jour `gravity/docs/repo-standard.md` (D4) : cible éditoriale `<= 600 o` (avertissement) / plafond strict bloquant `<= 1 000 o` pour `plugin/rules/AGENTS.md`, et `<= 6 000 o` pour un `SKILL.md` routeur ; appliquer ces contrôles dans les `validate.py --strict` concernés.

### 4.5 Plan de tests `unittest` (100 % isolé dans `TemporaryDirectory`)

1. `gravity-workflow/tests/test_metrics_signals.py` :
   - `history.jsonl` absent, vide, lignes JSON malformées, fichier volumineux tronqué aux dernières lignes.
   - Filtrage strict par projet courant + exclusion de `status == "active"` + seuil `< 2` sessions archivées → `available: False`.
   - Calcul de `metrics_delta` borné (`-5` min, `+10` max) et conservation de l'hystérésis `±5 pts` / `±1 palier` de `choose_next_level()`.
   - `choose_evo_caveman()` : erreur/deny/eval fail prime sur `max_context_tokens >= 150_000` (`lite` gagne) ; contexte élevé sain → `full`.
2. Tests validateurs (`validate.py --strict`) dans les dépôts impactés :
   - Vérification de l'absence d'import hors stdlib (avec `metrics_signals` dans `local_mods`), de la présence des nouveaux `references/*.md` créés et des nouveaux plafonds d'octets (`SKILL.md`, `plugin/rules/AGENTS.md` cible `<= 600 o` / strict `<= 1 000 o`).

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/`](../../tracking/projects/) (post Phases 1–2 sur `dev`) :

- **`gravity-workflow` :** ajout de `plugin/observability/metrics_signals.py`, évolution bornée de `profile_engine.py`, `caveman_protocol.py` et `statusline.py`, ajout de `"metrics_signals"` dans `validators/plugin_validator.py` (`local_mods`), allègement de `SKILL.md` (`<= 6 000 o`) et `caveman/SKILL.md` (`<= 3 000 o`) vers `references/`, mise à jour `docs/modes-and-routing.md`, `docs/observability.md`, `CHANGELOG.md`. Zéro `Module XX`, zéro dépendance tierce.
- **`gravity-bridge` :** allègement de `SKILL.md` (`6 892 o` → `<= 3 500 o`) vers `references/examples.md`, compaction de `plugin/rules/AGENTS.md` (`<= 420 o`) + `AGENTS.md` racine (`<= 1 650 o`), contrôles D4 dans `validate.py`, correctif UX callback intermédiaire sur réponse cible `close=false` liée à un job outbound actif (`completed_job_ids`, sans poser `callback_dispatched_at`), + `CHANGELOG.md`. Règles de sécurité `dispatch=true`, `depth >= 1` et `notify_caller` intégralement préservées.
- **`gravity`, `gravity-metrics`, `gravity-architect` :** compaction `plugin/rules/AGENTS.md` (`<= 520 o` chacun, promotion D4 `> 600 o` en `report.warn` dans `validate.py --strict`), bascule `gravity/SKILL.md` vers sortie texte compacte (Note 6), allègement `gravity-architect/SKILL.md` (`6 162 o` → `<= 5 800 o`), compaction `gravity-metrics/AGENTS.md` (`<= 1 650 o`), mise à jour `gravity/docs/repo-standard.md` (`SKILL.md <= 6 000 o`), contrôles `validate.py --strict` + `CHANGELOG.md`.
- **Invariants respectés :** zéro import inter-plugins au runtime (couplage uniquement par fichier JSONL sous `$GRAVITY_HOME/metrics/`), 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict, zéro écriture dans les workspaces cibles par `metrics_signals.py`, branche `dev`.

---

## 6. Découpage en lots & handoffs (`handoffs/`)

> **Séquencement :** Phase **3/6** — 5 handoffs parallèles (1 par dépôt produit).

1. [`gravity-workflow-tokens-signals.md`](../../../handoffs/archive/2026-11-23-gravity-workflow-tokens-signals.md) — Câblage `metrics_signals.py` + cure `SKILL.md` & `caveman/SKILL.md`.
2. [`gravity-bridge-tokens-callbacks.md`](../../handoffs/archive/2026-11-23-gravity-bridge-tokens-callbacks.md) — Cure `SKILL.md` / `rules` / `AGENTS.md` + D4 + callback `close=false`.
3. [`gravity-core-tokens-d4.md`](../../handoffs/archive/2026-11-23-gravity-core-tokens-d4.md) — Note 6 (`SKILL.md`), `rules <= 520 o`, `repo-standard.md` (`SKILL <= 6 Ko`), `validate.py` D4 (`warn`).
4. [`gravity-metrics-rules-d4.md`](../../handoffs/archive/2026-11-23-gravity-metrics-rules-d4.md) — `rules <= 520 o`, `AGENTS.md <= 1 650 o`, `validate.py` D4 & tests.
5. [`gravity-architect-rules-d4.md`](../../handoffs/archive/2026-11-23-gravity-architect-rules-d4.md) — `rules <= 520 o`, `SKILL.md <= 5 800 o`, `validate.py` D4 (`warn`).

---

## 7. État de re-vérification (`2026-11-23`)

- [x] Schéma `history.jsonl` vérifié dans `gravity-metrics@0.5.0` (`status`, `schema_version`, `bridge_children_count`, `execution_mode`, `max_context_tokens`, `cost_output_usd`).
- [x] `profile_engine.py` et `caveman_protocol.py` vérifiés : ne consomment encore aucun signal `history.jsonl`.
- [x] Tailles courantes vérifiées post-Phases 1–2 : `plugin/rules/AGENTS.md` = `3 616 o` (`metrics` `1 115 o`, `gravity` `963 o`, `architect` `889 o`, `bridge` `649 o`) ; `gravity-workflow/SKILL.md` = `15 323 o`, `caveman/SKILL.md` = `6 317 o`, `gravity-bridge/SKILL.md` = `6 892 o`, `gravity-architect/SKILL.md` = `6 162 o`, `gravity/SKILL.md` = `2 001 o`.
- [x] `EXPECTED_REFERENCES` et `local_mods` identifiés dans `gravity-workflow/plugin/scripts/validators/`.
- [x] Spec passée en `validated`, 5 handoffs créés et dispatchés en parallèle via Gravity Bridge en Phase 3.
