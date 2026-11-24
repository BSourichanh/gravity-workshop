# Handoff — `gravity` : Socle `plugin/dashboard/` & providers lecture seule (Phase 4 — Lot 1A)

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-gravity-dashboard-mcp-app.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Le dashboard unifié **Gravity** (`v0.3.0`) repose sur une **MCP App native** hébergée par `gravity`. Conformément aux décisions **D1/D2** et au principe **SRP / CUPID**, ce **Lot 1A** met en place le paquet pur Python stdlib **`plugin/dashboard/`** (façade + adaptateurs lecture seule OCP + tests isolés), avant le raccordement au serveur MCP stdio et à l'UI HTML/SVG vanilla en Lot 1B.

## Décisions figées
- **100 % bibliothèque standard Python 3.10+ & 100 % lecture seule :** aucune écriture disque, aucun dossier/verrou créé dans `$GRAVITY_HOME`, `$HOME` ou les workspaces utilisateur lors des lectures dashboard.
- **Découplage OCP strict :** zéro import Python inter-plugins (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`). Tous les états sont lus exclusivement depuis `$GRAVITY_HOME/<module>/` (résolu via `plugin/core/registry.py`) et les replis RO explicitement autorisés.
- **Zéro chargement brut des trajectoires :** `metrics_provider` ne doit **jamais** ouvrir ni parser `transcript*.jsonl` brut, ni inclure d'audits `audits/code/`.
- **Payload MCP-ready (< 450 KiB) & fast-path `since_signature` :** chaque endpoint lecture supporte `since_signature` pour renvoyer `{"changed": False, "unchanged": True, "signature": ...}` lorsque les fichiers sources sont inchangés (`0` token LLM en Lot 1B).

## Périmètre
- **Inclus :**
  1. **`plugin/dashboard/__init__.py`** : export public de la façade (`api`).
  2. **`plugin/dashboard/providers/__init__.py`** :
     - Constante `DEDICATED_PROVIDERS = ("core", "workflow", "metrics")`.
     - Helpers partagés : `stat_token(path)`, `short_digest(parts)`, `unchanged_response(sig)`, `resolve_provider_kind(module_id)`, `build_dashboard_tabs(modules)`.
  3. **`plugin/dashboard/providers/core_provider.py`** (`get_overview`) :
     - Paramètres : `since_signature: str = ""`, `gravity_home: Optional[Path] = None`, `plugin_roots: Optional[Sequence[Path]] = None`, `home_dir: Optional[Path] = None`.
     - Utilise exclusivement `core.registry` (`resolve_gravity_home`, `resolve_module_home`, `discover_modules`, `detect_legacy_homes`).
     - Lit `$GRAVITY_HOME/core/modules.json` si présent et JSON valide (`registry_source = "modules.json"`), sinon repli RO `discover_modules(plugin_roots)` (`registry_source = "discovered"`), sans jamais écrire `modules.json`. Si `modules.json` est corrompu, ajoute un message dans `warnings` et bascule sur `discover_modules`.
     - Enrichit chaque module avec `resolved_home` et `home_exists: bool` (via `resolve_module_home`).
     - Calcule `doctor` (`initialized`, `module_count`, `valid_count`, `invalid_count`, `duplicate_ids`, `legacy_count`, `status` dans `ok|warn|error`, `warnings`), `legacy_homes` (RO via `detect_legacy_homes`) et `tabs` dynamiques (`overview` d'abord, puis onglets dédiés détectés `workflow` / `metrics`, puis cartes génériques OCP pour tout autre module hors `core`).
     - Fast-path `since_signature`.
  4. **`plugin/dashboard/providers/generic_provider.py`** (`get_module_info`) :
     - Paramètres : `module_id: str`, `gravity_home: Optional[Path] = None`, `plugin_roots: Optional[Sequence[Path]] = None`.
     - Valide `module_id` avec `core.registry.MODULE_ID_RE` (refuse valeurs vides/traversal → `found: False, error: ...`).
     - Retourne métadonnées contrat (`plugin_name`, `display_name`, `version`, `role`, `valid`, `errors`, `commands`, `capabilities`, `ui`, `signals`), `storage` (`subdir`, `env_override`, `resolved_home`, `exists`), `dedicated_provider: bool`, et `top_entries` (listing superficiel RO borné à 25 entrées max dans `resolved_home`, sans suivre de symlinks et sans lire le contenu des fichiers).
  5. **`plugin/dashboard/providers/workflow_provider.py`** (`get_workflow_state`) :
     - Paramètres : `ws: str = ""`, `since_signature: str = ""`, `gravity_home: Optional[Path] = None`, `workflow_home: Optional[Path] = None`, `registry_path: Optional[Path] = None`.
     - Résolution RO : `workflow_home` > `resolve_module_home("workflow", env_override="GRAVITY_WORKFLOW_HOME", gravity_home=gravity_home)`.
     - Lit `<workflow_home>/live_workspaces.json` (`{"workspaces": [...]}`) ; si absent ou vide, scanne RO `<workflow_home>/workspaces/*/live_state.json`.
     - **Garde-fou sécurité :** accepter/lire uniquement des chemins dont `Path(state_path).name == "live_state.json"` ; ignorer toute autre entrée en ajoutant un avertissement dans `warnings`.
     - Si `ws` désigne un dossier workspace existant absent du registre : vérifier `<workflow_home>/workspaces/<slug>-<sha256_8>/live_state.json` (même hash que `gravity-workflow` : `normcase` + slug `[^a-z0-9]+`[:32] + `sha256[:8]`), puis repli RO `<ws>/.agents/gravity-workflow/observability/live_state.json`.
     - Fast-path `since_signature` sur `stat_token(registry_file)` + `stat_token(selected_state_file)` + `ws`.
     - Expose le schéma `gravity-workflow v0.3.0` (`stage`, `progress`, `mode`, `level`, `preset_profile`, `suggested_profile`, `suggested_reason`, `role_models`, `caveman`, `caveman_locked`, `guard_status`, `nodes`, `events` bornés à 50), plus `workspaces`, `selected_workspace`, `available: bool`, `warnings`. Si absent/corrompu → `available: False`, `stage: "idle"` sans exception.
  6. **`plugin/dashboard/providers/metrics_provider.py`** (`get_metrics_state`, `get_session_detail`) :
     - Résolution RO : `metrics_home` > `resolve_module_home("metrics", env_override="GRAVITY_METRICS_HOME", gravity_home=gravity_home)`.
     - `get_metrics_state(project: str = "", limit: int = 100, q: str = "", since_signature: str = "", *, gravity_home=None, metrics_home=None, audits_dirs=None)` :
       - Borne `limit` à `1..500` (défaut `100`).
       - Lit `data/history.jsonl` (ignore lignes JSONL corrompues → `warnings`, défaut `status = "archived"`, compatible `v0.5.0` & `v0.4.3`), `active_captures.json`, `ignored.json`, `session_meta.json` et URI `METRICS.md` si présent.
       - Filtre `project` (insensible à la casse) et `q` (insensible à la casse sur `label`, `project`, `conversation_id`, `note`, `primary_model`, `execution_mode`, `current_phase`).
       - Calcule KPIs (`sessions_count`, `archived_count`, `active_count`, `cost_usd`, `cost_2027_usd`, `cache_savings_usd`, `avg_cache_hit_rate_pct`, `total_tokens`, `total_llm_calls`, `bridge_sessions_count`, `bridge_children_total`), `projects` et `by_project`.
       - Dérive les états lifecycle/`pending` RO uniquement depuis `active_captures.json`, `ignored.json`, `session_meta.json` et `history.jsonl` (sans scanner `brain/`).
       - Découvre `audits/agents/` en RO (racines : `audits_dirs` > `$GRAVITY_AUDITS_DIR` si `audits_dirs is None` > `<cwd>/audits/agents` issus de `session_meta.json`), exclut strictement `audits/code/` / `code/` et les fichiers `_*` (`_TEMPLATE.md`), sépare `README.md` dans `index_audit` / `index_audits` hors liste `audits`, et n'expose que des métadonnées légères (`audit_id`, `workspace`, `rel_path`, `title`, `verdict`, `verdict_tone`, `date`, `updated_at`, `size_bytes`, `excerpt`, `uri`).
       - Garantit un payload sérialisé `< 450 KiB` (tronque/réduit si nécessaire la liste `records` retournée tout en conservant `total_matching` et KPIs) et supporte `since_signature`.
     - `get_session_detail(target: str, *, gravity_home=None, metrics_home=None)` :
       - Résout `target` (`detail_slug` exact, `label` exact insensible à la casse, `conversation_id` exact ou préfixe hex unique `>= 8` caractères).
       - Charge `reports/<detail_slug>.json` avec confinement strict dans `reports/` (zéro path traversal) et filtrage de toute éventuelle clé de trajectoire brute (`source = "report_json"`), sinon repli `history.jsonl` (`source = "history_fallback"`), plus `report_md_uri` si `reports/<detail_slug>.md` existe.
  7. **`plugin/dashboard/api.py`** : façade unifiée exposant `get_overview`, `get_workflow_state`, `get_metrics_state`, `get_session_detail`, `get_module_info` et `build_initial_summary(...)` (résumé texte concis pour `open_gravity_dashboard` en Lot 1B).
  8. **`plugin/scripts/validate.py`** : ajouter `"dashboard"` à `ALLOWED_LOCAL_MODULES` et à `REQUIRED_DIRS` *(ne pas ajouter `mcp` dans ce lot)*.
  9. **`tests/test_dashboard_providers.py` & `tests/test_validate.py`** : tests unitaires 100 % isolés sur `TemporaryDirectory` (zéro accès `~/.gemini/`).
  10. **`CHANGELOG.md`** : entrée concise sous `## [Unreleased]`.

- **Exclu (réservé Lot 1B / Lot 2) :**
  - NE PAS créer `plugin/mcp_config.json`, `plugin/mcp/`, ni modifier `install.py`, `plugin/scripts/init_env.py`, `plugin/rules/AGENTS.md`, `plugin/skills/gravity/SKILL.md` ou `plugin/plugin.json` (version reste `0.2.0`).
  - NE PAS créer `bridge_provider.py` ni `architect_provider.py` (Lot 2).
  - NE PAS faire de `git commit` ni `git push` (gérés par `gravity-studio` après vérification indépendante).

## Fichiers probables
- `plugin/dashboard/__init__.py` — *création*
- `plugin/dashboard/api.py` — *création*
- `plugin/dashboard/providers/__init__.py` — *création*
- `plugin/dashboard/providers/core_provider.py` — *création*
- `plugin/dashboard/providers/workflow_provider.py` — *création*
- `plugin/dashboard/providers/metrics_provider.py` — *création*
- `plugin/dashboard/providers/generic_provider.py` — *création*
- `plugin/scripts/validate.py` — *ajout `"dashboard"` dans `ALLOWED_LOCAL_MODULES` et `REQUIRED_DIRS`*
- `tests/test_dashboard_providers.py` — *création*
- `tests/test_validate.py` — *ajout couverture `plugin/dashboard/`*
- `CHANGELOG.md` — *ajout entrée sous `## [Unreleased]`*

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % Python 3.10+ stdlib ; encodage UTF-8 sans BOM et fins de ligne LF strictes ; aucun fichier écrit dans les workspaces utilisateur ; `plugin/rules/AGENTS.md` (`<= 600 o`) et `AGENTS.md` (`<= 2 500 o`) intacts.
- Zéro import vers `gravity-workflow`, `gravity-metrics`, `gravity-bridge` ou `gravity-architect`.
- Zéro lecture de `transcript*.jsonl` brut et zéro exposition d'`audits/code/`.

## Critères d'acceptation & Vérifications obligatoires
- [x] Tous les providers sont 100 % lecture seule, tolèrent données absentes/corrompues, respectent `since_signature` et gardent les payloads `< 450 KiB`.
- [x] Commandes passées avec 0 erreur depuis `../gravity` :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-48daab` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `0f4cda5` poussé sur `origin/dev` (`feat(dashboard): add read-only dashboard providers and API facade (Phase 4 Lot 1A)`).
- **Vérifications :** `validate.py --strict` `[PASS]` (0 erreur, 0 avertissement), `agy plugin validate ./plugin --strict` `✔ Validation passed`, `unittest` **`41/41` OK** (`10` nouveaux tests isolés), 11/11 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity` OK (`core/modules.json` `5/5 valid`).
