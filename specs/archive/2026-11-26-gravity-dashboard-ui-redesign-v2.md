# Refonte complète UI/UX du Dashboard Unifié Gravity (`v2`)

- **Date :** 2026-11-26
- **Statut :** `done`
- **Projets impactés :** `gravity`
- **Tasks :**
  - [`2026-11-26-w1-gravity-dashboard-providers-fix.md`](../tasks/archive/2026-11-26-w1-gravity-dashboard-providers-fix.md) *(Vague 1 — Correctifs providers Live, Architect, Metrics & ordre onglets)*
  - [`2026-11-26-w2-gravity-dashboard-ui-core-and-live.md`](../tasks/archive/2026-11-26-w2-gravity-dashboard-ui-core-and-live.md) *(Vague 2 — Design system adaptatif, contrôleur anti-race, arbre agents & vue Session)*
  - [`2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md`](../tasks/archive/2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md) *(Vague 3 — Vues Projets/Vagues, Historique/Slide-over, Système & tests)*

---

## 1. Problème & Critères de succès

### Problème observé
L'audit lecture seule du dashboard unifié `open_gravity_dashboard` (`../gravity`, bundle actuel `140 223 o` / plafond `150 KiB`) met en évidence deux ruptures majeures :
1. **Suivi de session non fluide et bogué :**
   - `live_provider.py` coupe à 1 seule session (`MAX_ROOT_SESSIONS = 25` inutilisé), rendant le sélecteur multi-session inopérant.
   - `app_js.py` reconstruit intégralement le DOM toutes les 2 s (`clearNode(root)`), cassant la sélection de texte, le scroll interne et les panneaux dépliés, tout en partageant un verrou `pollInFlight` unique qui peut bloquer un changement d'onglet sur `Chargement...`.
   - `workflow_provider.py` remonte un bloc `Progression du workflow : Étape idle · 0/8` parasite sur un workspace arbitraire.
   - En panneau latéral (`aux_pane`), `displayMode` est ignoré, ~1 200 px de KPIs précèdent le premier agent, et le détail d'une session s'ouvre hors viewport tout en bas.
2. **Incohérence Projet ↔ Session ↔ Agents :**
   - `live_tree.py` calcule la hiérarchie complète (`parent_id`, `depth`, `children_count`), mais l'UI l'aplatit en grilles par statut (En direct) ou `<details>` plats (Métriques) sans inspecteur par agent.
   - Sous Windows, `_normalize_repo_name` et `_classify_workspace_kind` sont sensibles à la casse et classent des sous-dossiers (`projects`, `providers`) comme dépôts `code` au lieu de l'`atelier` `gravity-studio`.
   - `architect_provider.py` ignore `default_dev_branch`, la table projets d'`ECOSYSTEM.md` (release/dev/WIP) et les métadonnées des `tasks/*.md` (`Vague`, `Dépendances`, `Profil workflow`, `Spec source`).
   - Le filtre projet de `Métriques` ne filtre que sur `project` racine (`gravity-studio` sur 7/7 sessions) au lieu des dépôts touchés (`workspace_share_pct`), sans aucune navigation croisée Projet ↔ Sessions ↔ Agents.

### Critères de succès mesurables
1. **Navigation 4 vues liées :** `Session` (`live`) → `Projets` (`architect`) → `Historique` (`metrics`) → `Système` (`overview`, discret) + onglets OCP génériques, avec navigation croisée bidirectionnelle Projet ↔ Sessions ↔ Agents.
2. **Visualisation agents unifiée :** composant hybride **Arbre hiérarchique pliable + Mini-frise durée/parallélisme + Inspecteur d'agent** (outils, erreurs, messages filtrés), partagé entre `Session` (`live`) et le détail `Historique` (`metrics`).
3. **Fluidité & ergonomie adaptative :** verrous async par canal (`inflight`), patch DOM incrémental sans perte de sélection/scroll, horloge de fraîcheur légère (1 s), tiroir **slide-over** (`Esc`) pour détails sessions/audits, layout compact `aux_pane` affichant l'arbre d'agents au-dessus de la ligne de flottaison.
4. **Données exactes :** multi-sessions Live actives/récentes (`<= 25`), classification Windows/atelier exacte, vagues/tasks/git `Projets` complets, filtre `Historique` par dépôt touché (`workspaces`).
5. **Contraintes & budget :** 100 % stdlib Python 3.10+, UTF-8 LF, `EXPECTED_MCP_TOOLS = 10` préservés, 0 `innerHTML` / `http(s)://` / `window.confirm|alert|prompt`, bundle HTML **`< 150 KiB`**, 100 % tests & `validate.py --strict` + `agy plugin validate` verts.

---

## 2. Capacités existantes vérifiées

| Brique | État vérifié dans `../gravity` | Réutilisation / Evolution |
|---|---|---|
| **Arbre BFS & anti-cycle** | `live_tree.py::discover_live_tree` calcule déjà `parent_id`, `depth`, `source`, `spawn_step`, `clean_termination`, `error_steps`, `duration_s`, `last_ts`. | Compléter `live_provider.py` avec `started_at` (`first_ts`), bornes session (`session_started_at`, `session_last_ts`) et `MAX_RECENT_EVENTS = 80` pour alimenter Arbre + Frise + Inspecteur sans nouveau parser. |
| **Détail session Historique** | `metrics_provider.py::get_session_detail` retourne déjà `agents[]` avec `parent_id`, `depth`, `started_at`, `ended_at`, `duration_s`, `workspace`, `workspace_kind`, `error_steps`. | Réutiliser directement le composant JS Arbre + Frise + Inspecteur dans le slide-over `Historique`. |
| **Contrats MCP SEP-1865** | `server.py` + `tools_schema.py` exposent 10 outils (`open_gravity_dashboard` + 9 outils `["app"]`). | Aucun changement de nom ou nombre d'outils (`EXPECTED_MCP_TOOLS = 10` inchangé). |

---

## 3. Options & Arbitrage

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **Navigation** | **4 vues liées** (`Session`, `Projets`, `Historique`, `Système` discret) + cross-links. | Fusion `Session + Projets` en un seul écran surchargé en `aux_pane` ; ou maintien de l'ordre/cloisonnement actuel. |
| **Agents** | **Arbre parent → enfants + Mini-frise + Inspecteur latéral**. | Liste plate par statut ; ou Gantt pur sans hiérarchie. |
| **Densité & Détails** | **Moderne adaptatif (IDE/Linear)** : topbar 1 ligne sans doublons, **slide-over** pour détails/audits, compact `aux_pane`. | Ultra-dense multi-tableaux ; ou drawer empilé en bas de page. |
| **Périmètre** | **Refonte UI complète + correctifs ciblés `providers/*` dans `gravity`**. | UI seule (laisse bugs multi-session & Windows en place) ; ou couplage inter-dépôts. |

---

## 4. Architecture retenue

### 4.1 Backend ciblé (`plugin/dashboard/providers/`)
- **`__init__.py` :** ordre des onglets `["live", "architect", "metrics", "overview", *generic]` et libellés `Session`, `Projets`, `Historique`, `Système`.
- **`live_provider.py` :**
  - `_normalize_repo_name` : comparaison de chemins insensible à la casse (`casefold()` sous Windows) et `_REPO_MARKER_RE` enrichi (`tracking`, `dashboard`, `templates`, `archives`).
  - `_classify_workspace_kind` : ne plus classer tout `root_ws` arbitraire en `"atelier"` — réserver `"atelier"` à `gravity-studio`/`*-studio` ou à la présence réelle de `projects.json`/`specs/`.
  - `_discover_brain_sessions` : retourner jusqu'à `MAX_ROOT_SESSIONS = 25` sessions racines (actives/capturées + récentes `<= LIVE_RECENT_WINDOW_S`), triées par capture active puis fraîcheur.
  - `_build_agent_entry` & `get_live_session_state` : exposer `started_at`, `session_started_at`, `session_last_ts`, `MAX_RECENT_EVENTS = 80`, et appeler `get_workflow_state` **après** résolution du workspace réel de la session + exposer `wf.is_active` (`stage not in ("", "idle")`).
- **`architect_provider.py` :**
  - `_read_projects_ro` : lire `default_dev_branch` (fallback `dev_branch`), `role`, et enrichir depuis la table `ECOSYSTEM.md` (`release_main`, `dev_status`, `installed_version`, `wip_status`) + compteurs `specs_count`, `tasks_count`, `audits_count`.
  - `_scan_flat_artifacts_ro` : parser `Vague`, `Dépendances`, `Profil workflow`, `Spec source`, `Branche attendue`, `statut` normalisé ; exposer `waves_summary` dans `get_architect_state`.
- **`metrics_provider.py` :**
  - Exposer `workspaces` (liste globale distincte des dépôts vus dans `project` + `workspace_share_pct`).
  - Étendre le filtre `project` pour matcher soit `rec["project"]`, soit une clé présente dans `rec["workspace_share_pct"]`.

### 4.2 Frontend MCP App (`plugin/mcp/ui/`)
- **Budget strict `< 150 KiB`** (~120–135 KiB visés par factorisation CSS/DOM helpers, suppression du SVG Architect redondant et du code mort `renderWorkflowView` / `fmtPct` dupliqué).
- **`styles.py` :** tokens SEP-1865 (`--color-*`, `--font-sans`), layout topbar 1 ligne (`.nav-main` + `.nav-sys` discret à droite), mode `data-layout="compact|wide"` (`aux_pane` vs `global`), composants `.tree-row` / `.tree-indent` / `.gantt-mini`, `.inspector-pane`, `.slide-over`, `.proj-grid`, `.wave-group`.
- **`app_js.py` :**
  - Verrous indépendants `state.inflight[channel]` + compteur de séquence `state.reqSeq[channel]` (plus de blocage inter-onglets).
  - Shell persistant (`.topbar`, `#g-content`, `#g-slideover`) : seul `#g-content` ou le corps de vue est patché de manière ciblée sans réinitialiser la sélection texte ni le scroll ; timer 1 s mettant à jour uniquement `[data-freshness]` (`textContent`).
  - `applyHostContext` + `ResizeObserver` : détection `displayMode` / largeur pour piloter `data-layout` (`compact` `< 680px` ou `aux_pane`, `wide` `>= 860px`).
  - Navigation croisée `navigateTo(view, patchState)` (`Projet → Historique filtré`, `Session → Projets`, `Task → openMarkdownFile`).
- **`charts_js.py` :** helpers DOM factorisés (`el`, `badge`, `kv`), composant unifié `buildAgentHierarchy` + `renderAgentTree` + `renderTimelineBar` (connecteurs profondeur, pliage par branche, barre temporelle relative, sélection d'agent).
- **`live_views_js.py` :** vue **Session** : barre session compacte (sélecteur multi-sessions, statut capture, CTA `Enregistrer/Mettre à jour`, lien `Projets`), bandeau workflow affiché uniquement si `wf.is_active`, bande KPI 1 ligne (ultra-compacte en `aux_pane`), split **Arbre + Frise** / **Inspecteur d'agent** (métriques agent + événements filtrés par `agent_id` ou global).
- **`views_js.py` :** vue **Projets** (cartes dépôts Git/WIP/vagues/specs/audits + cross-links Historique, sous-onglets `Vagues & Tasks`, `Spécifications`, `Audits Code`) + vue **Système** épurée + `renderModuleView` OCP.
- **`metrics_views_js.py` :** vue **Historique** (filtre par dépôt touché `workspaces`, recherche texte, 2 sous-vues claires `Sessions` | `Synthèse & Audits`, cartes sessions enrichies agents/profondeur/dépôts/phase, comparateur A/B, et **slide-over** pour Détail Session réutilisant `renderAgentTree` + Inspecteur et lecteur `Audits Agents`).

### 4.3 Plan de tests & validation
- `tests/test_dashboard_providers.py` : ordre onglets, `workspaces` + filtrage `workspace_share_pct`, métadonnées `vague`/`dependencies`/`workflow_profile`/`ECOSYSTEM.md` dans Architect.
- `tests/test_live_and_metrics_actions.py` : multi-sessions `live_provider`, normalisation Windows insensible à la casse + classification `code` vs `atelier`, champs `started_at` / `session_started_at`, `workflow.is_active`.
- `tests/test_ui_live_and_charts.py` & `tests/test_mcp_server.py` : validation `< 150 KiB`, 0 motif interdit, `node --check`, tests DOM Node.js sur l'arbre agents, le slide-over, les cross-links et les vues `Session` / `Projets` / `Historique`.
- Clôture : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin --strict`, `python -m unittest discover -s tests -p "test_*.py" -v`.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) :
  - **Branche `dev`**, **100 % Python 3.10+ stdlib**, **UTF-8 sans BOM**, **LF `\n`**.
  - **Zéro dépendance codée en dur** vers les modules compagnons côté backend (lecture RO sur `$GRAVITY_HOME/<module>/` et délégation CLI existante `gravity_metrics_action`).
  - **Contrats MCP inchangés** (`EXPECTED_MCP_TOOLS = 10`, `ui://gravity/dashboard.html`, `prefersBorder: False`, `visibility: ["app"]`).
  - **Sécurité frontend :** 0 `innerHTML`, 0 `http://`/`https://`, 0 `window.confirm|alert|prompt`.

---

## 6. Découpage en tasks (vagues)

1. [`2026-11-26-w1-gravity-dashboard-providers-fix.md`](../tasks/2026-11-26-w1-gravity-dashboard-providers-fix.md) — *Vague 1 — Correctifs providers Live, Architect, Metrics & ordre onglets (`<= 4` fichiers code).*
2. [`2026-11-26-w2-gravity-dashboard-ui-core-and-live.md`](../tasks/2026-11-26-w2-gravity-dashboard-ui-core-and-live.md) — *Vague 2 — Design system adaptatif, contrôleur anti-race, arbre agents & vue Session (`<= 4` fichiers code).*
3. [`2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md`](../tasks/2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md) — *Vague 3 — Vues Projets/Vagues, Historique/Slide-over, Système, tests & `CHANGELOG.md` (`<= 2` fichiers code).*
