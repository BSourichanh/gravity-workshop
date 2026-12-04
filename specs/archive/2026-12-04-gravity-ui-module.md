# Conception du module `gravity-ui` (Studio UI/UX & Cibler UI)

- **Spec ID :** `SPEC-UI-01`
- **Date :** 2026-12-04
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity-ui` | `gravity` | `gravity-workshop`
- **Tasks :** `TASK-UI-01..06` (`Vagues 1–5`, voir [`04-plan-execution.md`](../docs/conception/gravity-ui/04-plan-execution.md))

---

## 1. Problème & Critères de succès

L'itération UI/UX entre l'utilisateur et l'agent souffre de trois frictions : (1) descriptions textuelles imprécises obligeant à multiplier les captures d'écran coûteuses en tokens, (2) absence de canal direct pour renvoyer des retours DOM ciblés depuis une preview locale (`localhost:<port>`) ou un prototype HTML vers la conversation, et (3) absence d'outil unifié permettant de tester rapidement multi-viewports, thèmes et états sans modifier le code source du projet cible.

Le dossier normatif complet est détaillé dans [`docs/conception/gravity-ui/00-INDEX.md`](../docs/conception/gravity-ui/00-INDEX.md) (`00..04`).

### Critères d'acceptation mesurables
- **`AC-1` (Socle `DEC-ARCH-01` — `gravity-ui`) :**
  - Dépôt autonome `../gravity-ui` 100 % bibliothèque standard Python 3.10+, `< 800 L`/fichier `.py`, UTF-8 sans BOM, LF, `plugin.json` (9 champs officiels), `config/module.json` (`ui.mode: "mcp-app"`), `install.py` (11 flags `_shared.installer_core`), `validate.py --strict` (`_shared.validator_core`), `plugin/_shared/` SHA-256 synchronisé.
- **`AC-2` (Moteur SSOT `Cibler UI` & format `[UX-PIN]` v2) :**
  - Source JS unique pur DOM (`cibler_ui_js.py`, zéro `innerHTML`/`eval`/URL externe) partagée entre le Studio MCP (`srcdoc` / proxy) et l'export `generative_ui` (`scripts/cli.py export-overlay`).
  - Remontée intelligente au contrôle parent, double surlignage zone/cible, navigation clavier `↑`/`↓`, fil d'Ariane cliquable, pastilles numérotées `#1..#N` épinglées et ré-éditables, inspecteur visuel léger (`W×H`, `padding`/`gap`, typo, couleur et contraste WCAG 2.1) + case opt-in `+ Styles`, et résolution hiérarchique 3 niveaux (`data-ux-id` -> `data-testid`/`id`/landmark ARIA -> sélecteur CSS court `<= 3` segments filtrant classes Tailwind et IDs générés).
- **`AC-3` (Studio MCP App SEP-1865 & persistance eager) :**
  - Serveur stdio `gravity-ui` exposant `open_gravity_ui_studio` (`aux_pane` & `global`) + 9 outils `visibility: ["app"]` (`0` token LLM), ressource `ui://gravity-ui/studio.html`, presets multi-viewports (`Fluide`, `Desktop 1280`, `Tablette 768`, `Mobile 375`, `aux_pane 420/760`), switch thème (`Auto`/`Clair`/`Sombre`), sélecteur de scénarios, transport natif `app.sendMessage()` / `app.updateModelContext()` / fallback `Copier`, et persistance immédiate à chaque action sous `$GRAVITY_HOME/ui/sessions/` (`_shared.atomic_io` + `_shared.file_lock`).
- **`AC-4` (Reverse-proxy loopback sécurisé & mode navigateur) :**
  - Proxy HTTP stdlib monté à la racine `http://127.0.0.1:<P>/` (port réservé déclaré dans `_meta.ui.csp.frameDomains`), validation anti-SSRF / anti-DNS-rebinding (`url_policy.py`, loopback `http` uniquement), décompression `gzip`, suppression `X-Frame-Options` / `frame-ancestors`, injection `/__gravity_ui/overlay.js?tok=<tok>`, mode **« Ouvrir dans le navigateur »** synchronisé via `POST /__gravity_ui/pins`.
- **`AC-5` (Intégration `SPI-1` & `SPI-2`) :**
  - `scripts/dashboard_provider.py` (`--view health`, `--view ui-summary`) exposé dans `Système` du Dashboard `gravity`, `capture_policy` (`/gravity-ui`, hors `status`/`help`/`overlay`) consommé dynamiquement par `gravity-metrics`, et enregistrement dans `../gravity/scripts/{sync_shared,ecosystem_install,audit_ecosystem}.py` + `gravity-workshop/projects.json`.
- **`AC-6` (Sécurité fail-closed & parité OS) :**
  - Respect intégral des 6 cas limites [`EC-UI-1..6`](../docs/conception/gravity-ui/01-cahier-des-charges.md#4-cas-limites-obligatoires-fail-closed-ec-ui-1-à-ec-ui-6), portabilité Linux Snap (`validator_core`) et Windows (`fix_python_cmd`, jonctions NTFS), et passage vert `audit_ecosystem.py --verify-parallel --strict --check-installed` (`5/5` `OK+INST`).

---

## 2. Capacités existantes vérifiées

- **`../gravity` (`audit_checks.py::ALLOWED_UI_MODES`, `validator_core.py`, `registry.py`, `sync_shared.py`) :**
  - `ui.mode: "mcp-app"` est déjà accepté dans `ALLOWED_UI_MODES` ; la découverte `module.json` (`SPI-1` et `SPI-2`) est déjà dynamique via `modules.json`.
  - `_shared` (`atomic_io`, `file_lock`, `path_safety`, `installer_core`, `validator_core`, `hook_runtime`) couvre immédiatement tout le socle sans réécriture.
- **Prototype `Cibler UI` ([`ROADMAP.md`](../ROADMAP.md#L20-L31)) :**
  - L'ergonomie clavier/souris, le double surlignage, le popover `<= 560 px`, le dock flottant et la grammaire de base `[UX-PIN]` sont validés.
- **Manque justifiant `gravity-ui` :** aucune brique existante ne fournit d'iframe Studio multi-viewports, de reverse-proxy loopback sécurisé pour `localhost:<port>`, d'inspecteur WCAG 2.1, ni de transport `sendMessage`/`updateModelContext` dédié aux retours UI génériques.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — 5e dépôt plugin `../gravity-ui` hybride (`MCP App aux_pane` + proxy loopback root + SSOT JS réutilisable `generative_ui`)** | Isolation stricte du Dashboard `gravity` Core, `0` copie-colle vers l'agent (`sendMessage`/`updateModelContext`), support complet prototypes + apps `localhost` sans polluer les projets cibles, conformité `DEC-ARCH-01` | Ajoute un 5e dépôt à enregistrer dans `gravity/scripts/*` (`U5`) et nécessite un proxy HTTP loopback avec garde-fous SSRF/CSP stricts | **Retenue** |
| **B — Artefacts `generative_ui` seuls avec copier-coller** | Zéro serveur MCP ni proxy | Aucun envoi direct à l'agent, aucune inspection d'apps `localhost` (bloqué par Same-Origin Policy), perte d'état au rechargement | Rejetée |
| **C — Extension intégrée dans `../gravity`** | Pas de 5e dépôt | Alourdit `gravity` Core (`SPEC-CORE-01`), mélange la supervision écosystème avec un studio de prototypage générique | Rejetée |

---

## 4. Architecture retenue

Architecture Hexagonale & DDD pragmatique (détails et diagrammes Mermaid dans [`03-architecture-et-diagrammes.md`](../docs/conception/gravity-ui/03-architecture-et-diagrammes.md)) :
- **Domaine pur (`plugin/core/{models,url_policy,overlay_bundle}.py`) :** normalisation `[UX-PIN]` v2, politique anti-SSRF loopback strict, assemblage bundle JS pur DOM (`cibler_ui_js.py`).
- **Persistance (`plugin/core/session_store.py`) :** stockage atomique et verrouillé fail-closed sous `$GRAVITY_HOME/ui/`.
- **Adapteurs primaires :** serveur MCP App `plugin/mcp/{server,tools_schema}.py` + UI pure DOM (`plugin/mcp/ui/*`), reverse-proxy `plugin/proxy/{loopback_proxy,html_injector}.py` monté à la racine `127.0.0.1:<P>`, CLI `plugin/scripts/cli.py`, et fournisseur `SPI-1` `plugin/scripts/dashboard_provider.py`.
- **Plan de tests :** tests unitaires Python 3.10+ (`models`, `url_policy`, proxy HTTP local + tests SSRF/headers/gzip, `session_store`, `mcp/server`, `dashboard_provider`, `validate`/`install`) + validation syntaxe/DOM JS (`node --check` si disponible), puis validation écosystème `5/5` (`audit_ecosystem.py --verify-parallel --strict --check-installed`).

---

## 5. Impacts & Invariants vérifiés

- **Contrôle ROI & Existant :** réutilise `_shared`, `SPI-1` et `SPI-2` sans casser ni dupliquer `gravity` Core ; `ui.mode: "mcp-app"` déjà pris en charge.
- **Compatibilité Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) :** s'appuie sur MCP Apps SEP-1865 (`v2.36.0`, `aux_pane`, `global`, `app.sendMessage`, `app.updateModelContext`, `app.openLink`), persiste côté serveur (zéro dépendance à `ui/resource-teardown` ou `localStorage`), et n'utilise que des tokens CSS sémantiques hôte.
- **Standard dépôts ([`repo-standard.md`](../templates/repo-standard.md)) :** 100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`, `AGENTS.md <= 2 500 o` (3 `##`), `plugin.json` (9 champs), description `SKILL.md <= 160` car., `plugin/rules/AGENTS.md <= 600 o` (0 frontmatter), UTF-8 sans BOM, LF, `"python3"` conservé dans les manifests source.

---

## 6. Découpage en tasks (6 lots sur 5 vagues, `<= 5` fichiers code/lot)

| Jalon | Lot | Vague | Dépôt cible | Périmètre (`<= 5` fichiers code/lot) | Statut |
|---|---|---|---|---|---|
| `U1` | `TASK-UI-01` | `1` | `gravity-ui` | Socle `../gravity-ui` (`main`/`dev`), manifests (`plugin.json`, `module.json`), `install.py`, `validate.py`, `_shared`, docs & logo | `ready` |
| `U2` | `TASK-UI-02` | `2` | `gravity-ui` | Noyau domaine pur (`core/{models,url_policy,session_store}.py`) : `[UX-PIN]` v2, anti-SSRF, persistance `$GRAVITY_HOME/ui/` | `ready` |
| `U3` | `TASK-UI-03` | `3` | `gravity-ui` | Moteur SSOT `cibler_ui_js.py`, export `overlay_bundle.py`, interface Studio (`styles.py`, `studio_js.py`, `studio_html.py`) | `ready` |
| `U4` | `TASK-UI-04` | `4` | `gravity-ui` | Serveur MCP App (`mcp_config.json`, `tools_schema.py`, `server.py`) + reverse-proxy loopback (`html_injector.py`, `loopback_proxy.py`) | `ready` |
| `U5` | `TASK-UI-05` | `5` | `gravity-ui` | `plugin/scripts/cli.py` (`--json`) & `plugin/scripts/dashboard_provider.py` (`SPI-1`) | `ready` |
| `U5` | `TASK-UI-06` | `5` | `gravity` | Enregistrement `"gravity-ui"` dans `scripts/{sync_shared,ecosystem_install,audit_ecosystem}.py` (`5/5`) | `ready` |
