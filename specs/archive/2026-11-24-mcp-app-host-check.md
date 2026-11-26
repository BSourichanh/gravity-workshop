# Détection hôte MCP Apps (`initialize`, `/gravity doctor` & dépannage)

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity` | `gravity-metrics`
- **Handoffs :** [`2026-11-24-gravity-mcp-app-host-check.md`](../../handoffs/archive/2026-11-24-gravity-mcp-app-host-check.md) · [`2026-11-24-gravity-metrics-mcp-app-host-check.md`](../../handoffs/archive/2026-11-24-gravity-metrics-mcp-app-host-check.md)

---

## 1. Problème & Critères de succès

Lors d'une session réelle sur Linux avec **Antigravity App `2.33.0`** (Snap), les serveurs MCP `gravity_dashboard` et `gravity-metrics_dashboard` répondaient sans erreur, mais aucun panneau graphique n'apparaissait dans la barre latérale gauche (`global`) ni dans le menu `+` du panneau droit (`aux_pane`), car le rendu **MCP Apps** requiert **Antigravity App `v2.34.0+`**. Trois angles morts ont rendu ce problème silencieux :

1. **Handshake `initialize` ignoré :** `gravity/plugin/mcp/server.py` et `gravity-metrics/plugin/mcp/server.py` ignorent `params.capabilities` et `params.clientInfo` ; sur un client texte seul (`Antigravity < 2.34.0`, CLI `agy`, IDE sans MCP Apps), `open_gravity_dashboard` / `open_metrics_dashboard` renvoient un succès banal et le modèle annonce à tort que l'interface est ouverte.
2. **Diagnostic CLI aveugle à la version hôte :** `gravity/plugin/scripts/init_env.py` (`--check` / `--dashboard`) signale `Doctor: ok` sans vérifier si la version locale d'Antigravity App satisfait le prérequis `>= 2.34.0`.
3. **Tableau de dépannage muet sur ce symptôme :** `gravity/docs/troubleshooting-and-lifecycle.md` ne couvre pas le cas « dashboard absent de la barre latérale gauche et du menu `+` ».

**Critères de succès :**
1. Lorsque `initialize` fournit un objet `capabilities` explicite (avec `clientInfo` ou capacités non vides) **sans** capacité MCP Apps UI — ou un `clientInfo` Antigravity App de version `< 2.34.0` — `open_gravity_dashboard` et `open_metrics_dashboard` ajoutent un avertissement explicite `[WARN UI]` au texte retourné (`content[0].text`), sans échec ni régression sur les tests existants.
2. Lorsque le client annonce une capacité MCP Apps UI (Antigravity `>= 2.34.0`) ou que `initialize` n'a pas été envoyé (appels unitaires directs), **zéro faux positif** n'est émis.
3. `init_env.py --check` (`/gravity doctor`) et `init_env.py --dashboard` détectent en *best-effort* (non bloquant, sans jamais lancer de binaire GUI Electron) une version Antigravity App `< 2.34.0` (Snap / Debian) et affichent un `[WARN]` actionnable avec la commande de mise à jour.
4. `gravity/docs/troubleshooting-and-lifecycle.md` documente ce symptôme et sa résolution, sans conflit avec le lot `2026-11-24-onboarding-empty-workspace-ui-labels.md`.

---

## 2. Capacités existantes vérifiées

- **Protocole MCP Apps (SEP-1865 / Antigravity `v2.34.0+`) :** l'hôte graphique annonce sa capacité UI durant `initialize` via `params.capabilities.extensions["io.modelcontextprotocol/ui"]` (et éventuellement `experimental` ou `com.google.antigravity/ui`), et transmet `params.clientInfo`.
- **`gravity` (`d173bd4`) :** `plugin/scripts/init_env.py` possède déjà `_collect_doctor_warnings()` (warnings non bloquants, exit code `0`) et `_run_dashboard_diagnostic()` / `_print_dashboard_report()` ; `plugin/mcp/server.py` centralise `handle_jsonrpc_message()`.
- **`gravity-metrics` (`549ca0c`) :** `plugin/mcp/server.py` partage la même architecture stdio JSON-RPC 2.0 et retourne déjà `summary_txt` dans `_handle_open_metrics_dashboard()`.
- **Isolation avec le lot `ui-labels` (`ready`) :** `2026-11-24-gravity-dashboard-ui-labels.md` et `2026-11-24-gravity-metrics-dashboard-ui-labels.md` ne modifient ni `plugin/mcp/server.py`, ni `plugin/scripts/init_env.py`, ni `docs/troubleshooting-and-lifecycle.md` (zéro conflit fonctionnel).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — 3 garde-fous complémentaires (handshake `initialize` + warning best-effort `init_env.py` + dépannage doc)** | Détection temps réel 100 % portable côté protocole + diagnostic proactif CLI + doc actionnable ; zéro faux positif, zéro dépendance hors stdlib | ~60–90 lignes Python réparties sur `gravity` et `gravity-metrics` + tests unitaires | **Retenue** |
| B — Documentation seule dans le lot `ui-labels` | Zéro code Python à modifier | L'incident reste silencieux à l'exécution ; l'utilisateur doit encore deviner la cause | Rejetée |
| C — Exécuter `antigravity --version` dans `init_env.py` | Tenterait une détection multi-OS directe | **Risque critique :** certains binaires Electron/desktop lancent une fenêtre GUI ou bloquent sur `--version` | Rejetée |

---

## 4. Architecture retenue

### 4.1 Garde-fou 1 — Capacité UI au handshake `initialize` (`gravity` & `gravity-metrics`)

Dans `plugin/mcp/server.py` (chacun autonome, zéro import croisé) :
1. **Constantes & état de session :**
   - `MIN_ANTIGRAVITY_MCP_APP_VERSION = (2, 34, 0)`
   - État de session mémoire `_HOST_CLIENT_STATE: dict[str, Any]` (avec helper `_reset_host_client_state()` pour les tests et paramètre optionnel `session_state: Optional[dict[str, Any]] = None` sur `handle_jsonrpc_message` si pertinent) :
     - `initialized: bool`
     - `ui_supported: Optional[bool]` (`True` | `False` | `None` = inconnu)
     - `client_name: str`
     - `client_version: str`
     - `reason: str`
2. **Règles de classification (`_inspect_client_ui_support(params)`) — anti-faux-positif strict :**
   - Extraire `caps = params.get("capabilities")` et `cinfo = params.get("clientInfo")` (`name`, `version`).
   - **Cas 1 — Capacité UI annoncée (`ui_supported = True`) :** si `isinstance(caps, dict)` et qu'au moins une des clés suivantes est truthy (`dict` non vide ou `True`) :
     - `caps.get("extensions", {}).get("io.modelcontextprotocol/ui")`
     - `caps.get("experimental", {}).get("io.modelcontextprotocol/ui")`
     - `caps.get("extensions", {}).get("com.google.antigravity/ui")`
     - `caps.get("experimental", {}).get("com.google.antigravity/ui")`
     - `caps.get("ui")`
   - **Cas 2 — Version Antigravity App explicitement `< 2.34.0` (`ui_supported = False`) :** si `client_name` évoque `antigravity` (hors `cli`) et que `client_version` est un SemVer `X.Y.Z` strictement inférieur à `(2, 34, 0)`.
   - **Cas 3 — Capacités absentes ou payload minimal synthétique (`ui_supported = None`) :** si `caps` n'est pas un `dict`, ou si `caps == {}` sans `clientInfo` valide → **aucun avertissement** (préserve 100 % des tests unitaires existants).
   - **Cas 4 — Client identifié sans extension MCP Apps (`ui_supported = False`) :** `isinstance(caps, dict)` et (`isinstance(cinfo, dict)` avec `name` non vide OU `len(caps) > 0`), sans aucune des clés UI du Cas 1.
3. **Effet à l'ouverture (`open_gravity_dashboard` / `open_metrics_dashboard`) :**
   - Uniquement si `ui_supported is False` : concaténer au texte `content[0].text` :
     `[WARN UI] Client MCP sans support MCP Apps détecté (<client_desc>) : affichage texte uniquement ; Antigravity App v2.34.0+ requis pour l'interface graphique.`
   - Ne jamais passer `isError` à `True` (le repli texte reste fonctionnel) et ne pas gonfler `structuredContent` (un champ compact optionnel `host_ui` est permis uniquement si `< 200 o`, sinon rester sur `content[0].text` seul pour préserver le contrat UI).

### 4.2 Garde-fou 2 — Détection *best-effort* de version Antigravity App (`gravity/plugin/scripts/init_env.py`)

1. **Constante :** `MIN_ANTIGRAVITY_MCP_APP_VERSION = (2, 34, 0)`.
2. **Helper lecture seule `_detect_antigravity_app_version() -> dict[str, Any]` :**
   - Retourne `{"version": Optional[str], "source": str, "meets_mcp_app_min": Optional[bool], "min_required": "2.34.0", "update_hint": str}`.
   - **Interdiction absolue d'exécuter le binaire `antigravity` directement** (risque Electron GUI).
   - Sondes non graphiques uniquement (`shell=False`, timeout `2.0s`, exceptions avalées → `unknown`) :
     1. Linux Snap (`shutil.which("snap")`) : `["snap", "list", "antigravity"]`, parsing de la colonne version sur la ligne `antigravity` → `source="snap"`, `update_hint="fermer Antigravity App puis exécuter : sudo snap refresh antigravity"`.
     2. Linux Debian/Ubuntu (`shutil.which("dpkg-query")`) : `["dpkg-query", "-W", "-f=${Version}", "antigravity"]` → `source="dpkg"`, `update_hint="sudo apt update && sudo apt upgrade antigravity"`.
     3. Autres plateformes / introuvable → `version=None`, `source="none"`, `meets_mcp_app_min=None`, `update_hint=""`.
   - Parsing SemVer tolérant (`re.search(r"(\d+)\.(\d+)\.(\d+)", raw_ver)`).
3. **Intégration non bloquante :**
   - `_collect_doctor_warnings(..., app_version_info=...)` : si `meets_mcp_app_min is False`, ajouter un `[WARN]` non bloquant (`ok` reste `True`, code retour `0`).
   - `_run_dashboard_diagnostic(...)` / `_print_dashboard_report(...)` : inclure `antigravity_app` dans le payload JSON et afficher 1 ligne `Antigravity   : v<ver> (OK >= 2.34.0)` / `v<ver> [WARN: < 2.34.0, MCP Apps non supportées — <update_hint>]` / `unknown (non détecté ; >= 2.34.0 requis pour MCP Apps)`.
   - Injectabilité : accepter un paramètre optionnel `app_version_detector: Optional[Callable[[], dict[str, Any]]] = None` dans les fonctions internes testées afin que la suite `unittest` ne dépende jamais du poste hôte.

### 4.3 Garde-fou 3 — Dépannage (`gravity/docs/troubleshooting-and-lifecycle.md`)

- Ajouter 1 ligne dans le tableau §3 (*Tableau de dépannage Windows / POSIX*) couvrant le symptôme *« Dashboard absent de la barre latérale gauche et du menu `+` (seul le résumé texte s'affiche) »*, la cause (`Antigravity App < 2.34.0` ou surface sans MCP Apps comme `agy` CLI) et la résolution (`>= 2.34.0`, `snap list antigravity` / `sudo snap refresh antigravity`, redémarrage, contrôle `init_env.py --dashboard`).

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md) et [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md).
- **Invariants respectés :** 100 % stdlib Python 3.10+, zéro couplage runtime entre `gravity` et `gravity-metrics`, UTF-8 sans BOM, LF, zéro fichier workspace, `plugin.json` inchangé (`0.3.0` / `0.5.1`), budgets respectés (`docs/troubleshooting-and-lifecycle.md <= 15 360 o`, `SKILL.md` intact), tests unitaires isolés sans dépendance machine.

---

## 6. Découpage en handoffs

1. [`2026-11-24-gravity-mcp-app-host-check.md`](../../handoffs/archive/2026-11-24-gravity-mcp-app-host-check.md) — *Handshake `initialize` UI dans `plugin/mcp/server.py`, détection best-effort version Antigravity App dans `plugin/scripts/init_env.py` (`--check`/`--dashboard`), ligne dépannage `docs/troubleshooting-and-lifecycle.md` et tests unitaires.*
2. [`2026-11-24-gravity-metrics-mcp-app-host-check.md`](../../handoffs/archive/2026-11-24-gravity-metrics-mcp-app-host-check.md) — *Handshake `initialize` UI dans `plugin/mcp/server.py` (avertissement `[WARN UI]` sur `open_metrics_dashboard` pour clients sans MCP Apps) et tests unitaires.*
