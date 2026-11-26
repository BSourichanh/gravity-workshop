# Gravity Architect & Gravity Core — Découverte autonome d'ateliers (registre ateliers.json & sélecteur dashboard)

- **Date :** 2026-11-24
- **Statut :** `done` *(archivé — livré sur `dev` : `gravity-architect` `b58f555` & `gravity` `d173bd4`, installés localement)*
- **Projets impactés :** `gravity-architect` | `gravity`
- **Handoffs :** [`2026-11-24-gravity-architect-atelier-discovery.md`](../../handoffs/archive/2026-11-24-gravity-architect-atelier-discovery.md) · [`2026-11-24-gravity-atelier-discovery.md`](../../handoffs/archive/2026-11-24-gravity-atelier-discovery.md)

---

## 1. Problème & Critères de succès
Le serveur MCP global `gravity_dashboard` (exécuté sans workspace courant ni environnement spécifique) résout l'atelier Gravity Architect via `plugin/dashboard/providers/architect_provider.py:_resolve_atelier_root()`. Lorsque `$GRAVITY_ARCHITECT_WORKSPACE` et `$GRAVITY_ARCHITECT_HOME` ne sont pas exportés et que Gravity Bridge est inactif (`$GRAVITY_HOME/bridge/bridge.db` absent), la fonction retombe sur `<architect_home>` (`~/.gemini/gravity/architect/`, vide par défaut) et retourne `Architect: atelier non détecté`, même après `/gravity-architect init` ou `/gravity-architect sync` dans un atelier valide (`ECOSYSTEM.md` + `projects.json`). Par ailleurs, `open_gravity_dashboard(ws=...)` ne transmet `ws` qu'au provider `workflow`, et l'onglet Architect n'offre aucun sélecteur pour basculer entre plusieurs ateliers.

**Critères de succès :**
1. Tout atelier initialisé ou synchronisé (hors `--check`/`dry_run` et hors `--discover`) via `gravity-architect` s'enregistre automatiquement sous `<architect_home>/ateliers.json` (`$GRAVITY_ARCHITECT_HOME` > `$GRAVITY_HOME/architect` > `~/.gemini/gravity/architect/ateliers.json`), avec zéro fichier créé dans le workspace cible.
2. `/gravity dashboard` et l'entrée `Plugins -> Gravity` (0 token interactif) détectent automatiquement l'atelier le plus récent via `discovery_source="architect_registry"`, sans Gravity Bridge actif ni variable d'environnement manuelle.
3. Lorsque au moins un atelier valide est connu (registre Architect et/ou Bridge), l'onglet Architect affiche un sélecteur `<select id="g-arch-ws">` permettant de basculer d'un atelier à l'autre à la volée (0 token LLM).
4. `open_gravity_dashboard(ws=...)` exploite `ws` en indice (`discovery_source="ws_hint"`) uniquement si `ws` est un dossier non symlink contenant `ECOSYSTEM.md` et `projects.json` (ignore silencieusement un dépôt produit).
5. Zéro import Python croisé entre `gravity` et `gravity-architect`, rétrocompatibilité complète (`bridge_discovery` et `module_home` préservés), et isolation totale des tests (`GRAVITY_ARCHITECT_SKIP_REGISTRY=1` / `TemporaryDirectory`, zéro écriture dans `~/.gemini/`).

---

## 2. Capacités existantes vérifiées
- **Précédent éprouvé dans l'écosystème (`gravity-workflow` <-> `gravity`) :** `gravity-workflow/plugin/observability/state_writer.py` maintient `<workflow_home>/live_workspaces.json` (écriture atomique, borne `MAX_WORKSPACES=20`, opt-out `GRAVITY_WORKFLOW_SKIP_REGISTRY=1`), lu en lecture seule par `gravity/plugin/dashboard/providers/workflow_provider.py` et exposé dans l'UI via `<select id="g-wf-ws">`.
- **Socle `gravity-architect` (`v0.5.1`) :** `plugin/core/io_utils.py` dispose déjà de `default_architect_home()` (`$GRAVITY_ARCHITECT_HOME` > `$GRAVITY_HOME/architect` > `~/.gemini/gravity/architect`) et de `write_utf8()` atomique (`NamedTemporaryFile` + `os.replace`) ; `config/module.json` déclare déjà `"storage": {"subdir": "architect", "env_override": "GRAVITY_ARCHITECT_HOME"}`.
- **Socle `gravity` (`v0.3.0`) :** `architect_provider.py` dispose déjà de `resolve_module_home("architect", ...)`, `_has_atelier_markers()`, `read_json_ro()`, `stat_token()`, `short_digest()`, et les 8 outils MCP (`open_gravity_dashboard` + `gravity_get_*`) couvrent déjà le besoin sans ajouter de nouvel outil. Ce registre centralisé correspond à la cible prévue dès la spec d'origine [`specs/archive/2026-11-23-gravity-dashboard-sidecar.md`](2026-11-23-gravity-dashboard-sidecar.md) (« `<architect_home>/` + ateliers enregistrés »).

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Paramètre `ws` seul sur `open_gravity_dashboard`** | Changement minime côté `gravity` | Échoue à l'ouverture globale (`Plugins -> Gravity`, sans `ws`) et lorsque l'utilisateur est dans un dépôt produit ; aucun multi-ateliers | Rejetée |
| **B — Registre centralisé `<architect_home>/ateliers.json` (`schema_version: 1`) + `ws_hint` + sélecteur multi-ateliers** | Autonome sans Bridge ni env, symétrique à `live_workspaces.json`, zéro fichier workspace, rétrocompatible | Coordination sur 2 dépôts sans couplage Python (format JSON stable uniquement) | **Retenue** |
| **C — Scan disque automatique (`..`, dossiers utilisateur) par le serveur MCP** | Aucune écriture côté Architect | Lent, non portable, viole le principe de non-scan hors périmètre explicite | Rejetée |

---

## 4. Architecture retenue

### 4.1 Contrat partagé `<architect_home>/ateliers.json` (`schema_version: 1`)
Fichier JSON UTF-8 sans BOM, fins de ligne LF, écrit atomiquement sous `default_architect_home() / "ateliers.json"` :

```json
{
  "schema_version": 1,
  "ateliers": [
    {
      "workspace_path": "<canonical-workspace-path>",
      "workspace_name": "Gravity Studio",
      "updated_at": "2026-11-24T09:50:00Z"
    }
  ]
}
```

- **Plafond :** `MAX_REGISTERED_ATELIERS = 20`.
- **Déduplication cross-OS :** clé canonique calculée via `os.path.normcase(str(Path(p).expanduser().resolve()))`.
- **Ordre MRU :** l'atelier nouvellement initialisé/ajouté/synchronisé est inséré en index `0`, avec `updated_at` au format UTC ISO-8601 `%Y-%m-%dT%H:%M:%SZ`.
- **Nettoyage paresseux (écriture) :** filtrer les entrées existantes pour ne conserver que les dossiers réels (non symlinks) possédant encore `projects.json` et `ECOSYSTEM.md`.
- **Comportement fail-closed / fail-safe :**
  - Côté écriture : refuser silencieusement (`return False`) si `GRAVITY_ARCHITECT_SKIP_REGISTRY=1`, si `workspace_root` est un symlink ou n'est pas un dossier valide contenant `projects.json` et `ECOSYSTEM.md`, ou si `ateliers.json` (ou un parent) est un symlink ; absorber toute `OSError` / erreur JSON afin de ne jamais faire échouer `init_workspace()` ni `run_sync()`.
  - Côté écriture sèche : **jamais écrit** sur `sync_tracking.py --check` (`dry_run=True`) ni `init_workspace.py --discover`.
  - Côté lecture (`gravity`) : lecture seule stricte (`read_json_ro`), rejet de symlink, validation `_has_atelier_markers(candidate, require_both=True)`, tri par `updated_at` décroissant, warnings tolérants si JSON invalide.
- **Note sécurité CLI (`gravity-architect`) :** `resolve_workspace_root()` dans `plugin/core/io_utils.py` conserve strictement sa précédence actuelle et **ne lit jamais `ateliers.json`**, afin de garantir l'absence de synchronisation accidentelle sur un mauvais atelier lorsqu'une commande est lancée depuis un dépôt produit.

### 4.2 Lot 1 (`gravity-architect`) — Écriture du registre
1. **`plugin/core/io_utils.py` (`538 L`, budget dur `<= 650 L`) :**
   - Ajouter `ATELIERS_REGISTRY_FILENAME = "ateliers.json"` et `MAX_REGISTERED_ATELIERS = 20`.
   - Ajouter `resolve_ateliers_registry_path(architect_home: Path | None = None, env: dict[str, str] | None = None, home_dir: Path | None = None) -> Path`.
   - Ajouter `register_atelier(workspace_root: Path, *, workspace_name: str = "", architect_home: Path | None = None, env: dict[str, str] | None = None, home_dir: Path | None = None) -> bool` : vérifie l'opt-out env, vérifie le dossier cible et ses marqueurs (`projects.json` + `ECOSYSTEM.md`), lit `workspace_name` depuis `projects.json` si vide, purge les entrées obsolètes, déduplique MRU, tronque à `20` et écrit atomiquement via `write_utf8()`.
2. **`plugin/scripts/init_workspace.py` (`359 L`, budget `<= 450 L`) :**
   - Importer/ré-exporter `register_atelier` depuis `core.io_utils`.
   - En fin de `init_workspace()` : si `projects.json` existait déjà (`"projects.json" in skipped`) et que `--name` n'a pas été passé explicitement, passer `workspace_name=""` à `register_atelier(ws_root, workspace_name=...)` afin que `register_atelier()` lise et préserve le `workspace_name` existant dans `projects.json` au lieu de l'écraser par le défaut `"Mon Atelier Projets"`. Dans le cas d'une création initiale ou d'un `--name` explicite, passer `workspace_name=name`.
   - Appeler `register_atelier(ws_root, workspace_name=str(cfg.get("workspace_name") or ""))` en fin de `add_projects_to_workspace()`. Ne rien enregistrer sur `--discover`.
3. **`plugin/scripts/sync_tracking.py` (`239 L`, budget dur `<= 250 L`) :**
   - Importer/ré-exporter `register_atelier` depuis `core.io_utils` et l'appeler dans `if not dry_run:` juste après `_persist_sync_outputs(...)` (en passant `workspace_name=str(cfg.get("workspace_name") or "")`), en restant strictement sous `250 L`.
4. **`plugin/scripts/validate.py` :**
   - Dans `_run_e2e_dry_run()`, isoler `env["GRAVITY_ARCHITECT_HOME"] = str(tmp_path / "architect-home")` et vérifier la création de `ateliers.json` après `init_workspace.py`, ainsi que son immutabilité après `sync_tracking.py --check`.
5. **Documentation & Tests :**
   - Mettre à jour `README.md`, `plugin/README.md`, une mention courte dans `plugin/skills/gravity-architect/SKILL.md` (`<= 6 000 o`), et `CHANGELOG.md` (`## [Unreleased]`). Ne pas modifier `plugin/rules/AGENTS.md` (`513 o`, plafond strict `test_core_structure.py`) ni `plugin/plugin.json` (`0.5.1`).
   - Isoler les tests existants de `tests/test_init_and_install.py` et `tests/test_sync_tracking.py` via `GRAVITY_ARCHITECT_HOME` temporaire / `GRAVITY_ARCHITECT_SKIP_REGISTRY=1` et ajouter les cas unitaires de `register_atelier` et `dry_run=True`.

### 4.3 Lot 2 (`gravity`) — Découverte multi-sources & sélecteur UI
1. **`plugin/dashboard/providers/architect_provider.py` :**
   - Ajouter `_load_registered_ateliers_ro()` / `_discover_from_registry_ro()` lisant `<architect_home>/ateliers.json` en lecture seule stricte et `_list_bridge_ateliers_ro()` (extrait de `_discover_from_bridge_ro()`).
   - Étendre `_resolve_atelier_root()` avec la précédence stricte à 9 niveaux :
     1. `architect_workspace` (arg Python) -> `"arg_workspace"`
     2. `atelier` (sélection UI/MCP non vide : validation fail-closed contre `_has_atelier_markers(cand, require_both=True)` ou liste connue ; si invalide/inexistant/symlink : ajouter un warning explicite et marquer `available=False` sans lecture arbitraire) -> `"selected_atelier"`
     3. `$GRAVITY_ARCHITECT_WORKSPACE` -> `"env_workspace"`
     4. `architect_home` (si marqueurs présents) -> `"architect_home"`
     5. `$GRAVITY_ARCHITECT_HOME` (si marqueurs présents) -> `"env_architect_home"`
     6. `ws` (indice issu de `open_gravity_dashboard(ws=...)` uniquement si dossier non symlink avec `ECOSYSTEM.md` + `projects.json`) -> `"ws_hint"`
     7. `<architect_home>/ateliers.json` -> `"architect_registry"`
     8. `bridge.db` -> `"bridge_discovery"`
     9. Repli `architect_home` / `resolve_module_home("architect", ...)` -> `"module_home"`
   - Exposer `"ateliers"` dans le payload : liste dédupliquée (`workspace_path`, `workspace_name`, `updated_at`, `source`) agrégeant registre + Bridge + atelier actif s'il est valide.
   - Mettre à jour `get_architect_state(since_signature="", *, atelier="", ws="", ...)` (rétrocompatible) et inclure `stat_token(ateliers_reg_path)` ainsi que les chemins connus dans `short_digest(...)`.
2. **`plugin/dashboard/api.py` & `plugin/mcp/server.py` :**
   - Ajouter la propriété optionnelle `atelier` sur `open_gravity_dashboard` et `gravity_get_architect_state` (conserver strictement les 8 outils `EXPECTED_MCP_TOOLS`).
   - Ajouter également la propriété optionnelle `ws` (`string`) sur `gravity_get_architect_state` et la transmettre via `_handle_get_architect_state` à `api.get_architect_state(ws=ws, ...)` ; mettre à jour la description de `ws` sur `open_gravity_dashboard` (Workflow Live + `ws_hint` Architect).
   - Transmettre `atelier` et `ws` à `api.get_architect_state(...)` et `api.build_initial_summary(...)` ; exposer `initial_atelier` dans `structuredContent`.
3. **`plugin/mcp/ui/app_js.py` & `plugin/mcp/ui/views_js.py` :**
   - Ajouter `state.selectedAtelier`, écouter `change` sur `#g-arch-ws`, transmettre `atelier` et `ws: state.selectedWs || ""` dans `loadArchitectState()` vers `gravity_get_architect_state` et rafraîchir le payload (conserve un atelier détecté via `ws_hint` au clic « Rafraîchir »).
   - Afficher `<select id="g-arch-ws" class="select">` dans `renderArchitectView` dès que `(arch.ateliers || []).length >= 1` (symétrique à `#g-wf-ws`).
   - Enrichir l'état vide (`!arch.available`) pour rappeler `/gravity-architect init`, `/gravity-architect sync` ou `$GRAVITY_ARCHITECT_WORKSPACE` (0 `innerHTML`, 0 URL `http(s)://`, `< 200 KiB` HTML).
4. **Skill, Doctor (`init_env.py`), Documentation & Tests :**
   - Mettre à jour `plugin/skills/gravity/SKILL.md` : `/gravity dashboard` appelle directement `open_gravity_dashboard(ws="<Active Workspace>")` ; réserver `init_env.py --dashboard` au dépannage.
   - Mettre à jour `plugin/scripts/init_env.py` (`/gravity doctor` / `--check`) : ajouter une liste `warnings` non bloquante (`exit 0` conservé, zéro import croisé, lecture seule stricte) signalant `<architect_home>/ateliers.json` absent/vide si `gravity-architect` est installé et `<bridge_home>/bridge.db` absente si `gravity-bridge` est installé.
   - Mettre à jour `README.md`, `plugin/README.md`, `docs/troubleshooting-and-lifecycle.md` (`<= 15 360 o`), `CHANGELOG.md` (`## [Unreleased]`). Ne pas bumper `plugin/plugin.json` (`0.3.0`) ni dépasser `rules/AGENTS.md <= 600 o`.
   - Étendre `tests/test_dashboard_providers.py`, `tests/test_mcp_server.py` et `tests/test_init_env.py` pour couvrir les 9 niveaux de précédence, le fail-closed sur `selected_atelier`, `ws_hint` (y compris rafraîchissement via `gravity_get_architect_state(ws=...)`), `ateliers.json` corrompu/symlink, `since_signature`, les warnings `doctor`, et la présence de `#g-arch-ws` dans le HTML.
   - Corriger `tests/test_install.py` (`test_exec_scripts_and_windows_python_cmd_adaptation`) en mockant `USERPROFILE` / `Path.home()` lorsque `install.os.name` est patché à `"nt"` afin de passer sur Linux et Windows.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md) et [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md).
- Invariants respectés : `100 %` stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro fichier workspace dans les dépôts suivis, zéro `shell=True`, zéro import croisé, budgets stricts respectés (`io_utils.py <= 650 L`, `sync_tracking.py <= 250 L`, `init_workspace.py <= 450 L`, `gravity-architect/plugin/rules/AGENTS.md <= 513 o`, `SKILL.md <= 6 000 o`, `gravity/docs/*.md <= 15 360 o`, MCP HTML `< 200 KiB`, payload `< 450 KiB`).
- Indépendance des lots : les deux lots communiquent exclusivement via le contrat passif JSON `ateliers.json` et restent livrables dans n'importe quel ordre (ordre recommandé : Lot 1 `gravity-architect` puis Lot 2 `gravity`).

---

## 6. Découpage en handoffs
1. [`2026-11-24-gravity-architect-atelier-discovery.md`](../../handoffs/archive/2026-11-24-gravity-architect-atelier-discovery.md) — *Registre centralisé `ateliers.json` lors de `init_workspace`, `add_projects_to_workspace` et `run_sync` (non dry-run), validation et tests.*
2. [`2026-11-24-gravity-atelier-discovery.md`](../../handoffs/archive/2026-11-24-gravity-atelier-discovery.md) — *Découverte `architect_registry` + `ws_hint`, sélection `atelier` fail-closed, sélecteur UI `#g-arch-ws`, docs et tests.*
