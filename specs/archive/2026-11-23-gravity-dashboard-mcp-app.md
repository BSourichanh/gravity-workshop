# Dashboard unifié Gravity en MCP App native

- **Date :** 2026-11-23
- **Statut :** `done`
- **Projets impactés :** `tous (5 modules)` *(cible principale : `gravity` `v0.3.0` ; intégration OCP : `gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.12+`
- **Ordre programme :** **4/6** *(remplace [`specs/archive/2026-11-23-gravity-dashboard-sidecar.md`](2026-11-23-gravity-dashboard-sidecar.md) — arbitrage D1/D2)*
- **Handoffs :** [`2026-11-23-gravity-dashboard-providers-lot1a.md`](../../handoffs/archive/2026-11-23-gravity-dashboard-providers-lot1a.md) *(Lot 1A — `done`, `0f4cda5`)* ; [`2026-11-23-gravity-dashboard-mcp-ui-lot1b.md`](../../handoffs/archive/2026-11-23-gravity-dashboard-mcp-ui-lot1b.md) *(Lot 1B — `done`, `968502a`)* ; [`2026-11-23-gravity-dashboard-bridge-architect-lot2.md`](../../handoffs/archive/2026-11-23-gravity-dashboard-bridge-architect-lot2.md) *(Lot 2 `gravity` — `done`, `526d4ac`)* ; [`2026-11-23-gravity-workflow-retire-4789-docs-ux.md`](../../handoffs/archive/2026-11-23-gravity-workflow-retire-4789-docs-ux.md) *(Lot 2 `gravity-workflow` — `done`, `88dd6f2`)*

---

## 1. Problème & Critères de succès

### Problème
Aujourd'hui, l'observabilité de l'écosystème Gravity reste fragmentée entre plusieurs surfaces :
- `gravity-workflow` (`v0.3.0`) expose un sidecar HTTP/SSE mono-module (`live-widget` sur `127.0.0.1:4789`, activé manuellement dans `config.json`).
- `gravity-metrics` (`v0.5.0`) expose déjà une **MCP App native** (`open_metrics_dashboard`, 4 onglets dont `Pending` et `Audits Agents`) dans la barre latérale (`global`) et le panneau auxiliaire (`aux_pane`).
- `gravity` Core (`ui-host`, `v0.2.0`), `gravity-bridge` (`v0.3.0`) et `gravity-architect` (`v0.5.0`) n'ont pas encore de vue consolidée unifiée.

### Critères de succès mesurables
1. **Une seule UI MCP App native** hébergée par `gravity` (`plugin/mcp_config.json` + `plugin/mcp/server.py`, `APP_URI = "ui://gravity/dashboard.html"`), ouverte via `open_gravity_dashboard` en plein écran (`global`), panneau latéral (`aux_pane`) ou inline chat.
2. **Coût LLM nul à l'usage interactif (`0` token) :** tous les outils de rafraîchissement (`gravity_get_*`) utilisent `_meta.ui.visibility = ["app"]` (invisibles au modèle) et s'appuient sur une signature légère `since_signature` (`mtime_ns:size`).
3. **Zéro dépendance externe & zéro surface réseau :** 100 % bibliothèque standard Python 3.10+ (stdio JSON-RPC 2.0, zéro port TCP, zéro `config.json` à éditer manuellement) et HTML/CSS/JS/SVG vanilla 100 % offline, auto-thémé sur les styles hôtes Antigravity.
4. **Découplage OCP strict :** zéro import Python entre plugins ; onglets activés dynamiquement via `$GRAVITY_HOME/core/modules.json`, avec carte générique auto-découverte pour tout futur module tiers.
5. **Phasing maîtrisé en 2 lots (D2) :**
   - **Lot 1 (lecture seule OCP) :** `Core / Doctor` + `Workflow Live` (polling léger `since_signature`, ~1–2 s) + `Metrics` lecture seule compatible **`v0.5.0`** (et rétrocompatible `v0.4.3` : KPIs coûts/cache/2027, historique filtré, `pending`, `bridge_children_count`, `audits/agents/` lecture seule, fiche détail hors trajectoire brute). Durant la transition, `gravity-metrics` conserve ses actions d'écriture (`archive`, `remove`) et son inspecteur de trajectoire complète.
   - **Lot 2 :** ajout des onglets `Bridge` (SQLite `?mode=ro` incluant `notify_caller` / `direction='callback'`) et `Architect` (`ECOSYSTEM.md`, `delta.md`, `audits/code/`), dépréciation/retrait du sidecar `4789` de `gravity-workflow`, puis bilan final de convergence de `gravity-metrics`.
6. **Validation & tests verts :** `validate.py --strict`, `agy plugin validate ./plugin --strict` et suite `unittest` isolée (`TemporaryDirectory`, zéro accès à `~/.gemini/`).

---

## 2. Capacités natives Antigravity & briques existantes vérifiées

| Brique vérifiée | État observé (`v0.2.0` / `v0.3.0` / `v0.5.0`) | Réutilisation / Rôle dans `gravity v0.3.0` |
|---|---|---|
| **Antigravity MCP Apps (`App v2.34.0+`)** | Support natif `ui://` (`text/html;profile=mcp-app`), `visibility: ["app"]`, `com.google.antigravity/ui.entrypoints` (`aux_pane`, `global`), plafond `CallToolResult` 1 MiB (données volumineuses via outils `app`-only). | Élimine le besoin de port TCP (`4790`), de validation `Host`/CSRF et d'opt-in manuel `config.json`. |
| **`gravity` (`v0.2.0`)** | `plugin/core/registry.py` (`resolve_gravity_home`, `resolve_module_home`, `discover_modules`, `detect_legacy_homes`), `config/module.json` (`id: "core"`, `ui.mode: "core"`). | Hôte naturel ; `registry.py` alimente directement le `core_provider` et la détection des modules. |
| **`gravity-metrics` (`v0.5.0`)** | Preuve de concept complète MCP App 100 % stdlib (`plugin/mcp/server.py`, `since_signature`, `Audits Agents`) ; `history.jsonl` (`schema_version`, `status` `active`/`archived`, `bridge_children_count`, `cost_2027_usd`), `active_captures.json`, `ignored.json`, `session_meta.json`, `reports/<slug>.json`, `audits/agents/`. | Modèle d'architecture MCP stdio ; `metrics_provider` lit `history.jsonl`, les fichiers de cycle de vie et `reports/<slug>.json` en lecture seule stricte (compatible `v0.5.0` & `v0.4.3`). |
| **`gravity-workflow` (`v0.3.0`)** | Registre `$GRAVITY_HOME/workflow/live_workspaces.json` et état atomique centralisé `$GRAVITY_HOME/workflow/workspaces/<slug>-<hash>/live_state.json` (repli RO `.agents/gravity-workflow/observability/live_state.json`). Sidecar `4789` (`transition-sidecar`). | `workflow_provider` lit `live_workspaces.json` + `live_state.json` (schéma `v0.3.0` : `preset_profile`, `suggested_profile`, `role_models`, `caveman`, `guard_status`) en lecture seule ; sidecar `4789` conservé en Lot 1 puis retiré en Lot 2. |
| **`gravity-bridge` (`v0.3.0`) & `gravity-architect` (`v0.5.0`)** | `bridge.db` SQLite WAL (`notify_caller`, `direction='callback'`) ; ateliers `ECOSYSTEM.md` + `delta.md` + `audits/code/`. | Couverts par `generic_provider` en Lot 1, puis providers dédiés lecture seule en Lot 2. |

---

## 3. Options & Arbitrage (décisions D1 & D2)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **1. Transport UI `gravity v0.3.0`** | **MCP App native (`global` + `aux_pane`)** via stdio JSON-RPC 2.0 (`plugin/mcp_config.json`), `0` port TCP, `0` `config.json`. | Sidecar HTTP/SSE `4790` (friction d'opt-in `config.json`, exposition port/CSRF, duplication de `gravity-metrics`). |
| **2. Convergence `gravity-metrics`** | **Lot 1 lecture seule OCP + maintien transitoire des actions dans `gravity-metrics`** (`archive`, `remove`, trajectoire brute), suivi du **Lot 2** (`Bridge`, `Architect`, retrait `4789`, bilan final `metrics`). | Suppression brutale de `gravity-metrics` dès le Lot 1 ; maintenance indéfinie de deux UIs séparées pour les 5 modules. |
| **3. Intégration des modules (OCP)** | **Adaptateurs lecture seule isolés** dans `gravity/plugin/dashboard/providers/` sur `$GRAVITY_HOME/<module>/` + `generic_provider` auto-découvert via `core/modules.json` (zéro import inter-plugins). | Imports `sys.path` entre plugins (couplage fort) ; sous-processus `module.json` v2 (latence et rupture `schema_version: 1`). |
| **4. Temps réel `Workflow Live`** | **Polling léger `since_signature`** (`mtime_ns:size`, ~1–2 s quand l'onglet est visible) sur outil `visibility: ["app"]` (`0` token LLM). | SSE sur port HTTP séparé (inutile hors navigateur externe). |

---

## 4. Architecture retenue

### 4.1 Arborescence cible dans `gravity/plugin/`

Découpage **SRP / CUPID** : la logique métier et la lecture des données vivent dans `plugin/dashboard/` (testable sans transport MCP), tandis que `plugin/mcp/server.py` gère uniquement JSON-RPC 2.0 et l'HTML auto-contenu.

```text
gravity/plugin/
├── mcp_config.json                 # "command": "python3", "args": ["mcp/server.py"]
├── core/
│   └── registry.py                 # Existant : découverte modules, $GRAVITY_HOME, legacy
├── dashboard/                      # Paquet pur stdlib (lecture seule, testable isolément)
│   ├── __init__.py
│   ├── api.py                      # Agrégation payloads, gestion signatures, gardes lecture
│   └── providers/
│       ├── __init__.py             # Registre providers connus + repli générique OCP
│       ├── core_provider.py        # core/modules.json, santé $GRAVITY_HOME, legacy, doctor
│       ├── workflow_provider.py    # workflow/live_workspaces.json + live_state.json
│       ├── metrics_provider.py     # metrics/data/history.jsonl (v0.5.0/v0.4.3) + reports/ + audits/agents/
│       └── generic_provider.py     # Carte lecture seule pour tout module tiers (OCP)
│       # Lot 2 : bridge_provider.py (SQLite ?mode=ro), architect_provider.py
├── mcp/
│   ├── __init__.py
│   ├── server.py                   # Serveur MCP App stdio JSON-RPC 2.0
│   └── widget_html.py              # Document HTML/CSS/JS/SVG auto-contenu (CSP + anti-XSS)
├── scripts/
│   ├── init_env.py                 # Option --dashboard (état MCP/configuration)
│   └── validate.py                 # Validation mcp_config.json, "python3", --fix-python-cmd, ALLOWED_LOCAL_MODULES
└── skills/gravity/SKILL.md         # Sous-commande /gravity dashboard
```

### 4.2 Outils MCP App & contrat `open_gravity_dashboard`

| Outil MCP | `visibility` | Entrée (tous champs optionnels) | Rôle |
|---|---|---|---|
| `open_gravity_dashboard` | `["model", "app"]` | `view` (`overview\|workflow\|metrics\|module`), `project`, `ws` | Ouvre/met à jour la MCP App (`entrypoints`: `aux_pane` + `global`, `resourceUri`: `ui://gravity/dashboard.html`). Retourne un résumé texte concis pour `{}` vide. |
| `gravity_get_overview` | `["app"]` | `since_signature` | État `Core / Doctor`, liste ordonnée des onglets actifs via `core/modules.json`, alertes legacy lecture seule. |
| `gravity_get_workflow_state` | `["app"]` | `ws`, `since_signature` | Liste des workspaces récents (`live_workspaces.json`) + snapshot `$GRAVITY_HOME/workflow/workspaces/<hash>/live_state.json` (repli `.agents/` RO) avec `preset_profile`, `suggested_profile` et `role_models` (`unchanged: true` sinon). |
| `gravity_get_metrics_state` | `["app"]` | `project`, `limit`, `q`, `since_signature` | KPIs (`cost_usd`, `cost_2027_usd`, `cache_savings_usd`, `avg_cache_hit_rate_pct`), historique (`status`, `bridge_children_count`), `pending` + jalons (`active_captures.json`, `ignored.json`, `session_meta.json`) et `audits/agents/` (`index_audit` séparé). |
| `gravity_get_session_detail` | `["app"]` | `target` | Fiche détail d'une session (`reports/<slug>.json` ou fallback `history.jsonl`, hors trajectoire brute). |
| `gravity_get_module_info` | `["app"]` | `module_id` | Vue générique OCP d'un module déclaré dans `core/modules.json`. |

### 4.3 Contrats de lecture, résilience & sécurité

- **Résolution `$GRAVITY_HOME` :** strictement via `core/registry.py` (`$GRAVITY_<MODULE>_HOME` > `$GRAVITY_HOME/<subdir>` > `~/.gemini/gravity/<subdir>`).
- **Garde-fous lecture seule & alignement design system `gravity-metrics v0.5.0` :**
  - `workflow_provider` lit `$GRAVITY_HOME/workflow/workspaces/<hash>/live_state.json` (ou repli `.agents/gravity-workflow/observability/live_state.json`) en validant que `state_path` finit par `live_state.json`, et renvoie `idle` (`available: false`) si absent/corrompu.
  - `metrics_provider` lit `$GRAVITY_HOME/metrics/` (`data/history.jsonl`, `active_captures.json`, `ignored.json`, `session_meta.json`), ignore les lignes JSONL corrompues (`warnings`), filtre `audits/agents/` hors `_TEMPLATE.md` / `README.md` (`index_audit` séparé) et ne charge jamais `transcript*.jsonl` brut.
  - `CallToolResult` reste largement sous le plafond `1 MiB` (payloads paginés, défaut 100 sessions, max 500).
- **Design system & sécurité frontend (`widget_html.py`) :** réutilise la palette sobre graphite/zinc et la hiérarchie 3 espaces de [`2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md`](2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md) (support thème clair/sombre/Nord via variables hôtes, zéro dépendance/CDN, construction DOM exclusivement via `createElement` / `textContent` sans `innerHTML` sur données).
- **Portabilité `mcp_config.json` :** le dépôt garde `"command": "python3"` ; `install.py` et `validate.py --fix-python-cmd` adaptent la copie installée sous Windows vers `python` ou `py -3`.

### 4.4 Plan de tests `unittest` (100 % isolé dans `TemporaryDirectory`)

1. `tests/test_dashboard_providers.py` : tests unitaires de `core_provider`, `workflow_provider`, `metrics_provider` (schéma `v0.5.0` & rétrocompat `v0.4.3`, JSONL corrompus, `active`/`archived`, `audits/agents/`) et `generic_provider` sur `TemporaryDirectory`.
2. `tests/test_mcp_server.py` : requêtes JSON-RPC stdio (`initialize`, `tools/list`, `resources/read` `ui://gravity/dashboard.html`, `open_gravity_dashboard({})`, `gravity_get_*` avec `since_signature`, vérification `visibility: ["app"]` et taille `< 1 MiB`).
3. `tests/test_validate.py` & `tests/test_install.py` : validation `mcp_config.json`, rejet d'import non whitelisté, adaptation Windows `--fix-python-cmd`, permission `0755` POSIX.

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md) et les fiches des 4 autres modules :

- **`gravity` (dépôt principal — cible `v0.3.0`) :** ajout de `plugin/mcp_config.json`, `plugin/mcp/`, `plugin/dashboard/`, mise à jour `validate.py` (`ALLOWED_LOCAL_MODULES`, `REQUIRED_DIRS`, `--fix-python-cmd`), `install.py` (`EXEC_SCRIPTS` + adaptation Windows), `SKILL.md`, `docs/{architecture,roadmap}.md`, `README.md`, `CHANGELOG.md`. Manifeste `plugin.json` strictement à 9 champs sans BOM.
- **`gravity-workflow` :** aucune modification en Lot 1 ; dépréciation puis retrait de `live-widget` (`4789`) en Lot 2 après validation terrain.
- **`gravity-metrics` :** aucune rupture en Lot 1 (`open_metrics_dashboard` et actions `archive`/`remove` conservées) ; format `history.jsonl` lu tel quel.
- **`gravity-bridge` & `gravity-architect` :** découverts automatiquement via `generic_provider` en Lot 1, intégrés en Lot 2 (SQLite `?mode=ro`, `ECOSYSTEM.md`/`audits/code/`).
- **Invariants transverses :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict, zéro fichier écrit dans les workspaces utilisateur, legacy lecture seule stricte, branche `dev`.

---

## 6. Découpage en lots & futurs handoffs

> **Séquencement :** cette spec s'exécute en **Phase 4/6** après stabilisation CLI (`Phase 1`), principes/init (`Phase 2`) et signaux/tokens (`Phase 3`).

1. **Lot 1A (`gravity`) — Socle providers (`core`, `generic`, `workflow`, `metrics`) & tests isolés :**
   - `plugin/dashboard/` complet + tests unitaires `TemporaryDirectory`.
2. **Lot 1B (`gravity`) — Serveur MCP App stdio, UI HTML/SVG & intégration `install`/`validate`/`docs` :**
   - `plugin/mcp_config.json`, `plugin/mcp/{server,widget_html}.py`, `validate.py`, `install.py`, `SKILL.md` (`/gravity dashboard`), `docs/{architecture,roadmap}.md`, `CHANGELOG.md`.
3. **Lot 2 (`gravity`, puis `gravity-workflow`) — `Bridge`, `Architect`, retrait `4789` & bilan `metrics` :**
   - `bridge_provider.py` (`?mode=ro`), `architect_provider.py`, dépréciation/retrait du sidecar `4789` de `gravity-workflow`, évaluation finale de convergence `gravity-metrics`.
