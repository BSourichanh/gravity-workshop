# 03 — Architecture, Arborescence & Diagrammes (`gravity-ui`)

> **Document :** `docs/conception/gravity-ui/03-architecture-et-diagrammes.md` · **Statut :** Planification Phase 2 (`SPEC-UI-01` `validated`)
> **Principes appliqués :** `DEC-ARCH-01` (`../gravity/shared/gravity_shared/`), KISS / YAGNI / DRY / SOLID / CUPID, Architecture Hexagonale & DDD pragmatique

---

## 1. Architecture Hexagonale & DDD pragmatique

Le domaine `gravity-ui` porte des règles métier non triviales (normalisation `[UX-PIN]`, politique anti-SSRF loopback, modèle session/épingles) et trois adapteurs d'entrée/sortie distincts (serveur MCP App stdio, reverse-proxy HTTP loopback, CLI/`SPI-1`). L'architecture applique donc une séparation nette **Domaine / Ports / Adapteurs** sans sur-ingénierie spéculative :

- **Bounded Context `UI Studio` (`../gravity-ui`) :** responsable exclusivement de la preview interactive (prototypes + `localhost`), de l'annotation DOM `Cibler UI`, de la persistance des lots `[UX-PIN]` sous `$GRAVITY_HOME/ui/`, et de l'exposition `SPI-1`/`SPI-2`.
- **Langage ubiquitaire :** *Session UI* (`UiSession`), *Source* (`prototype` | `url`), *Épingle / Repère* (`UxPin`), *Zone* (`data-ux-id` / landmark / sélecteur court), *Cible* (contrôle DOM significatif), *Lot* (`PinBatch`), *Viewport Preset*, *Scénario*.
- **Noyau Domaine pur (`plugin/core/`) — 0 I/O réseau/MCP :**
  - `models.py` : structures `UiSession`, `UxPin`, `ViewportPreset`, formatage canonique `[UX-PIN]` v2 (avec ou sans sous-ligne `Styles:`).
  - `url_policy.py` : politique fail-closed anti-SSRF / anti-DNS-rebinding (loopback uniquement).
  - `overlay_bundle.py` : assemblage pur du script `overlay.js` et de l'export HTML `generative_ui` depuis le SSOT `mcp/ui/cibler_ui_js.py`.
- **Adapteurs secondaires (Persistance) :**
  - `core/session_store.py` : persistance atomique JSON sous `$GRAVITY_HOME/ui/` via `_shared.atomic_io`, `_shared.file_lock` et `_shared.path_safety`.
- **Adapteurs primaires (Entrants) :**
  - `mcp/server.py` + `mcp/tools_schema.py` : transport JSON-RPC 2.0 SEP-1865.
  - `proxy/loopback_proxy.py` + `proxy/html_injector.py` : serveur `http.server.ThreadingHTTPServer` sur `127.0.0.1:<P>`.
  - `scripts/cli.py` & `scripts/dashboard_provider.py` : CLI `--json` et fournisseur `SPI-1` lecture seule.

---

## 2. Arborescence cible `../gravity-ui` (`< 800 L`/fichier)

```text
gravity-ui/
├── AGENTS.md                        # <= 2 500 o, 3 sections ## (norme repo-standard.md)
├── CHANGELOG.md                     # Keep a Changelog ([Unreleased], v0.1.0)
├── README.md                        # Documentation publique alignée avec plugin/README.md
├── install.py                       # ~70 L — Délègue à _shared.installer_core (11 flags)
├── .gitattributes                   # * text=auto eol=lf
├── .gitignore
├── plugin/
│   ├── plugin.json                  # 9 champs officiels Antigravity (name: "gravity-ui")
│   ├── mcp_config.json              # Serveur "studio": python3 ${PLUGIN_ROOT}/mcp/server.py
│   ├── README.md
│   ├── .shared_manifest.json        # Empreintes SHA-256 générées par sync_shared.py
│   ├── assets/
│   │   └── logo.svg                 # SVG carré 1:1 (viewBox="0 0 64 64")
│   ├── config/
│   │   └── module.json              # Contrat v1 (ui.mode: "mcp-app", SPI-1, SPI-2)
│   ├── rules/
│   │   └── AGENTS.md                # <= 600 o, 0 frontmatter YAML (requis audit_ecosystem.py)
│   ├── skills/
│   │   └── gravity-ui/
│   │       └── SKILL.md             # Description <= 160 car., routage /gravity-ui
│   ├── _shared/                     # Projection RO de gravity/shared/gravity_shared/
│   ├── core/
│   │   ├── __init__.py
│   │   ├── models.py                # < 300 L — Dataclasses & formateur [UX-PIN] v2
│   │   ├── url_policy.py            # < 200 L — Validation loopback stricte (anti-SSRF)
│   │   ├── session_store.py         # < 400 L — Persistance atomique $GRAVITY_HOME/ui/
│   │   └── overlay_bundle.py        # < 200 L — Génération snippet overlay & export HTML
│   ├── mcp/
│   │   ├── __init__.py
│   │   ├── server.py                # < 500 L — JSON-RPC 2.0 + cycle proxy + budget 450 Ko
│   │   ├── tools_schema.py          # < 280 L — 10 outils (1 model+app, 9 app-only)
│   │   └── ui/
│   │       ├── __init__.py
│   │       ├── styles.py            # < 350 L — CSS tokens sémantiques Antigravity
│   │       ├── cibler_ui_js.py      # < 650 L — SSOT pur DOM Cibler UI + épingles + WCAG
│   │       ├── studio_js.py         # < 550 L — Bridge SEP-1865, viewports, thème, dock
│   │       └── studio_html.py       # < 120 L — Assembleur HTML5 (0 innerHTML, 0 URL ext.)
│   ├── proxy/
│   │   ├── __init__.py
│   │   ├── html_injector.py         # < 220 L — Décompression gzip, stripping CSP frame, injection
│   │   └── loopback_proxy.py        # < 450 L — ThreadingHTTPServer 127.0.0.1:<P> + /__gravity_ui/*
│   └── scripts/
│       ├── validate.py              # < 260 L — _shared.validator_core + check JS pur DOM
│       ├── cli.py                   # < 320 L — CLI --json (status, export-overlay, pins, sessions)
│       └── dashboard_provider.py    # < 200 L — SPI-1 (--view health, --view ui-summary)
└── tests/
    ├── test_models_and_ux_pin.py
    ├── test_url_policy_and_proxy.py
    ├── test_session_store.py
    ├── test_mcp_server.py
    ├── test_cibler_ui_dom.py        # Vérification syntaxe & comportement JS (Node.js si dispo)
    ├── test_dashboard_provider.py
    └── test_validate_and_install.py
```

---

## 3. Diagrammes d'architecture (Mermaid)

### 3.1 Topologie dans l'écosystème Gravity (`DEC-ARCH-01` + `gravity-ui`)
```mermaid
flowchart LR
  SSOT["gravity/shared/gravity_shared/"] -->|"sync_shared.py SHA-256"| UI_SH["gravity-ui/plugin/_shared/"]
  UI["gravity-ui (MCP App + Proxy)"] -->|"Lit/Ecrit atomique"| HOME_UI["$GRAVITY_HOME/ui/"]
  CORE["gravity Core (SPI-1)"] -->|"scripts/dashboard_provider.py"| UI
  MET["gravity-metrics (SPI-2)"] -->|"Lit capture_policy"| REG["$GRAVITY_HOME/core/modules.json"]
  UI -->|"module.json ui.mode=mcp-app"| REG
  WS["gravity-workshop (RO)"] -->|"specs/ + tasks/"| UI
```

### 3.2 Architecture interne Hexagonale & SSOT JS (`cibler_ui_js.py` sur 3 surfaces)
```mermaid
flowchart TD
  SSOT_JS["SSOT JS pur DOM (cibler_ui_js.py)"] -->|"1. srcdoc wrapper"| STUDIO["Studio MCP App (iframe sandbox)"]
  SSOT_JS -->|"2. GET /__gravity_ui/overlay.js"| PROXY["Reverse-Proxy 127.0.0.1:P"]
  SSOT_JS -->|"3. cli.py export-overlay"| GENUI["Artefact generative_ui autonome"]

  PROXY -->|"HTTP loopback uniquement"| APP["App locale (localhost:port)"]
  PROXY -->|"Ouvrir dans navigateur"| EXT["Navigateur externe"]
  EXT -->|"POST /__gravity_ui/pins"| PROXY

  STUDIO -->|"tools/call app-only"| MCP["mcp/server.py"]
  MCP --> DOMAIN["core/ (models, url_policy, session_store)"]
  DOMAIN -->|"atomic_io + file_lock"| DISK["$GRAVITY_HOME/ui/sessions/*.json"]
```

### 3.3 Séquence complète d'inspection `localhost:<port>` et envoi `[UX-PIN]`
```mermaid
sequenceDiagram
  actor U as "Utilisateur"
  participant AGY as "Hote Antigravity"
  participant MCP as "gravity-ui MCP Server"
  participant PXY as "Loopback Proxy 127.0.0.1:P"
  participant APP as "App locale (localhost:port)"
  participant ST as "Studio + Overlay JS"

  U->>AGY: "Ouvre Gravity UI sur localhost:5173"
  AGY->>MCP: "tools/call open_gravity_ui_studio(url)"
  MCP->>MCP: "url_policy.validate_loopback(url)"
  MCP->>PXY: "Configure upstream + session_token"
  MCP-->>AGY: "structuredContent (session, proxy_url, pins[])"
  AGY->>MCP: "resources/read ui://gravity-ui/studio.html"
  MCP-->>AGY: "HTML + CSP frameDomains http://127.0.0.1:P"
  ST->>PXY: "GET /?__ux_sid=...&__ux_tok=..."
  PXY->>APP: "GET / (loopback)"
  APP-->>PXY: "200 text/html"
  PXY-->>ST: "HTML + script /__gravity_ui/overlay.js"
  U->>ST: "Active Cibler UI, clique element, saisit consigne + Entree"
  ST->>MCP: "tools/call ui_upsert_pin (persistance eager)"
  U->>ST: "Clique Envoyer a l'agent (N)"
  ST->>AGY: "app.sendMessage([UX-PIN #1..#N])"
```

### 3.4 Machine à états du mode `Cibler UI`
```mermaid
stateDiagram-v2
  [*] --> NavigationNormale
  NavigationNormale --> SurvolCible: "Clic Cibler UI"
  SurvolCible --> SurvolCible: "Souris / Touches Haut-Bas"
  SurvolCible --> PopoverEdition: "Clic element ou pastille #k"
  PopoverEdition --> SurvolCible: "Entree (empile #k) ou Echap"
  PopoverEdition --> ModalListe: "Clic Liste (N)"
  ModalListe --> SurvolCible: "Echap"
  PopoverEdition --> NavigationNormale: "Ctrl/Cmd+Entree (Envoi/Copie)"
  SurvolCible --> NavigationNormale: "Echap ou Quitter"
```

---

## 4. Modèle de sécurité & Matrice menaces / contre-mesures

| Menace | Vecteur | Contre-mesure implémentée (`C1–C6`, `EC-UI-1..6`) |
|---|---|---|
| **SSRF / DNS rebinding** | Soumission d'URL publique, IP LAN, `169.254.169.254`, `localhost.evil`, ou redirection `302` sortante | Validation stricte `http` + résolution IP vérifiée `ip.is_loopback` avant connexion ; blocage des redirections sortant du loopback ; validation `Host` sur le proxy. |
| **CSRF / accès croisé local** | Page web tierce appelant `http://127.0.0.1:<P>/__gravity_ui/pins` | Jeton session `secrets.token_urlsafe(24)` vérifié en temps constant (`hmac.compare_digest`), vérification `Origin`/`Referer` loopback, aucun CORS `*`. |
| **XSS dans le Studio ou l'overlay** | DOM cible malveillant contenant `<script>` dans un `aria-label` ou `textContent` | **Zéro `innerHTML`**, zéro `eval`, zéro gestionnaire inline dans `studio_js.py` et `cibler_ui_js.py` (`createElement` + `textContent` exclusifs). |
| **Traversée de chemin / Symlink** | `html_path` vers `../../etc/passwd` ou jonction NTFS Windows | Confinement via `_shared.path_safety` (`ensure_safe_dir`, `is_symlink_or_junction`, `is_within_root`). |
| **Fuite de secrets / env** | Proxy transmettant des en-têtes ou données hors session | Proxy ne lit ni `.env` ni variables système ; seuls les headers HTTP nécessaires de l'upstream local sont relayés (hors `Authorization` non demandé / cookies hôte Antigravity isolés par origin distincte). |
| **Perte de retours UI** | Fermeture onglet `aux_pane` sans `ui/resource-teardown` | Persistance eager via `ui_upsert_pin` -> `_shared.atomic_io` + `_shared.file_lock` sous `$GRAVITY_HOME/ui/sessions/`. |
