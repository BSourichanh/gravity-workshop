# 01 — Cahier des charges complet (`gravity-ui`)

> **Document :** `docs/conception/gravity-ui/01-cahier-des-charges.md` · **Statut :** Planification Phase 2 (`SPEC-UI-01` `validated`)
> **Décisions associées :** `DEC-UI-01..05` ([`00-INDEX.md`](00-INDEX.md)) · [`02-userflows.md`](02-userflows.md) · [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md)

---

## 1. Périmètre v1, exclusions strictes & backlog v2

### 1.1 Périmètre v1 retenu
`gravity-ui` couvre deux sources d'interfaces dans un Studio unique (MCP App SEP-1865 `aux_pane` / `global`) complété par un mode autonome `generative_ui` :
1. **Prototypes HTML/CSS/JS autonomes :** maquettes générées par l'agent, prototypes d'écrans du Dashboard Gravity ou fragments HTML autonomes rendus dans un iframe `srcdoc` inspecté sans réseau.
2. **Applications web locales (`localhost:<port>`) :** apps React, Vite, Next.js, Svelte, Vue ou serveurs HTTP locaux rendus via le reverse-proxy loopback `127.0.0.1:<P>` (sans aucune modification des sources du projet cible), avec bascule optionnelle vers le navigateur externe synchronisé.

### 1.2 Exclusions strictes (frontières non négociables)
- **Zéro dépendance externe :** 100 % bibliothèque standard Python 3.10+ (aucun `pip`, Node, Playwright ou Chromium requis en runtime ; `node` reste optionnel uniquement dans les tests unitaires).
- **Zéro pollution du projet cible :** aucun script, package npm ou attribut obligatoire injecté dans les fichiers source d'une application locale inspectée ; tout état vit sous `$GRAVITY_HOME/ui/` (`$GRAVITY_UI_HOME`).
- **Zéro écriture code UI directe :** `gravity-ui` ne modifie jamais le code source d'une app ni ne duplique les vues du Dashboard `gravity` Core ; il produit des consignes structurées `[UX-PIN]` destinées à l'agent ou à l'utilisateur.
- **Loopback strict uniquement :** aucune mise en proxy de domaines publics (`https://...`), IPs privées LAN ou métadonnées cloud (`169.254.169.254`, `10.0.0.0/8`, `192.168.0.0/16`).
- **Pas de proxy WebSocket HMR en v1 :** les apps dev avec WebSocket HMR (Vite/Next) fonctionnent normalement en lecture proxy HTTP et en mode « Ouvrir dans le navigateur » ; un relai WebSocket dédié n'est pas implémenté en v1.

### 1.3 Backlog v2 (hors périmètre `SPEC-UI-01`)
- **Historique des versions de maquette (`v1`, `v2`, `v3`…) et comparateur visuel côte à côte A/B** *(rejeté du lot v1 par arbitrage scope pour garder la v1 focalisée et légère)*.
- **Bibliothèque persistante de presets de composants / tokens multi-projets.**

---

## 2. Spécification fonctionnelle exhaustive (14 groupes `#1` à `#14`)

| # | Domaine / Symbole | Entrées / Déclencheurs | Sorties / Invariants | Gestion d'erreurs & Garde-fous |
|---|---|---|---|---|
| **1** | **Commande `/gravity-ui` & `SKILL.md`** | Invocation slash `/gravity-ui [prototype\|url\|overlay\|status\|help]` (`SKILL.md` description `<= 160` car.). | Route vers `open_gravity_ui_studio` (cible prototype ou `localhost:<port>`), export overlay `generative_ui`, ou `scripts/cli.py status --json`. | Paramètre ambigu -> question courte ; URL non loopback -> rejet explicite avant ouverture. |
| **2** | **Serveur MCP App `gravity-ui`** (`mcp/server.py`, `tools_schema.py`) | Stdio JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`, `resources/read`). 10 outils : `open_gravity_ui_studio` (`model`+`app`, entrypoints `aux_pane` & `global`, titre `Gravity UI`) + 9 outils `visibility: ["app"]` (`ui_get_state`, `ui_load_source`, `ui_set_viewport`, `ui_set_theme`, `ui_set_scenario`, `ui_upsert_pin`, `ui_delete_pin`, `ui_clear_pins`, `ui_export_pins`). | Ressource `ui://gravity-ui/studio.html` (`MIME text/html;profile=mcp-app`, `prefersBorder: false`, `_meta.ui.csp.frameDomains` incluant `http://127.0.0.1:<P>`). Payload JSON <= `450 000` B. | Arguments invalides -> JSON-RPC `-32602` ; appel `tools/call` app-only > 4 en parallèle géré par file côté client. |
| **3** | **Prototypes HTML `srcdoc`** (`core/session_store.py`, `studio_js.py`) | Fichier HTML local validé (`_shared.path_safety`), contenu HTML passé via outil MCP, ou bloc `<style>/<body>` + liste de scénarios JSON. | Rendu isolé en `<iframe sandbox="allow-scripts allow-same-origin">` (ou injection directe de `cibler_ui_js` dans le wrapper `srcdoc` avec token session). | HTML > `2 MiB` ou lien symbolique hors racine -> rejet fail-closed avant rendu. |
| **4** | **Reverse-proxy loopback** (`proxy/loopback_proxy.py`) | URL cible `http://localhost:<port>[/chemin]` ou `http://127.0.0.1:<port>` ou `http://[::1]:<port>` validée par `core/url_policy.py`. | Écoute sur `127.0.0.1:<P>` (port éphémère réservé au démarrage du serveur MCP). Monte la cible à `/` (`http://127.0.0.1:<P>/`), strip `X-Frame-Options` / `frame-ancestors` côté proxy uniquement, et injecte `<script src="/__gravity_ui/overlay.js?tok=<tok>">` avant `</body>` sur `text/html`. | Cible non loopback -> refus `403` / erreur structurée (`EC-UI-1`) ; cible injoignable -> `502` page diagnostic propre (`EC-UI-2`). |
| **5** | **Mode navigateur externe synchronisé** | Clic sur **« Ouvrir dans le navigateur »** depuis le Studio (`app.openLink("http://127.0.0.1:<P>/?__ux_tok=<tok>")`). | Ouvre l'app proxifiée dans le navigateur système (utile pour Vite HMR complet ou DevTools complets) ; les épingles créées dans le navigateur remontent vers le Studio via `POST /__gravity_ui/pins` et polling/SSE léger. | Jeton `tok` absent ou invalide -> `403 Forbidden` ; si la cible est un `srcdoc` sans URL, bouton propose l'ouverture d'un fichier temporaire sûr sous `$GRAVITY_HOME/ui/previews/` uniquement. |
| **6** | **Export overlay `generative_ui`** (`core/overlay_bundle.py`, `scripts/cli.py export-overlay`) | `cli.py export-overlay [--html PATH] [--view NAME] [--out PATH]` ou action Studio. | Produit un snippet JS autonome pur DOM (même code SSOT que le Studio) ou un fichier HTML prêt pour `generative_ui` incluant le dock flottant `Cibler UI` et le bouton `Copier pour Antigravity (N)`. | Zéro `innerHTML`, zéro CDN externe requis pour `Cibler UI` ; respect strict CSP `generative_ui`. |
| **7** | **Moteur `Cibler UI` pur DOM** (`mcp/ui/cibler_ui_js.py`) | Activation bouton `Cibler UI` ou touche dédiée ; survol souris, `↑`/`↓`, clic, fil d'Ariane. | Résolution intelligente vers le contrôle significatif parent (remonte depuis `<svg>`, `<path>`, `<span>` décoratif vers `button`, `a`, `select`, `input`, `.g-chip`, carte/ligne), double surlignage (cadre plein élément + cadre pointillé zone parente), étiquette `<zone> › <cible> [↑/↓ i/N]`, popover ancré `<= 560 px` avec clamping viewport. | Aucune cible DOM valide (ex. `<html>`/`<body>` vide) -> ignore proprement ; zéro `innerHTML` (création DOM via `createElement` + `textContent`). |
| **8** | **Marqueurs `#1..#N` épinglés** (`cibler_ui_js.py`) | Validation d'un retour (`Entrée`, `Ctrl/Cmd+Entrée`) ou édition/suppression depuis la liste. | Affiche une pastille numérotée `#1..#N` positionnée sur la cible (suivi scroll/resize par `ResizeObserver` / `scroll` passif). Cliquer sur une pastille `#k` rouvre son popover en mode édition (ou surligne l'élément). | Si la cible n'est plus présente dans le DOM après rechargement/changement de scénario, la pastille passe en état « détaché » dans la liste sans crasher. |
| **9** | **Inspecteur visuel léger & WCAG 2.1** (`cibler_ui_js.py`) | Automatique dans le popover au clic sur une cible, plus case opt-in **`+ Styles`**. | Calcule en JS pur (`getComputedStyle` + `getBoundingClientRect`) : dimensions `W×H` (px), `padding` / `gap`, `font-family` simplifiée + `font-size` / `font-weight`, couleur texte/fond et **ratio de contraste WCAG 2.1** (`AA`/`AAA`/`Fail` sur fond effectif résolu en remontant les parents opaques). | Si fond transparent jusqu'à `<html>` ou dégradé/image, affiche `contraste: n/a (fond composite)` sans approximation fausse. |
| **10** | **Multi-viewports, thème & scénarios** (`studio_js.py`) | Barre supérieure du Studio. | Presets viewport : `Fluide 100%`, `Desktop 1280×800`, `Tablette 768×1024`, `Mobile 375×812`, `aux_pane 420×760`, `aux_pane 760×760` + bascule orientation. Switch thème `Auto (Hôte)` / `Clair` / `Sombre` (propage `theme` à l'iframe). Sélecteur de scénarios/états (`default`, `loading`, `empty`, `error`, ou scénarios déclarés). | Changement de viewport recalcule l'échelle (`transform: scale` centré ou scroll) et repositionne les marqueurs `#1..#N` sans perdre les épingles. |
| **11** | **Transport `[UX-PIN]` & persistance eager** (`studio_js.py`, `session_store.py`) | Actions dock : **`Envoyer à l'agent`** (`app.sendMessage`), **`Attacher`** (`app.updateModelContext`), **`Copier`** (clipboard + fallback `execCommand`), **`Liste (N)`**, rafale `Entrée` / `Shift+Entrée` / `Ctrl+Entrée` / `Échap`. | Chaque ajout/édition/suppression persiste **immédiatement** dans `$GRAVITY_HOME/ui/sessions/<id>.json` via `ui_upsert_pin`/`ui_delete_pin` (`EC-UI-4`). Masque automatiquement `Envoyer` / `Attacher` si `hostCapabilities` ne les expose pas (vue `global`). | Échec `sendMessage` -> toast d'erreur + conservation intégrale du lot et fallback `Copier`. |
| **12** | **CLI Python `scripts/cli.py`** | Sous-commandes : `status`, `inspect-url`, `export-overlay`, `pins list\|clear`, `sessions list\|clean`, `help` (`--json` sur toutes). | Sortie structurée JSON/texte, code `0` si succès, `1` si erreur. Utilisable en 0-token ou diagnostic CLI. | Jamais d'accès hors `$GRAVITY_HOME/ui/` ou racine projet autorisée. |
| **13** | **Intégration `SPI-1` & `SPI-2`** (`scripts/dashboard_provider.py`, `config/module.json`) | Appels `gravity` Core `--view health` / `--view ui-summary` (`SPI-1`) et `gravity-metrics` `capture_policy` (`SPI-2`). | Expose santé serveur MCP/proxy, nombre de sessions UI actives et compteur d'épingles en attente dans `Système` du Dashboard Gravity ; active la capture auto Metrics sur `/gravity-ui` (hors `status`, `help`, `overlay`). | Timeout `15 s` respecté ; `0` écriture en lecture `SPI-1`. |
| **14** | **Installeur & Validateur (`SPI-4`)** (`install.py`, `plugin/scripts/validate.py`) | `install.py` (11 flags communs `_shared.installer_core`) et `validate.py --strict` (`_shared.validator_core`). | Vérifie `plugin.json` (9 champs), `module.json` (`ui.mode: "mcp-app"`), `mcp_config.json` (`"python3"`), description `SKILL.md <= 160` car., `plugin/rules/AGENTS.md <= 600 o` (0 frontmatter), JS pur sans `innerHTML`/`eval`/URL externe, `< 800 L`/fichier `.py`, SHA-256 `_shared`. | Rollback automatique de `install.py` si `validate.py --strict` échoue. |

---

## 3. Grammaire normative `[UX-PIN]` v2 (hybride progressif)

### 3.1 Format de sortie (solo et lot)
- **Par défaut (1 ligne compacte par épingle, `include_styles: false`) :**
  ```text
  [UX-PIN] Vue: <vue> (<viewport>) · Zone: <zone> › Cible: <type "libellé"> — <consigne>
  ```
  En lot (`N >= 2`, ou numérotation systématique en lot), préfixer par `[UX-PIN #1]`, `[UX-PIN #2]`, … et regrouper avec en-tête minimal si envoyé via `sendMessage` :
  ```text
  Retours UI (<source> · <N> repère(s)) :
  [UX-PIN #1] Vue: Session (Desktop 1280) · Zone: header-actions › Cible: bouton "Rafraîchir" — Aligner le spinner à gauche du libellé
  [UX-PIN #2] Vue: Session (Mobile 375) · Zone: nav.main > ul > li:nth-of-type(3) › Cible: lien "Historique" — Réduire le padding horizontal pour éviter le retour à la ligne
    Styles: 148×36px · 13px/500 · pad 8px 16px · contraste 4.2:1 (AA-)
  ```
- **Sous-ligne `Styles:` (opt-in strict via case `+ Styles` dans le popover) :** ajoutée uniquement lorsque l'utilisateur coche `+ Styles` sur l'épingle concernée.

### 3.2 Algorithme de résolution hiérarchique de `<zone>` et `<cible>`
1. **Résolution de `<cible>` (remontée DOM intelligente) :**
   - Si l'élément survolé est décoratif (`svg`, `path`, `use`, `i`, `span` sans action ni texte autonome), remonter au plus proche ancêtre interactif ou porteur de sens (`button`, `a`, `input`, `select`, `textarea`, `[role="button"]`, `[role="tab"]`, `[data-ux-pin]`, `.g-chip`, `.g-kpi`, ligne/carte).
   - La navigation clavier **`↑` / `↓`** au survol parcourt la chaîne filtrée des ancêtres/enfants significatifs (`[↑/↓ i/N]`).
   - `<type>` utilise un vocabulaire français normalisé (`bouton`, `lien`, `champ`, `sélecteur`, `onglet`, `badge`, `carte`, `ligne`, `titre`, `texte`, `bloc`), suivi d'un libellé tronqué à `<= 40` caractères (`aria-label` > `textContent` visible > `placeholder`/`title`/`name`).
2. **Résolution de `<zone>` en 3 niveaux :**
   - **Niveau 1 :** plus proche ancêtre portant `data-ux-id` (identifiant sémantique natif).
   - **Niveau 2 :** sinon plus proche ancêtre portant `data-testid`, `data-test`, `id` sémantique, ou landmark ARIA (`header`, `nav`, `main`, `aside`, `footer`, `[role="dialog"]`, `[aria-label]`).
   - **Niveau 3 :** sinon sélecteur CSS court `<= 3` segments à partir du plus proche landmark (`ex: main > section:nth-of-type(2) > div.actions`).
3. **Filtre anti-bruit (IDs générés & Tailwind) :**
   - Exclure automatiquement de `<zone>` tout `id` généré (`^:r[0-9a-z]+:$`, `^radix-`, `^headlessui-`, hash >= 6 car. alphanumériques) et toute classe utilitaire atomique (préfixes `p-`, `px-`, `py-`, `m-`, `flex`, `grid`, `text-`, `bg-`, `w-`, `h-`, `gap-`, `border-`, `rounded-`, ou variantes `sm:`, `hover:`, `[...]`).

---

## 4. Cas limites obligatoires fail-closed (`EC-UI-1` à `EC-UI-6`)

| ID | Condition limite / Menace | Comportement fail-closed attendu |
|---|---|---|
| **`EC-UI-1`** | URL non loopback (`https://example.com`, `http://192.168.1.10`, `http://169.254.169.254`, `http://localhost.evil.tld`, redirection `302` vers IP externe, ou DNS rebinding). | `core/url_policy.py` valide schéma (`http` uniquement), résout l'hôte en IP et vérifie `ipaddress.ip_address(ip).is_loopback` avant toute socket. Bloque les redirections `3xx` sortant du loopback et valide l'en-tête `Host`. Retourne erreur explicite sans ouvrir de connexion. |
| **`EC-UI-2`** | Serveur `localhost:<port>` arrêté, refus de connexion (`ConnectionRefusedError`), ou réponse bloquée (> `10 s` headers / > `15 s` total). | Le proxy répond `502 Bad Gateway` avec une page diagnostic HTML sûre (sans données sensibles) et signale l'état `unreachable` au Studio ; le bouton `Réessayer` reste disponible sans bloquer le serveur MCP. |
| **`EC-UI-3`** | Hôte MCP sans capacité `message` ou `updateModelContext` (ex. ouverture en barre latérale `global`) ou exécution en artefact `generative_ui` pur. | `studio_js.py` vérifie `app.getHostCapabilities()` après `app.connect()`, masque ou désactive avec info-bulle les boutons indisponibles, et bascule le bouton principal sur **`Copier pour Antigravity (N)`** (avec repli `textarea.select()` + `document.execCommand("copy")`). |
| **`EC-UI-4`** | Fermeture ou rechargement brutal de l'iframe MCP sans notification `ui/resource-teardown` (comportement documenté Antigravity). | Zéro dépendance à `localStorage` ou `unload` : chaque création, édition, réordonnancement ou suppression d'épingle appelle immédiatement `ui_upsert_pin` / `ui_delete_pin` vers `$GRAVITY_HOME/ui/sessions/<id>.json` (écriture atomique via `_shared.atomic_io` + verrou `_shared.file_lock`). |
| **`EC-UI-5`** | Payload HTML malveillant, tentative XSS dans une libellé cible, traversée `..` sur fichier prototype, ou lien symbolique / jonction NTFS sous Windows. | Validation stricte par `_shared.path_safety` (`ensure_safe_dir`, rejet symlinks/jonctions). Zéro `innerHTML` dans le Studio et dans `cibler_ui_js.py` (`createElement` + `textContent` uniquement). Pour `srcdoc` + scripts prototype, isolation par iframe `sandbox` + jeton `tok` vérifié côté `postMessage`. |
| **`EC-UI-6`** | App cible envoyant `X-Frame-Options: DENY/SAMEORIGIN`, `Content-Security-Policy: frame-ancestors 'none'` / `script-src 'self'`, compression `gzip`, ou Vite HMR WebSocket. | Le proxy ne relaie pas `X-Frame-Options` ni `Content-Security-Policy-Report-Only`, retire `frame-ancestors` et ajoute `'unsafe-inline'` ou autorise `/__gravity_ui/overlay.js` sur `script-src` en mémoire pour la preview locale ; décompresse `gzip` avant injection HTML puis recalcule `Content-Length`. Si le serveur cible utilise un flux HMR WebSocket bloqué dans l'iframe, l'utilisateur conserve la vue HTTP et peut cliquer sur **« Ouvrir dans le navigateur »**. |

---

## 5. Contrats d'interface (`C-UI-1` à `C-UI-6`)

### `C-UI-1` — Contrat `plugin/config/module.json` (`v1`)
```json
{
  "schema_version": 1,
  "id": "ui",
  "plugin_name": "gravity-ui",
  "role": "Studio interactif de co-design UI/UX (prototypes, localhost et Cibler UI [UX-PIN])",
  "storage": {
    "subdir": "ui",
    "env_override": "GRAVITY_UI_HOME"
  },
  "commands": [
    "/gravity-ui"
  ],
  "capabilities": [
    "ui-studio",
    "ux-pin-targeting",
    "localhost-proxy",
    "generative-ui-overlay"
  ],
  "ui": {
    "mode": "mcp-app",
    "target": "gravity-ui"
  },
  "signals": {
    "produces": [
      "ui-pins-state"
    ],
    "consumes": []
  },
  "dashboard": {
    "provider_script": "scripts/dashboard_provider.py",
    "views": [
      "health",
      "ui-summary"
    ],
    "actions": []
  },
  "capture_policy": {
    "commands": [
      "/gravity-ui"
    ],
    "exclude_subcommands": [
      "status",
      "help",
      "overlay"
    ],
    "consultative_bypass": true,
    "label_prefix": "ui"
  }
}
```

### `C-UI-2` — Contrat MCP App SEP-1865 (`gravity-ui`)
- **Outil modèle+app :** `open_gravity_ui_studio`
  - Entrées optionnelles (supporte `{}` pour lancement entrypoint `aux_pane`/`global`) : `source_type` (`"prototype" | "url" | "last"`), `url` (`http://localhost:<port>...`), `html_path` (chemin relatif workspace ou absolu autorisé), `html` (markup inline), `view_name`, `viewport` (`desktop|tablet|mobile|aux_narrow|aux_wide|fluid`), `theme` (`auto|light|dark`), `scenario`.
  - `_meta.ui`: `{"resourceUri": "ui://gravity-ui/studio.html", "visibility": ["model", "app"]}`
  - `_meta["com.google.antigravity/ui"]`: `{"entrypoints": [{"type": "aux_pane", "title": "Gravity UI"}, {"type": "global", "title": "Gravity UI"}]}`
- **9 outils `visibility: ["app"]` (`0` token LLM) :** `ui_get_state`, `ui_load_source`, `ui_set_viewport`, `ui_set_theme`, `ui_set_scenario`, `ui_upsert_pin`, `ui_delete_pin`, `ui_clear_pins`, `ui_export_pins`.
- **Ressource UI :** `ui://gravity-ui/studio.html`, MIME `text/html;profile=mcp-app`, `_meta.ui`:
  - `prefersBorder: false`
  - `csp.frameDomains: ["http://127.0.0.1:<P>"]` *(port réservé à l'initialisation du serveur MCP)*
  - `csp.connectDomains: ["http://127.0.0.1:<P>"]` *(pour lecture/sync état proxy si besoin)*

### `C-UI-3` — Protocole `postMessage` (`gravity-ui:v1`)
- Toutes les trames échangées entre `studio_js.py` (parent MCP App) et l'iframe cible (`srcdoc` ou `http://127.0.0.1:<P>/`) portent :
  - `channel: "gravity-ui:v1"`
  - `token: "<session_token>"` (généré par `secrets.token_urlsafe(24)` à l'ouverture de session)
  - `type`: `"ui:set-targeting"` | `"ui:set-theme"` | `"ui:set-scenario"` | `"ui:sync-pins"` | `"ui:focus-pin"` (Studio -> Overlay) ; `"overlay:ready"` | `"overlay:pin-upsert"` | `"overlay:pin-delete"` | `"overlay:send-batch"` | `"overlay:state"` (Overlay -> Studio).
- Validation stricte côté Studio : vérifier `event.source === iframe.contentWindow`, `data.channel === "gravity-ui:v1"`, `data.token === activeSessionToken`, et `event.origin` égal à `"http://127.0.0.1:<P>"` (proxy) ou `"null"` / `window.location.origin` (pour `srcdoc`).

### `C-UI-4` — Endpoints réservés du reverse-proxy (`/__gravity_ui/*`)
- `GET /__gravity_ui/overlay.js?tok=<tok>` : sert le moteur `Cibler UI` compilé (`application/javascript; charset=utf-8`, `Cache-Control: no-store`).
- `GET /__gravity_ui/pins?tok=<tok>&sid=<session_id>` : retourne les épingles persistées de la session (permet la reprise après rechargement page ou ouverture navigateur).
- `POST /__gravity_ui/pins?tok=<tok>&sid=<session_id>` : upsert/delete atomique d'épingles depuis l'iframe ou le navigateur externe (vérifie `tok` et `Origin` loopback).
- `GET /__gravity_ui/health?tok=<tok>` : statut proxy + port cible pour diagnostic `SPI-1` / `cli.py`.
- Tout autre chemin `/` ou `/...` est transmis en HTTP/1.1 à la cible loopback (méthodes `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, en filtrant les headers hop-by-hop).

### `C-UI-5` — Stockage `$GRAVITY_HOME/ui/` & Exclusions Bundle
- Résolution via `_shared`: `$GRAVITY_UI_HOME` > `$GRAVITY_HOME/ui/` > `~/.gemini/gravity/ui/`.
- Fichiers gérés :
  - `sessions/<session_id>.json` : métadonnées source (type, URL/hash, viewport, thème, scénario, liste des `[UX-PIN]` persistés).
  - `state.json` : dernière session ouverte et préférences Studio.
  - `previews/` : copies temporaires bornées (nettoyées à l'expiration > 24 h) pour aperçu navigateur de prototypes `srcdoc`.
  - `proxy.json` : descripteur éphémère de runtime (`pid`, `port`, `started_at`) — **exclu de tout export bundle ZIP** (comme `*.lock`).

### `C-UI-6` — Contrat `SPI-1` (`scripts/dashboard_provider.py`)
- `--view health --json` : retourne `{ok, status, module_id: "ui", mcp_ready, proxy_port, active_sessions, total_pins, warnings[]}`.
- `--view ui-summary --json` : retourne résumé lecture seule des dernières sessions UI et lots `[UX-PIN]` sans dépasser le budget `450 000` B.
