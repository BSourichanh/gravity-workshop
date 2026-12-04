# Efficacité Token, Indicateur Autocompact, Correctifs P0 Dashboard & Allègement Hooks

- **Spec ID :** `SPEC-UX-11`
- **Date :** 2026-12-03
- **Statut :** `done` *(implémentée sur `dev`, audit strict `--check-installed` PASS)*
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-workflow` | `gravity-architect`
- **Tasks :** [`2026-12-03-w1-gravity-token-efficiency-ssot.md`](../tasks/2026-12-03-w1-gravity-token-efficiency-ssot.md) · [`2026-12-03-w2-gravity-live-fixes.md`](../tasks/2026-12-03-w2-gravity-live-fixes.md) · [`2026-12-03-w2-metrics-token-efficiency-engine.md`](../tasks/2026-12-03-w2-metrics-token-efficiency-engine.md) · [`2026-12-03-w2-workflow-guard-perf-and-hygiene.md`](../tasks/2026-12-03-w2-workflow-guard-perf-and-hygiene.md) · [`2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md`](../tasks/2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md) · [`2026-12-03-w3-metrics-provider-cache-and-cli.md`](../tasks/2026-12-03-w3-metrics-provider-cache-and-cli.md) · [`2026-12-03-w3-gravity-dashboard-ui-efficiency.md`](../tasks/2026-12-03-w3-gravity-dashboard-ui-efficiency.md)

---

## 1. Problème & Critères de succès

L'audit de la conversation réelle `70d058e2-517a-4026-b117-b53fc6dca44e` (`Moonscape-workshop`, 7 931 lignes JSONL, 2 359 appels LLM racine + 20 sous-agents, `614,0 M` tokens traités) révèle une dégradation majeure de l'**efficacité token** *(zéro métrique budgétaire USD)* et `4` défauts fonctionnels / de latence dans le Dashboard et les hooks Gravity :

1. **Pression contexte & compactions subies non mesurées en direct :** `51,4 %` des tours racine (`1 212 / 2 359`) s'exécutent à `>= 250k` tokens (moyenne `259k`, pic `548k`), provoquant **`14` autocompacts** (`0` `/compact` manuel). L'alerte `last_context_tokens >= 250k` du Dashboard retombe à `67k` juste après une compaction et masque la dérive.
2. **Gaspillage de tokens hors travail productif :** sur `62,0 M` nouveaux tokens (`in + out`), **`29,2 %`** (`18,1 M`) partent en tours purement meta (`enter/exit_plan_mode`, `manage_task`, `schedule`, `update_*` seuls), **`86,8 %`** des `58,9 M` d'input non-caché viennent de cassures de cache (`385` bascules modèle `Neon ↔ Hydrogen` + `107` spikes `> 30k` dont `28` expirations TTL après `schedule` `>= 4 min`), `178` `.png` sont lus en racine, et la racine porte `97 %` du volume (`614 M` vs `19 M` sur 20 sous-agents).
3. **Bugs P0 du Dashboard Live & Metrics :**
   - `live_phases.py` (`_extract_bridge_send_targets`) ne comptabilise que **`17` envois Diaulos sur `69` réels** (`-75 %`) à cause des enveloppes JSON doublement quotées (`"\"...\""`) et des heredocs `MSG=$(cat <<'EOF'...)`, marquant à tort `3` pairs en `Réponse attendue`.
   - `live_provider.py` classe `selected_session.workspace_kind` en `"code"` pour `Moonscape-workshop` et `gravity-workshop` (au lieu d'`"atelier"`), et affiche un doublon `70d058e2` (capture active + tranche archivée).
   - `live_phases.py` (`build_continuous_phases`) laisse en mode `continuous` une phase active (`conception`) suivie de phases `done` (`planification`/`production`/`validation`), ce qui est incohérent.
   - `gravity-metrics` (`dashboard_provider.py:351`) soustrait `archived_cids` de `active_captures`, rendant la capture active `70d058e2` invisible (`active_count: 0`, `diaulos_sessions_count: 0`), et `cli.py inspect <cid>` renvoie la tranche archivée partielle (`382` steps) au lieu de la capture active (`7 946` steps). `get_metrics_state()` prend `~1,50 s` sans cache incrémental sur `history.jsonl`.
4. **Friction & latence des hooks :** `pre_tool_guard.py` s'exécute à `~79 ms/appel` sur `3 577` appels (`~4 min 44 s` cumulées), bloque `env | grep -E '^(DISPLAY|WAYLAND_DISPLAY|XDG_RUNTIME_DIR)='` (`L5323`) sans proposer d'alternative sûre, et `pre_invocation_architect.py` injecte le rappel `Cycle Atelier` même dans une session `continuous`.

### Critères d'acceptation (`AC-1` à `AC-6`)
- **`AC-1` (Autocompact vs Manuel déterministe) :** tout `CHECKPOINT` précédé dans les `1–2` steps précédents par un `USER_INPUT` contenant `/compact` (avec au plus `1` `SYSTEM_MESSAGE` intermédiaire) incrémente `manual_compact_count` ; tout autre `CHECKPOINT` incrémente `auto_compact_count` (`compaction_count = auto + manual`). Exposé en Live, Collector, History, Slide-Over et CLI `--json`.
- **`AC-2` (KPIs Efficacité Token, 100 % au premier plan) :** le noyau partagé calcule `productive_new_tokens`, `meta_new_tokens`, `text_only_new_tokens`, `efficiency_pct`, `mutation_count`, `new_tokens_per_mutation`, `model_switch_count`, `model_switch_uncached_tokens`, `cache_spike_count` (`input_tokens > 30_000` hors compaction), `cache_spike_uncached_tokens`, `turns_over_250k_count`, `turns_over_250k_pct`, `avg_context_tokens`, `context_series` (`<= 24` points), `error_breakdown` (`api_503`, `hook_denial`, `tool_error`), `image_reads_root_count` et `root_token_share_pct`. **Toutes les vues principales** (**Live**, **Métriques**, **Comparateur**) mettent en avant **100 % Efficacité Token** : valeur principale = **Rendement productif (`%` nouveaux tokens hors plomberie)**, sous-ligne = **`Tok/mut.` · `Bascules & Spikes > 30k`**. Les champs USD restent dans le JSON backend pour rétrocompatibilité/tests et sont relégués dans un bloc replié (`<details>`) du Slide-Over (`0` USD en Live, cartes session et comparateur).
- **`AC-3` (Fixes P0 Live & Diaulos) :** `_extract_bridge_send_targets` extrait `69/69` des envois réels sur `70d058e2` (incluant chaînes JSON doublement quotées et heredocs) ; `selected_session.workspace_kind` reflète le workspace racine (`atelier` pour `*-workshop`) ; le sélecteur **Live** est strictement dédupliqué sur la capture active par `conversation_id` (seule la session active apparaît dans le sélecteur Live ; les tranches archivées restent consultables dans Historique/Métriques) ; en `session_mode == "continuous"`, aucune phase ne porte de statut séquentiel `done/pending` trompeur.
- **`AC-4` (Cohérence & Perf Metrics) :** `_derive_pending_states_ro` ne masque plus `active_captures` par `archived_cids` ; `get_metrics_view` expose un bandeau **« Sessions actives »** séparé en haut de l'onglet Métriques (`0` double comptage avec les KPIs archivés) et met en cache `history.jsonl` par `(st_ino, st_mtime_ns, st_size)` ; `cli.py inspect <cid>` cible en priorité la capture active (ou à défaut le record archivé le plus récent).
- **`AC-5` (UI Dashboard & Budget HTML) :** la vue Live affiche `Autocompacts : N` (badge `warn >= 1`, `error >= 3`) + `/compact : M` (neutre/info), la sparkline `context_series`, le `% >= 250k`, la tuile `Efficacité Token` (`Rendement productif %` + `Tok/mut.` · `Bascules & Spikes > 30k`) et le détail erreurs `503 / hooks / outils` ; l'onglet Métriques / Slide-Over / Comparateur expose `Autocompacts` et `Efficacité Token` au premier plan (USD uniquement dans `<details>` du Slide-Over). `render_dashboard_html() <= 145 000 B`.
- **`AC-6` (Hooks, Prévention Contexte & Skills) :** `pre_tool_guard.py` / `safety_policy.py` chargent les parseurs shell/AST en *lazy import* sur `read_file`/`edit_file`/`write_file` (`< 35 ms` médian, `0` affaiblissement secrets/hooks), gardent `env`/`os.environ` strictement bloqués et autorisent `printenv <SAFE_VAR>` sur la liste blanche stricte (`DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, `TERM`, `LANG`, `LC_ALL`, `PWD`, `OSTYPE`) avec indice `printenv DISPLAY` dans le message de refus ; `pre_invocation_architect.py` adapte son rappel en `[Gravity Architect - Mode Continu]` quand `session_mode == "continuous"` et ajoute un rappel discret `/compact` si la session active atteint `>= 250k` tokens ou `>= 1` autocompact ; les `SKILL.md` (`gravity-architect` `<= 6 000 B`, `gravity-workflow`) ajoutent les règles d'hygiène contexte (déléguer code/tests/images `.png` vers `/swarm`/sous-agents, batcher Diaulos par jalon, éviter `schedule` `240–300 s`).

---

## 2. Capacités existantes vérifiées

- **Socle partagé `SPI-4` (`DEC-ARCH-01`) :** `../gravity/shared/gravity_shared/` projeté en RO vers `*/plugin/_shared/` avec vérification SHA-256 via `sync_shared.py --check`. Contient déjà `transcript_reader.py` (`433 L`), `diaulos_reader.py` (`344 L`), `hook_runtime.py`.
- **Dashboard Live & UI (`../gravity/plugin/`) :**
  - `dashboard/providers/live_provider.py` (`759 L`), `live_phases.py` (`629 L`), `live_sessions.py` (`451 L`), `live_progress.py` (`789 L`).
  - `mcp/ui/charts_js.py` (`229 L`) : `renderMetricKpiCard` supporte déjà `opts.series` (sparkline SVG).
  - `mcp/ui/live_views_js.py` (`357 L`), `metrics_views_js.py` (`489 L`), `widget_html.py` (`692 L`, bundle actuel `142 979 B <= 145 000 B` avec test strict dans `tests/test_ui_live_and_charts.py`).
- **Metrics (`../gravity-metrics/plugin/`) :** `technical_signals.py` (`192 L`), `transcript_index.py` (`779 L`), `history.py` (`495 L`), `collector.py` (`605 L`), `scripts/dashboard_provider.py` (`795 L` — à la limite `800 L`), `scripts/cli.py` (`730 L`).
- **Hooks (`../gravity-workflow/plugin/` & `../gravity-architect/plugin/`) :** `pre_tool_guard.py` (`112 L`) + `hooks/policy/*`, `pre_invocation_architect.py` (`153 L`).
- **Veille Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) :** `App v2.36.0` / `CLI v1.5.16` gèrent les seuils d'auto-compaction et `update_steps` ; les garde-fous RO et MCP Apps restent souverains.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Noyau domaine SSOT `gravity_shared/token_efficiency.py` (`SPI-4`) + fixes P0 ciblés + lazy hooks** | Zéro duplication Live/Metrics (DRY) ; respecte la limite `< 800 L` sur `live_provider.py` (`759 L`) et `transcript_index.py` (`779 L`) ; 100 % stdlib testable sans mocks I/O | Nécessite une Vague 1 SSOT + `sync_shared.py --apply` avant la Vague 2 | **Retenue** |
| **B — Dupliquer les compteurs dans `live_provider.py` et `technical_signals.py`** | Pas de nouveau fichier `_shared/` | Dépasse `800 L` dans `live_provider.py`, dérive garantie entre Live et Metrics, viole DRY & `DEC-ARCH-01` | Rejetée |
| **C — Autoriser `env \| grep ...` globalement dans `pre_tool_guard.py`** | Débloque le pattern `env \| grep` tel quel | Contradiction directe avec `01-safety-boundaries.md` (`env` complet dans le pipe peut fuiter des secrets si le regex évolue) | Rejetée |

---

## 4. Architecture retenue

### 4.1 Noyau domaine pur (`../gravity/shared/gravity_shared/token_efficiency.py`, `SPI-4`, 0 I/O)
- Contrat public stdlib Python 3.10+ consommé à l'identique par `gravity` (Live) et `gravity-metrics` (Collector / TranscriptIndex) :
  - `new_efficiency_acc() -> dict[str, Any]`
  - `update_efficiency_acc(acc: dict[str, Any], obj: dict[str, Any]) -> None`
  - `finalize_efficiency(acc: dict[str, Any], *, root_useful_tokens: Optional[int] = None, total_useful_tokens: Optional[int] = None) -> dict[str, Any]`
- **Règles métier pures :**
  - **Compaction (`AC-1`) :** file bornée des `2` derniers types/prompts (`recent_steps`) ; sur `type == "CHECKPOINT"`, si un `USER_INPUT` contenant `/compact` (mot-clé slash hors texte système) figure dans les `2` steps précédents avec au plus `1` `SYSTEM_MESSAGE` entre eux → `manual_compact_count += 1`, sinon `auto_compact_count += 1`. `compaction_count = auto_compact_count + manual_compact_count`.
  - **Ventilation nouveaux tokens & mutations (`AC-2`) :** sur `PLANNER_RESPONSE`, `new_tok = (input_tokens or 0) + (output_tokens or 0)`. Classement :
    - `tool_calls` vide → `text_only_new_tokens` ;
    - tous les `tool_calls` dans `{"exit_plan_mode", "enter_plan_mode", "manage_task", "schedule", "update_steps", "update_focus"}` → `meta_new_tokens` ;
    - sinon → `productive_new_tokens`.
    - `mutation_count` incrémenté pour chaque tool call dans `{"edit_file", "write_file", "replace_file_content", "multi_replace_file_content", "write_to_file"}`.
    - `image_reads_root_count` incrémenté si `read_file`/`view_file` cible `.png/.jpg/.jpeg/.webp`.
  - **Santé cache & contexte :**
    - Sur bascule `model != prev_model` → `model_switch_count += 1`, `model_switch_uncached_tokens += input_tokens`.
    - Sinon si `(input_tokens or 0) > 30_000` hors step suivant immédiat un `CHECKPOINT` → `cache_spike_count += 1`, `cache_spike_uncached_tokens += input_tokens`.
    - `ctx = (input_tokens or 0) + (cache_read_tokens or 0)` : suivi `turns_over_250k_count`, moyenne `avg_context_tokens`, et échantillonnage déterministe `context_series` (`<= 24` points entiers).
  - **Ventilation erreurs :** `ERROR_MESSAGE` contenant `503` / `UNAVAILABLE` / `429` → `api_503` ; `status == "ERROR"` contenant `pre-tool hook` / `denied by` → `hook_denial` ; autres `status == "ERROR"` ou shell exit non nul → `tool_error`.

### 4.2 Correctifs P0 Backend (`gravity` & `gravity-metrics`)
- **`gravity` (`live_phases.py` & `live_provider.py`) :**
  - `_extract_bridge_send_targets` (`live_phases.py`) : si `cmd_raw` est doublement quoté JSON (`"^\"...\"$"`), tenter `json.loads` de dé-enveloppement avant `shlex` ; compléter par une extraction regex tolérante sur `bridge\.py\s+(?:--?\S+\s+)*send\s+["']?([^\s"';&|]+)` lorsque `shlex` échoue sur un heredoc/sous-shell.
  - `live_provider.py` : `selected_session.workspace_kind` calculé depuis `root_ws` / `meta_cwd` (`atelier` si `*-workshop` ou marqueurs `projects.json`/`specs/`), distinct de `ag.workspace_kind` par agent.
  - `live_provider.py` (`sessions_list`) : déduplication stricte par `conversation_id` — seule la capture active apparaît dans le sélecteur Live (les tranches archivées restent consultables dans Historique/Métriques).
  - `build_continuous_phases` (`live_phases.py`) : en `session_mode == "continuous"`, utiliser le statut neutre `"active"` / `"idle"` sur les activités cumulées (aucun statut séquentiel `"done"` trompeur).
- **`gravity-metrics` (`collector.py`, `technical_signals.py`, `history.py`, `dashboard_provider.py`, `cli.py`) :**
  - Extraire la logique de cache/résolution de `dashboard_provider.py` (`795 L`) vers un module dédié `metrics/provider_cache.py` (`< 300 L`) pour respecter `< 800 L` et ajouter le cache incrémental `(st_ino, st_mtime_ns, st_size)` sur `history.jsonl`.
  - Dans `_derive_pending_states_ro` : distinguer `active_captures` des `archived_cids` sans supprimer une capture active réouverte sous prétexte que son `conversation_id` a déjà un slice archivé dans `history.jsonl` ; exposer un bandeau **« Sessions actives »** séparé en haut de `get_metrics_view()` sans les additionner aux KPIs archivés.
  - Dans `cli.py` (`_resolve_target_record` / `inspect`) : quand un `conversation_id` correspond à la fois à une capture active et à une archive, inspecter la capture active par défaut (via `collect_session_metrics` / `active_captures`) sauf si un `detail_slug` archivé précis est demandé.

### 4.3 UI Dashboard (`live_views_js.py`, `metrics_views_js.py`, `charts_js.py`)
- **Vue Live :**
  - Tuile `Cache & Contexte` : afficher `Autocompacts : N` (pilule `warn >= 1`, `error >= 3`) + `/compact : M` (neutre/info), `% tours >= 250k`, et sparkline `context_series` via `renderMetricKpiCard`. Conserver le bandeau d'alerte compaction si `last_context_tokens >= 250_000` **ou** `auto_compact_count >= 1`.
  - Tuile `Efficacité Token` : valeur principale = **Rendement productif (`%` nouveaux tokens hors plomberie)**, sous-ligne = **`Tok/mut.` · `Bascules & Spikes > 30k`**, accompagnée de `Racine %` et du détail erreurs `API 503 · Hooks · Outils`. Zéro mention USD.
- **Vue Métriques, Comparateur & Slide-Over :**
  - **100 % Efficacité Token au premier plan** : remplacer l'affichage USD principal des KPIs globaux, cartes session et comparateur par `Rendement productif %`, `Tok/mut.`, `Bascules & Spikes > 30k`, `Autocompacts` (`warn >= 1` / `error >= 3`) et `/compact`.
  - **Bandeau « Sessions actives »** en tête de l'onglet Métriques (distinct des KPIs archivés, zéro double comptage).
  - **USD relégué** exclusivement dans un bloc `<details>` replié en bas du Slide-Over (champs conservés dans le JSON backend pour rétrocompatibilité).
- **Contrainte stricte :** `len(render_dashboard_html().encode("utf-8")) <= 145_000` (marge augmentée par le retrait de l'USD des vues principales).

### 4.4 Hooks & Skills (`gravity-workflow` & `gravity-architect`)
- **`gravity-workflow` (`pre_tool_guard.py`, `safety_policy.py`, `policy/git_and_fs.py`, `policy/evaluator.py`, `SKILL.md`) :**
  - Fast-path & lazy-imports : pour `read_file`/`view_file`/`grep_search`/`search_files`/`list_dir`/`find_by_name`/`edit_file`/`write_file`, ne pas importer `python_ast*`, `inline_scripts` ni `js_eval` (vérification directe secrets/tamper sur le chemin uniquement) ; objectif `< 35 ms` médian par appel, `0` affaiblissement sécurité.
  - Allowlist étroite dans `_is_env_dump_segment` : autoriser `printenv <VAR1> [<VAR2>...]` uniquement si **tous** les arguments positionnels (hors options sûres `-0`/`--null`) appartiennent au `frozenset` `{"DISPLAY", "WAYLAND_DISPLAY", "XDG_RUNTIME_DIR", "TERM", "LANG", "LC_ALL", "PWD", "OSTYPE"}`. Conserver le refus strict sur `env`, `os.environ`, `printenv` sans argument et `printenv <autre>` en ajoutant dans `reason` : `(variables d'affichage autorisees via: printenv DISPLAY WAYLAND_DISPLAY XDG_RUNTIME_DIR)`.
  - `SKILL.md` (`gravity-workflow`) : ajouter les règles d'hygiène contexte (délégation code/tests/images `.png` aux workers `/swarm`/sous-agents, batching Diaulos par jalon, éviter `schedule` `240–300 s`).
- **`gravity-architect` (`pre_invocation_architect.py`, `SKILL.md`) :**
  - Lecture RO facultative de `$GRAVITY_HOME/metrics/active_captures.json` pour `conversationId`/`sessionId` du payload : si `session_mode == "continuous"`, émettre un rappel adapté `[Gravity Architect - Mode Continu]` (rappel RO worktrees + validation humaine (prod & release), sans forcer le cycle séquentiel 4 phases).
  - Détection RO rapide de la fin du transcript courant (`>= 250k` tokens ou `>= 1` autocompact) pour injecter un rappel discret invitant l'agent à suggérer `/compact` à l'utilisateur entre deux jalons (l'utilisateur déclenchant `/compact` dans Antigravity App).
  - `SKILL.md` (`gravity-architect`, `<= 6 000 B`) : rappeler la délégation code/tests/images `.png` vers `/swarm`/sous-agents et le batching Diaulos par jalon ; remplacer le jargon `Porte 6` par `human approval` (et mettre à jour `tests/test_cli_and_hooks.py`).

---

## 5. Impacts & Invariants vérifiés

- **Fiches contrôlées :** [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`gravity-workflow.md`](../tracking/projects/gravity-workflow.md), [`gravity-architect.md`](../tracking/projects/gravity-architect.md), [`IMPACT.md`](../tracking/antigravity/IMPACT.md).
- **Invariants écosystème :**
  - 100 % stdlib Python 3.10+ (`0` dépendance externe).
  - Tout module `.py < 800 L` (`dashboard_provider.py` scindé sous `600 L`).
  - `render_dashboard_html() <= 145 000 B` (marge libérée par le retrait de l'USD des cartes principales Métriques/Comparateur) ; payload MCP `<= 450 Ko`.
  - `gravity-architect/plugin/skills/gravity-architect/SKILL.md <= 6 000 B` (vérifié par `test_init_and_install.py:657`).
  - SSOT `shared/gravity_shared/` (`SPI-4`) + synchronisation SHA-256 `sync_shared.py --check`.
  - Frontière sécurité `01-safety-boundaries.md` préservée (aucun `env` global ni accès secrets autorisé).
  - UTF-8 sans BOM, LF, RO stricte depuis `gravity-workshop` (production uniquement en `git worktree` sur `dev`).

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-11-W1` | `1` | `gravity` | [`2026-12-03-w1-gravity-token-efficiency-ssot.md`](../tasks/2026-12-03-w1-gravity-token-efficiency-ssot.md) | SSOT `shared/gravity_shared/token_efficiency.py` + `sync_shared.py --apply` + tests unitaires (`auto_compact` vs `manual_compact`, efficacité, spikes, erreurs) |
| `TASK-UX-11-W2A` | `2` | `gravity` | [`2026-12-03-w2-gravity-live-fixes.md`](../tasks/2026-12-03-w2-gravity-live-fixes.md) | Intégration `token_efficiency` dans `live_provider.py` + fixes Diaulos `bridge.py send`, `workspace_kind`, dédup stricte `sessions`, `continuous` |
| `TASK-UX-11-W2B` | `2` | `gravity-metrics` | [`2026-12-03-w2-metrics-token-efficiency-engine.md`](../tasks/2026-12-03-w2-metrics-token-efficiency-engine.md) | Projection `_shared` + `technical_signals.py`/`transcript_index.py`/`collector.py`/`history.py` (`auto_compact_count`, `efficiency`) |
| `TASK-UX-11-W2C` | `2` | `gravity-workflow` | [`2026-12-03-w2-workflow-guard-perf-and-hygiene.md`](../tasks/2026-12-03-w2-workflow-guard-perf-and-hygiene.md) | Fast-path lazy-imports `pre_tool_guard.py` + allowlist étroite `printenv <SAFE_VAR>` + hygiène contexte `SKILL.md` + tests |
| `TASK-UX-11-W2D` | `2` | `gravity-architect` | [`2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md`](../tasks/2026-12-03-w2-architect-preinvoc-continuous-and-hygiene.md) | Rappel `PreInvocation` `continuous` + nudge discret `/compact >= 250k` + hygiène `SKILL.md <= 6 000 B` + tests |
| `TASK-UX-11-W3A` | `3` | `gravity-metrics` | [`2026-12-03-w3-metrics-provider-cache-and-cli.md`](../tasks/2026-12-03-w3-metrics-provider-cache-and-cli.md) | Split `provider_cache.py` + cache `history.jsonl` + visibilité `active_captures` (0 double comptage) + `cli.py inspect` sur active |
| `TASK-UX-11-W3B` | `3` | `gravity` | [`2026-12-03-w3-gravity-dashboard-ui-efficiency.md`](../tasks/2026-12-03-w3-gravity-dashboard-ui-efficiency.md) | UI Live, Métriques & Comparateur 100 % Efficacité Token + `Autocompacts` (`warn >= 1`/`error >= 3`), USD dans `<details>` Slide-Over + budget `<= 145 000 B` + tests DOM/Node |
