# Handoff — `gravity-workflow` : Signaux metrics & cure SKILL.md

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-optimisation-tokens-metrics-workflow.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
`plugin/config/module.json` déclare `signals.consumes: ["session-metrics"]`, mais aucun code Python de `gravity-workflow` ne lit encore `$GRAVITY_HOME/metrics/data/history.jsonl` pour guider l'adaptativité consultative (`standard ↔ deep` et `caveman`). Parallèlement, [`plugin/skills/gravity-workflow/SKILL.md`](plugin/skills/gravity-workflow/SKILL.md) (`15 323 o`) et [`plugin/skills/caveman/SKILL.md`](plugin/skills/caveman/SKILL.md) (`6 317 o`) chargent trop de tableaux et d'exemples d'un seul bloc à l'activation au lieu d'utiliser `references/` à la demande.

L'objectif est de câbler en lecture seule l'adaptateur `metrics_signals.py` dans `profile_engine.py` et `caveman_protocol.py` (dégradation 100 % fail-safe) et d'alléger les 2 `SKILL.md` sans perte fonctionnelle, avec contrôle des plafonds dans `plugin_validator.py`.

## Décisions figées
1. **Nouvel adaptateur 100 % stdlib `plugin/observability/metrics_signals.py` (zéro import de `gravity-metrics`, zéro écriture disque) :**
   - Résolution `history.jsonl` : `$GRAVITY_METRICS_HOME/data/history.jsonl` > `$GRAVITY_HOME/metrics/data/history.jsonl` > `~/.gemini/gravity/metrics/data/history.jsonl` (+ paramètre optionnel `history_path: Optional[Path] = None` pour les tests unitaires).
   - Lecture bornée des dernières lignes (`MAX_SCAN_BYTES` / `MAX_TAIL_LINES`), lignes JSON malformées ou non-dict ignorées silencieusement, 100 % fail-safe (`{"available": False, "sample_count": 0}` si absent ou illisible).
   - **Filtrage strict `v0.4.3+` :** exclure impérativement `status == "active"` (garder `"archived"` ou absent/vide pour rétrocompatibilité), correspondance projet insensible à la casse sur `workspace_root.name` ou chemin résolu, sélection des `window_size = 5` dernières sessions archivées triées chronologiquement (`ended_at` / `archived_at` / `added_at`). Si `sample_count < 2`, retourner `{"available": False, "sample_count": sample_count}`.
   - Payload `available: True` : `sample_count`, `avg_error_rate_pct`, `avg_cache_hit_rate_pct`, `max_context_tokens`, `recent_duplicate_spawns`, `recent_rewind_calls`, `recent_interrupted_agents`, `recent_bridge_sessions` (`bridge_children_count > 0`), `high_output_cost_ratio` (`cost_output_usd / cost_usd` borné `[0.0, 1.0]` si `cost_usd > 0`, sinon `0.0`).
2. **Intégration bornée (`plugin/observability/profile_engine.py`, `caveman_protocol.py`, `statusline.py`) :**
   - `collect_signals()` (`profile_engine.py`) : appeler `collect_metrics_signals(ws_root)` dans un `try/except` fail-safe et stocker le résultat sous `signals["metrics"]`.
   - `compute_score(signals, clean_streak)` (`profile_engine.py`) : calculer un `metrics_delta` **strictement borné dans `[-5, +10]`** pour la suggestion consultative `standard ↔ deep` (jamais de mutation silencieuse ni de chute vers `quick`/`flash_lite`) :
     - Qualité/friction (`+5` max) : `avg_error_rate_pct >= 15.0` ou `recent_rewind_calls >= 3` → `+5` (`"metrics: erreurs/rewinds"`).
     - Bloat/spawns (`+5` max) : `recent_duplicate_spawns >= 2` ou `max_context_tokens >= 180_000` → `+5` (`"metrics: bloat/spawns"`).
     - Stabilité prouvée (`-5` max) : uniquement si `not has_friction`, `sample_count >= 3`, `avg_error_rate_pct <= 3.0`, `avg_cache_hit_rate_pct >= 75.0`, `recent_duplicate_spawns == 0`, `recent_rewind_calls == 0` → `-5` (`"metrics: cache/stabilité"`).
   - `choose_evo_caveman(current_level, signals, clean_streak)` (`caveman_protocol.py`) : conserver la priorité absolue à `"lite"` si `session_error`, `guard_deny_recent > 0` ou `eval_pass_rate < 1.0` ; sinon, si `metrics.get("available")` et (`max_context_tokens >= 150_000` ou `high_output_cost_ratio >= 0.35`), retourner `("full", "caveman full (contexte/output élevé mesuré par metrics)")` — jamais `"ultra"` automatiquement.
   - Visibilité statut : `/gravity-workflow status` (`format_status` / `statusline.py`) affiche 1 ligne synthétique lorsque `signals.metrics.available` est `True` (ex. `Signaux Metrics (5 sess.) : cache 84 %, err 2.1 %, delta -5 pts`).
3. **Cure progressive `SKILL.md` (`references/` à la demande) :**
   - `plugin/skills/gravity-workflow/SKILL.md` (`15 323 o` → **`<= 6 000 o`**) : conserver contraintes absolues, grammaire 3 axes compacte, commandes CLI `profile_engine.py`, micro-carte 3 lignes et table de routage vers `references/00..09` ; déplacer les tableaux/exemples détaillés vers les fiches existantes de `plugin/skills/gravity-workflow/references/` (`05-workflows-and-routing.md`, `07-eval-suite.md`, etc.).
   - `plugin/skills/caveman/SKILL.md` (`6 317 o` → **`<= 3 000 o`**) : conserver grammaire, CLI, invariants absolus (ne jamais modifier code/diffs/erreurs/prompts), règles ROI sous-agents + `/caveman commit`/`compress` ; déplacer les exemples détaillés FR/EN vers `plugin/skills/caveman/references/style-examples.md`.
4. **Validateur (`plugin/scripts/validators/plugin_validator.py`) :**
   - Ajouter `"metrics_signals"` à `local_mods` (pour le contrôle stdlib-only).
   - Contrôler les nouveaux plafonds `SKILL.md` (UTF-8 sans BOM, LF) : `gravity-workflow/SKILL.md <= 6 000 o`, `caveman/SKILL.md <= 3 000 o`, et l'existence de `skills/caveman/references/style-examples.md` (sans jargon `Module XX`).
   - Vérifier `EXPECTED_REFERENCES` dans `validators/base.py` si nécessaire.
5. **Tests & documentation :**
   - Ajouter des tests unitaires isolés (`tests/test_metrics_signals.py` + compléments dans `plugin/scripts/test_unit.py`) : `history.jsonl` absent/vide/malformé/volumineux, filtrage projet + exclusion `status == "active"`, seuil `< 2` sessions, bornes `-5..+10` de `compute_score()`, priorité sécurité vs `full` dans `choose_evo_caveman()`, contrôle des plafonds `SKILL.md` dans `validate.py`.
   - Mettre à jour `docs/modes-and-routing.md`, `docs/observability.md`, `docs/README.md` (si utile) et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `plugin/observability/metrics_signals.py`, `plugin/observability/{profile_engine,caveman_protocol,statusline}.py`, `plugin/skills/gravity-workflow/{SKILL.md,references/*}`, `plugin/skills/caveman/{SKILL.md,references/style-examples.md}`, `plugin/scripts/validators/{plugin_validator,base}.py`, `plugin/scripts/test_unit.py`, `tests/test_metrics_signals.py`, `docs/`, `CHANGELOG.md`.
- **Exclu :** `plugin/plugin.json` (pas de bump), `plugin/hooks/safety_policy.py`, `plugin/hooks.json`, `sidecar.json`, `install.py` / `uninstall.py`, création de `plugin/rules/AGENTS.md`.

## Fichiers probables
- `plugin/observability/metrics_signals.py` — *nouveau module stdlib lecture seule sur `history.jsonl`*
- `plugin/observability/{profile_engine,caveman_protocol,statusline}.py` — *intégration bornée `[-5, +10]`, `choose_evo_caveman`, affichage statut*
- `plugin/skills/gravity-workflow/SKILL.md` & `references/*` — *allègement `<= 6 000 o`*
- `plugin/skills/caveman/SKILL.md` & `references/style-examples.md` — *allègement `<= 3 000 o`*
- `plugin/scripts/validators/plugin_validator.py` — *`"metrics_signals"` dans `local_mods`, plafonds `SKILL.md` & référence caveman*
- `tests/test_metrics_signals.py`, `plugin/scripts/test_unit.py`, `docs/*`, `CHANGELOG.md`

## Invariants à respecter
- Branche `dev` obligatoire (jamais sur `main`), aucun commit/push/tag par sous-agents ou workers `swarm`.
- 100 % stdlib Python 3 (`plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/`), UTF-8 sans BOM, LF.
- Zéro import Python vers `gravity-metrics` ; zéro écriture dans les workspaces cibles par `metrics_signals.py`.
- Préserver `hooks.json`/`sidecar.json` (`"python3"`), préserver `gravity` Core, zéro `Module XX` dans `plugin/skills/` et `docs/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `metrics_signals.py` lit `history.jsonl` archivé en RO sans dépendance et applique un delta strict `[-5, +10]` + `caveman full` sain.
- [ ] `gravity-workflow/SKILL.md <= 6 000 o` et `caveman/SKILL.md <= 3 000 o` en UTF-8 sans BOM + LF.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas committer/pousser/taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) :** fichiers créés/modifiés, état Git sur `dev`, résultats exacts des 5 vérifications obligatoires et entrée `CHANGELOG.md` proposée.
