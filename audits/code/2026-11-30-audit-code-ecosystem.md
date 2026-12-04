# Audit Code & Architecture — ecosystem

- **Date :** 2026-11-30
- **Cible :** `ecosystem` (`gravity-workshop`, `gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`)
- **Branche & Commit :** `main` @ `2f3b4a8` (`gravity-workshop`) · `dev` @ `4e3653a` (`gravity`) · `dev` @ `44af068` (`gravity-architect`) · `dev` @ `437b42e` (`gravity-workflow`) · `dev` @ `0e8cc2f` (`gravity-metrics`)
- **Périmètre :** *Lecture seule — dépôts, Core & `_shared`, serveur MCP & UI Dashboard, backend SPI-1, compagnons, documentation Hot/Warm/Cold, `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict`, `--check-installed` et benchmarks mesurés.*
- **Verdict :** `FAIL` *(5 P0 / 11 P1 / 4 P2)*

---

## 1. Inventaire dépôts / branches / commits & versions

| Projet | Branche active | Commit (`HEAD`) | Version manifeste | Tag (`main`) | État |
|---|---|---|---|---|---|
| `gravity-workshop` | `main` | `2f3b4a8` | N/A *(atelier privé)* | `main` (`2f3b4a8`) | `OK` *(7 modifiés + 6 archivés non commités)* |
| `gravity` | `dev` | `4e3653a` | `0.4.0` | `v0.4.0` (`72ed2b6`) | `OK+INST` *(`+5` commits post-`main`)* |
| `gravity-architect` | `dev` | `44af068` | `0.6.0` | `v0.6.0` (`67dd3b5`) | `OK+INST` *(`+2` commits post-`main`)* |
| `gravity-workflow` | `dev` | `437b42e` | `0.5.0` | `v0.5.0` (`9d847de`) | `OK+INST` *(`+2` commits post-`main`)* |
| `gravity-metrics` | `dev` | `0e8cc2f` | `0.6.0` | `v0.6.0` (`1811006`) | `OK+INST` *(`+4` commits post-`main`)* |

### Benchmarks & métriques mesurés (`2026-11-30`)
- `audit_ecosystem.py --verify-parallel --strict` : **4/4 PASS** (`12/12` vérifs OK, `46,90s`).
- `audit_ecosystem.py --strict --check-installed` : **4/4 PASS** (`OK+INST`, `rules_cumul = 1 614 o`, `Monoliths E:0 W:0`).
- `render_dashboard_html()` : **151 615 / 153 600 o** (**98,71 %** — seulement **1 985 o** de marge), `node --check` RC=0.
- Latences API & CLI mesurées : `build_initial_summary(overview)` **800,8 ms**, `get_metrics_state` **458,5 ms** (`37 996 B`), `get_live_session_state` **228,9 ms** (`26 904 B`), `get_architect_state` **77,7 ms**, `get_workflow_state` **55,5 ms**, `init_env --overview --json` **375,4 ms**, `init_env --check --json` **361,4 ms**.

---

## 2. Qualité d'ingénierie (KISS / YAGNI / DRY / SOLID / CUPID)

- **Lisibilité & découpage :** `0` fichier de production `> 800` L, mais **3 fichiers au plafond critique** (`../gravity/plugin/dashboard/providers/live_progress.py` **799 L**, `../gravity-metrics/plugin/metrics/milestone_analyzer.py` **792 L**, `../gravity-metrics/plugin/scripts/dashboard_provider.py` **787 L**) et 4 entre `662` et `768` L (`live_provider.py` `768 L`, `audit_ecosystem.py` `742 L`, `audit_checks.py` `704 L`, `updater.py` `662 L`).
- **Duplication & complexité :**
  - Vérification SHA-256 `_shared/` dupliquée 3× (`sync_shared.py`, `audit_checks.py`, `updater.py`).
  - Helpers SPI (`_stat_token`, `_short_digest`, `_read_json_ro`, `_file_uri_if_exists`, `_enforce_payload_budget`) dupliqués ×4 entre `gravity/plugin/dashboard/providers/__init__.py` et les 3 `dashboard_provider.py` compagnons, avec divergences symlink.
  - 8 helpers UI dupliqués dans `plugin/mcp/ui/*_js.py` (`kv-grid`, `idMap`, `buildAgentHierarchy` + `filterAgentHierarchy` exécutés 2×/render, `_wsKind`, KPI cards, reset slide-over) + ~1,2–1,5 KiB CSS/JS morts.
  - Double parsing transcript dans `stop_auto_record.py` et double `diagnose_mcp_dashboard()` dans `doctor.py`/`overview.py`.
- **Frontières domaine & découplage (Hexagonal / DDD pragmatique) :**
  - `SPI-1..4` actifs dans `gravity/plugin/dashboard/`.
  - **Fuites détectées :** `../gravity-architect/plugin/scripts/sync_tracking.py:167-209` lit directement `active_captures.json` et `history.jsonl` de `gravity-metrics` sans passer par `SPI-1` ; `../gravity/shared/gravity_shared/validator_core.py:18-22` (`ALLOWED_LOCAL_MODULES`) couple le *Shared Kernel* aux modules internes des 4 plugins.

---

## 3. Invariants & contrats (`config/module.json`, `plugin.json`, séparation Hot / Cold)

- **Manifeste & contrat module :** 4 `plugin/plugin.json` et `config/module.json` passent `validate.py --strict` et `agy plugin validate --strict`.
- **Séparation Hot / Cold & budgets :** `20/20` docs atelier sous budget (`AGENTS.md` `2 422/2 500 B`, `ECOSYSTEM.md` `5 171/6 000 B`, `IMPACT.md` `4 434/6 000 B`, Warm `docs/**/*.md` `<= 3 952/4 000 B`).
- **Écarts contrats & bugs critiques :**
  - **Contrat UI `metrics` cassé (`P0`) :** `gravity-metrics/plugin/scripts/dashboard_provider.py` omet `by_workspace`, `useful_tokens`/`total_tokens` dans `by_project` et les KPIs de pression contexte (`max_context_tokens`, `context_alerts_count`, `context_critical_count`) → `metrics_views_js.py:95` fabrique des faux tokens (`llm_calls * 1000`).
  - **Contrat `update-meta` (`P0`) :** `server.py:410-412` convertit `None` en `""`, écrasant `project` et `note` existants.
  - **Dérives documentaires :** veille Antigravity App `v2.36.0` absente d'`ECOSYSTEM.md` / `IMPACT.md` / `releases/app.md` ; hook `Stop` (`stop_auto_record.py`) absent de `docs/contracts/hooks-and-safety.md` et `gravity-metrics` docs ; `validate.py:73-81` omet `export`/`import` et ne vérifie `visibility: ["app"]` que sur `gravity_get_*`.

---

## 4. Sécurité, hygiène & tests (stdlib, UTF-8, LF)

- **Dépendances & sûreté :** 100 % stdlib Python 3.10+, 0 `shell=True`, 0 `innerHTML` et 0 URL externe dans le HTML Dashboard.
- **Failles & angles morts identifiés :**
  - Confinement `gravity_read_audit` (`audits_reader.py:145-166`) ne contrôle les symlinks que sur la feuille `agents/` (pas sur `ws_path/audits`), et `:code/` laisse passer `<root_id>:code/...` dans `api.py:219` / `dashboard_provider.py:485`.
  - Garde symlink court-circuitée par `.resolve()` préalable dans `updater.py:65-72`, `bundle.py:80-83,235-238,492-495` et `init_env.py:184-188`.
  - ZIP-bomb RAM non bornée & restore non transactionnel dans `bundle.py:516,555,581-590`.
  - `postMessage` sans check `ev.source` (`app_js.py:303`), `querySelector` sans `CSS.escape` (`app_js.py:29`), `$` non échappé en PowerShell (`doctor.py:36`).
  - **Mock UI trompeur :** `tests/test_ui_live_and_charts.py:38,560` utilise `children: []` (Array JS), masquant le bug navigateur P0 `Array.isArray(container.children)` (`live_views_js.py:193`).

---

## 5. Constats `CODE-03-N` (`P0` / `P1` / `P2`)

| ID | Sévérité | Fichier / Symbole | Constat factuel | Action recommandée |
|---|---|---|---|---|
| `CODE-03-1` | `P0` | `../gravity/plugin/mcp/ui/live_views_js.py:193` & `app_js.py:214-222` | `Array.isArray(container.children)` vaut toujours `false` sur un `HTMLCollection` réel : chaque poll/clic duplique `#g-live-toolbar` et `#g-live-body` sans fin. | Utiliser `Array.from(container.children)` et durcir le mock Node (`Array.isArray === false`) (`SPEC-UX-04`). |
| `CODE-03-2` | `P0` | `../gravity/plugin/dashboard/providers/live_provider.py:589,639-665` & `mcp/server.py:183-228` | Le poll Live 2s lance 2 sous-processus Python (`live-meta`, `workflow`) avant `since_signature` ; `open_gravity_dashboard` lance 5 sous-processus séquentiels dont `workflow` 2× (mort côté UI). | Cacher `live-meta`/`workflow` avec `since_signature` + TTL, supprimer `workflow` mort au démarrage et paralléliser les vues (`SPEC-AUD-01`). |
| `CODE-03-3` | `P0` | `../gravity-metrics/plugin/scripts/dashboard_provider.py:146-204,376-390` & `metrics_views_js.py:86-95` | `metrics` omet `by_workspace`, `useful_tokens`/`total_tokens` dans `by_project` et les KPIs contexte → l'UI fabrique `llm_calls * 1000`. | Émettre `by_workspace`, tokens réels et KPIs pression contexte côté provider ; supprimer le repli synthétique UI (`SPEC-AUD-01` / `SPEC-UX-04`). |
| `CODE-03-4` | `P0` | `../gravity/plugin/mcp/server.py:410-412` & `dashboard/api.py:185-187` | `update-meta` convertit `None` en `""`, écrasant `project` et `note` existants lors d'un renommage partiel. | Préserver `None` vs `""` dans `server.py` et `api.py` (`SPEC-AUD-01`). |
| `CODE-03-5` | `P0` | `../gravity-metrics/plugin/metrics/audits_reader.py:145-166` & `../gravity/plugin/dashboard/api.py:219` | `discover_audit_roots` ne vérifie pas `ws_path/audits` contre les symlinks ; `:code/` contourne `startswith("code/")` via `<root_id>:code/`. | Rejeter symlinks sur segments parents jusqu'à `ws_path` et bloquer `:code/` précocement (`SPEC-AUD-01`). |
| `CODE-03-6` | `P1` | `../gravity/plugin/mcp/widget_html.py` & `plugin/mcp/ui/*` | HTML à `151 615 / 153 600 o` (`98,71 %`), `1 985 o` restants ; `ev.source` non vérifié (`app_js.py:303`), `CSS.escape` absent (`L29`), `res.isError` avalé (`L101`), `pendingRpc` sans timeout, `auditData` stale (`L136`), double listeners, contraste `--g-fg-dim` < 4.5:1. | Minifieur stdlib + dédoublonnage JS (`<= 135 KiB`), correctifs fiabilité/sécu, accessibilité WCAG AA et UX des 4 vues (`SPEC-UX-04`). |
| `CODE-03-7` | `P1` | `../gravity/plugin/dashboard/providers/live_provider.py:32,484-520,740-758` & `live_progress.py:322,731-779` | Thrashing LRU `_WF_CHILD_CACHE` (256), `summary.cache_hit_pct` calculé sur `useful_tokens`, `start_step=None` sur capture réutilisée, agents figés `active` après 300s (`since_signature`), `archive_only` aplati en profondeur ≥ 2, `799 L` au plafond. | Filtrer `brain/` par fraîcheur, corriger `cache_hit_pct` (`input+cache`), bucket temporel `sig_parts`, compacter `live_progress.py` (`SPEC-AUD-01`). |
| `CODE-03-8` | `P1` | `../gravity/plugin/mcp/server.py:140-156` & `dashboard/providers/spi.py:304,335-346,414` | `_enforce_trajectory_budget` no-op sur les vues simples + absent sur `live`/`read_audit` ; `spi.py` `views=[]` fail-open, fuit env vars isolées, inclut `phases`/`warnings` dans la troncature. | Appliquer le budget aux payloads racine + `live`, `views=[]` fail-closed, assainir env SPI (`SPEC-AUD-01`). |
| `CODE-03-9` | `P1` | `../gravity/plugin/core/{bundle,updater,doctor}.py` & `scripts/init_env.py` | Symlink check court-circuité par `.resolve()` préalable ; ZIP-bomb RAM illimitée & restore non atomique (`bundle.py`) ; 7 appels `git` séquentiels (`updater.py`) ; `$` PowerShell & `health` séquentiels (`doctor.py`). | `resolve_gravity_home_raw()`, check subdir avant `mkdir`, plafonds ZIP, `git status --porcelain=v2 --branch` + fetch parallèle, échappement `$` (`SPEC-AUD-01`). |
| `CODE-03-10` | `P1` | `../gravity/scripts/{audit_ecosystem,audit_checks,ecosystem_install}.py` & `shared/gravity_shared/{validator_core,installer_core}.py` | `--verify-parallel` ignore `--check-installed` ; `rglob("*")` scanne `.git/objects/` 3–4× et duplique les erreurs ; `TimeoutExpired` non géré (`validator_core`, `validate.py`) ; `ecosystem_install` sans timeout ; `installer_core` (`symlinks=False`, `assert`, `rmtree`). | Combiner `--verify-parallel` et `--check-installed`, `os.walk` élagué mono-passe, timeouts bornés, durcir `installer_core` (`SPEC-AUD-01`). |
| `CODE-03-11` | `P1` | `../gravity-metrics/plugin/hooks/{stop_auto_record,pre_invocation_metrics}.py` | `stop_auto_record.py:130-156` peut sceller une capture prématurément avant `last_prod_step` ou sur échec ; `pre_invocation_metrics.py:586-604` ignore les préfixes `/gravity-workflow quick|standard|deep`. | Vérifier étape/code retour validation dans `stop_auto_record.py` et stripper les préfixes profil dans `SPI-2` (`SPEC-AUD-01`). |
| `CODE-03-12` | `P1` | `../gravity-architect/plugin/scripts/{dashboard_provider,sync_tracking}.py` & `core/io_utils.py:413-421` | `dashboard_provider.py:522` lit tous les audits avant `since_signature` ; `sync_tracking.py:167-209` fuit `GRAVITY_METRICS_HOME` et accepte un CID non capturé ; `clean_md_field` produit des backticks déséquilibrés. | Stat-only avant `since_signature`, isoler env/CID dans `sync_tracking.py`, corriger `clean_md_field` (`SPEC-AUD-01`). |
| `CODE-03-13` | `P1` | `../gravity-workflow/plugin/workflows/{context_pack,swarm_wave}.py` | `context_pack.py:13-223` rate plages virgules, symboles multiples, sous-titres `###`, décorateurs AST, symlinks `output_path` et coupe les fences Markdown ; `swarm_wave.py` duplique `_run_git`. | Durcir parser/extracteur AST/trucature `context_pack.py` et réutiliser `worktree_ops._run_git` (`SPEC-AUD-01`). |
| `CODE-03-14` | `P1` | `../gravity/plugin/scripts/validate.py:73-81,248-272` | `SKILL_REQUIRED_SUBCOMMANDS` omet `export`/`import` ; `visibility: ["app"]` ignoré sur `gravity_metrics_action`/`gravity_read_audit` ; scan JS omet `outerHTML`/`eval`/`javascript:`. | Compléter les 3 garde-fous dans `validate.py` (`SPEC-UX-04`). |
| `CODE-03-15` | `P1` | `ECOSYSTEM.md:26`, `tracking/antigravity/{IMPACT.md,releases/app.md}`, `docs/contracts/hooks-and-safety.md` | Veille `App v2.36.0` absente (`IMPACT.md` bloqué à `v2.35.2` + contradiction `1.5.16`/`1.5.17`) ; `Stop` hook `gravity-metrics` non documenté. | Synchroniser les veilles et rafraîchir les docs atelier en Validation (`SPEC-AUD-01`). |
| `CODE-03-16` | `P1` | `../gravity/plugin/mcp/ui/{styles,live_views_js,metrics_views_js,views_js}.py` | Phases 0-token à `"3%"`, `ov.warnings \|\| doc.warnings`, inspecteur Metrics sous un arbre de 35 lignes, manque `HH:MM:SS`/filtres Live, statut Workflow idle invisible, barres vagues/budget Architect manquantes. | Améliorations UX ciblées des 4 vues sous budget `< 135 KiB` (`SPEC-UX-04`). |
| `CODE-03-17` | `P2` | `../gravity/shared/gravity_shared/{path_safety,atomic_io,file_lock}.py` | `is_junction` exécuté sur POSIX (`path_safety.py:37-61`) ; fenêtre TOCTOU/collision `.lock` dans `append_jsonl_atomic` ; `except OSError` trop large Windows (`file_lock.py:57-63`). | Gater `os.name == "nt"` et durcir locks/symlink atomiques (lot futur `_shared`). |
| `CODE-03-18` | `P2` | `../gravity-metrics/plugin/metrics/{store,milestone_analyzer}.py` & `scripts/dashboard_provider.py` | `store.py:281,320` omet `window_end_step` et écrit `"Clôture / Enregistrée"` en `4_phases` ; `dashboard_provider.py` à `787 L`, `milestone_analyzer.py` à `792 L`, double parse `stop_auto_record.py`. | Compacter sous 750 L et aligner `4_phases` (lot maintenance Metrics). |
| `CODE-03-19` | `P2` | `../gravity/plugin/core/{overview,doctor}.py`, `shared/gravity_shared/validator_core.py:18-22`, `scripts/sync_shared.py` | Duplication `_shared` SHA-256 (3×), `ALLOWED_LOCAL_MODULES` dans `_shared`, constantes/alias morts (`MAX_GUIDE_LINES`), `diagnose_mcp_dashboard()` appelé 2×. | Dédupliquer lors de la phase maintenance Core. |
| `CODE-03-20` | `P2` | `docs/{INDEX,architecture/known-tech-debt,contracts/*,reference/symbol-map}.md`, `tracking/projects/*.md` | `docs/` citent encore `max 731 L`, omettent `live_phases.py` / `stop_auto_record.py` / `context_pack.py`, et `profile_engine <-> evo_engine` garde un import cyclique lazy. | Aligner les fiches Warm en Validation post-vagues. |

---

## 6. Plan d'actions priorisé

1. **P0 (bloquant) — 2 specs validées prêtes en `tasks/` (Vagues 1–3) :**
   - `SPEC-AUD-01` (`TASK-AUD-01`, `TASK-AUD-02`, `TASK-AUD-03`, `TASK-AUD-04`) : corriger les 4 P0 backend/SPI/metrics (`live_provider.py`, `server.py`, `dashboard_provider.py`, `audits_reader.py`), supprimer les sous-processus redondants en Live/startup et sécuriser les hooks compagnons.
   - `SPEC-UX-04` (`TASK-UX-13`, `TASK-UX-14`) : corriger le P0 navigateur (`live_views_js.py:193`), regagner `>= 18 KiB` de marge HTML (`<= 135 KiB`), corriger les bugs de fiabilité/sécurité JS et livrer les améliorations d'accessibilité + UX des 4 vues.
2. **P1 (important) — Vagues 4–5 (`SPEC-AUD-01`) :**
   - `TASK-AUD-05` & `TASK-AUD-06` : durcir `bundle.py`/`updater.py`/`doctor.py`/`init_env.py`/`audit_ecosystem.py` + `validator_core.py`/`installer_core.py`/`audit_checks.py` (symlinks, ZIP-bomb, `--verify-parallel`, `os.walk` mono-passe, `TimeoutExpired`).
3. **P2 (amélioration) :** Synchroniser la veille `App v2.36.0` et les fiches Warm (`docs/`, `tracking/projects/`) lors de la clôture Validation, puis traiter les lots de refactorisation secondaire (`CODE-03-17..20`).
