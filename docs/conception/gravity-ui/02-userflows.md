# 02 — Userflows bout-en-bout (`gravity-ui`)

> **Document :** `docs/conception/gravity-ui/02-userflows.md` · **Statut :** Planification Phase 2 (`SPEC-UI-01` `validated`)
> **Documents associés :** [`00-INDEX.md`](00-INDEX.md) · [`01-cahier-des-charges.md`](01-cahier-des-charges.md) · [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md)

---

## Vue d'ensemble des 5 familles de parcours (`F1–F5`)

| Famille | Scénario | Coût tokens LLM | Surface(s) |
|---|---|---|---|
| **`F1`** | Co-design d'un prototype HTML/CSS/JS autonome (`srcdoc` ou `generative_ui`) | `0` token pendant le ciblage (1 appel outil initial si demandé par prompt) | MCP App `aux_pane` / Artefact `generative_ui` |
| **`F2`** | Inspection d'une app web locale (`localhost:<port>`) + bascule navigateur | `0` token pendant toute la navigation et l'épinglage | MCP App + Proxy `127.0.0.1:<P>` + Navigateur |
| **`F3`** | Boucle `Cibler UI` rafale, marqueurs `#1..#N`, inspecteur visuel & envoi `[UX-PIN]` | `0` token jusqu'à `Envoyer à l'agent` / `Attacher` | Studio + Overlay DOM |
| **`F4`** | Intégration écosystème (`gravity` Core `SPI-1` & `gravity-metrics` `SPI-2`) | `0` token en consultation `Système` | Dashboard `gravity` + `gravity-metrics` |
| **`F5`** | Installation, validation stricte, dégradation hors-MCP, Snap Linux & Windows | `0` token (`cli.py`, `validate.py`, `install.py`) | CLI / OS |

---

## `F1` — Co-design prototype HTML autonome (`srcdoc` & `generative_ui`)

### `F1.A` Parcours nominal dans le Studio MCP App (`aux_pane`)
1. L'utilisateur demande `/gravity-ui prototype <description>` ou clique sur l'entrée **`Gravity UI`** dans le menu `+` du panneau latéral (`aux_pane`).
2. Si invoqué par l'agent, l'agent génère ou charge le prototype HTML et appelle `open_gravity_ui_studio(source_type="prototype", html=..., view_name="...", scenarios=[...])`. Si ouvert depuis `+`, le Studio charge la dernière session active (`$GRAVITY_HOME/ui/state.json`) ou affiche un écran d'accueil avec exemples et champ `URL localhost` / `Charger fichier HTML`.
3. Le Studio crée/charge la session atomiquement sous `$GRAVITY_HOME/ui/sessions/<sid>.json` avec un `session_token` unique et rend le prototype dans un `<iframe sandbox="allow-scripts allow-same-origin">` en injectant `cibler_ui_js` dans le `srcdoc`.
4. L'utilisateur bascule les viewports (`Desktop 1280` -> `Mobile 375` -> `aux_pane 420`), le thème (`Clair` / `Sombre`) et les scénarios (`default` -> `empty` -> `error`) à **0 token LLM**.

### `F1.B` Variante artefact `generative_ui` autonome (inline / side-pane)
1. Lorsque l'agent génère un artefact HTML rapide via la skill `generative_ui` (sans passer par le serveur MCP `gravity-ui`), il embarque le snippet produit par `scripts/cli.py export-overlay` (ou lit le module JS SSOT).
2. L'artefact dispose exactement du même moteur `Cibler UI` (`↑`/`↓`, fil d'Ariane, inspecteur visuel, pastilles `#1..#N`) avec son dock flottant bas (`Copier pour Antigravity (N)`, `Liste (N)`, `Quitter`).
3. L'utilisateur copie le lot `[UX-PIN]` généré en 1 clic et le colle dans la conversation.

### Branches d'erreur (`F1`)
- **Fichier `html_path` inexistant, hors racine ou symlink/jonction (`EC-UI-5`) :** rejet fail-closed (`isError: true`), aucune lecture disque.
- **Taille HTML `> 2 MiB` :** refus propre avec message explicatif (orientation vers mode `localhost` si bundle lourd).

---

## `F2` — Inspection d'une app web locale (`localhost:<port>`)

### Parcours nominal
1. L'utilisateur lance son serveur local (ex. Vite `localhost:5173`, Next `localhost:3000`, serveur Python `localhost:8000`) et saisit l'URL dans le Studio (ou demande `/gravity-ui http://localhost:5173`).
2. `open_gravity_ui_studio` / `ui_load_source` soumet l'URL à `core/url_policy.py`.
3. Une fois validée loopback strict (`EC-UI-1`), le serveur MCP démarre ou reconfigure le reverse-proxy loopback sur son port réservé `127.0.0.1:<P>` (déjà présent dans `_meta.ui.csp.frameDomains`).
4. L'iframe du Studio charge `http://127.0.0.1:<P>/?__ux_sid=<sid>&__ux_tok=<tok>`.
5. Le proxy transmet `/` vers `http://localhost:5173/`, laisse passer les assets absolus (`/src/main.tsx`, `/assets/*`, `/api/*`), décompresse si `gzip`, retire `X-Frame-Options` / `frame-ancestors` (`EC-UI-6`), et injecte `<script src="/__gravity_ui/overlay.js?tok=<tok>&sid=<sid>">` avant `</body>`.
6. L'utilisateur navigue dans son app normalement quand `Cibler UI` est inactif ; dès qu'il clique **`Cibler UI`**, les clics sont interceptés pour épingler des `[UX-PIN]`.

### Variante « Ouvrir dans le navigateur » synchronisée
1. Si une app nécessite le HMR WebSocket complet ou les DevTools navigateur complets, l'utilisateur clique **`Ouvrir dans le navigateur`**.
2. `studio_js.py` appelle `app.openLink("http://127.0.0.1:<P>/?__ux_tok=<tok>&__ux_sid=<sid>")`.
3. L'utilisateur épingle ses `[UX-PIN]` dans Chrome/Firefox ; `overlay.js` pousse chaque épingle via `POST /__gravity_ui/pins`.
4. De retour dans Antigravity, le Studio affiche immédiatement les épingles synchronisées prêtes pour `Envoyer à l'agent`.

### Branches d'erreur (`F2`)
- **URL non loopback (`https://...`, `192.168.x.x`, `169.254.x.x`) (`EC-UI-1`) :** refus immédiat par `url_policy.py` avant toute socket.
- **App locale non démarrée (`EC-UI-2`) :** le proxy retourne `502` propre + message `Serveur local inaccessible sur localhost:<port>` + bouton `Réessayer` dans le Studio.
- **Port dynamique HMR / CSP stricte (`EC-UI-6`) :** notice discrète « HMR navigateur recommandé » + lien direct `Ouvrir dans le navigateur`.

---

## `F3` — Boucle `Cibler UI` rafale, marqueurs `#1..#N`, inspecteur & transport

```text
[Activer Cibler UI]
   │
   ├─► Survol DOM -> remontée contrôle parent -> double cadre + étiquette [↑/↓ i/N]
   │      └─ Touches ↑ / ↓ -> ajuste profondeur cible en direct
   │
   ├─► Clic gauche -> Popover ancré (<= 560 px) :
   │      ├─ Fil d'Ariane cliquable (Zone > Parent > Cible)
   │      ├─ Inspecteur visuel léger (W×H, pad/gap, font, couleur, contraste WCAG 2.1)
   │      ├─ Case opt-in [+ Styles] (décochee par défaut)
   │      └─ Textarea 4 lignes + aperçu temps réel [UX-PIN]
   │
   ├─► Validation :
   │      ├─ Entrée          -> Persiste (#k), épingle pastille sur élément, garde Cibler UI actif
   │      ├─ Shift+Entrée    -> Saut de ligne dans consigne
   │      └─ Ctrl/Cmd+Entrée -> Persiste (#k) + déclenche action principale (Envoyer ou Copier)
   │
   └─► Gestion & Transport du lot (Dock) :
          ├─ Pastille #k cliquable sur la page -> rouvre popover en édition
          ├─ Liste (N) -> modale édition inline / suppression / Vider
          ├─ [Envoyer à l'agent]  -> app.sendMessage(lot) -> marque lot envoyé / vide ou archive
          ├─ [Attacher]           -> app.updateModelContext(lot) -> pilule sur prochain message
          └─ [Copier]             -> clipboard + fallback textarea.select()/execCommand
```

### Règles de dégradation du transport (`EC-UI-3`)
- **En vue `aux_pane` (capacités `message` + `updateModelContext` présentes) :** bouton principal **`Envoyer à l'agent (N)`**, bouton secondaire **`Attacher`**, bouton tertiaire **`Copier`**.
- **En vue `global` ou artefact `generative_ui` (sans `message`) :** `Envoyer` et `Attacher` masqués ; **`Copier pour Antigravity (N)`** devient l'action principale.
- **En cas de fermeture brutale de la vue (`EC-UI-4`) :** aucune épingle n'est perdue grâce à la persistance eager `ui_upsert_pin` -> `$GRAVITY_HOME/ui/sessions/<sid>.json`.

---

## `F4` — Intégration écosystème (`gravity` Core `SPI-1` & `gravity-metrics` `SPI-2`)

1. **`gravity` Core (`SPI-1`) :**
   - Lors de `/gravity init` ou `/gravity status`, `gravity` découvre `gravity-ui/plugin/config/module.json` (`ui.mode: "mcp-app"`) et l'enregistre dans `$GRAVITY_HOME/core/modules.json`.
   - Dans l'onglet **`Système`** du Dashboard `gravity`, la carte **`gravity-ui`** s'alimente via `scripts/dashboard_provider.py --view health` (statut MCP/proxy, nombre de sessions UI, nombre d'épingles).
2. **`gravity-metrics` (`SPI-2`) :**
   - Lors d'une session `/gravity-ui <cible>`, le hook `PreInvocation` de `gravity-metrics` lit dynamiquement `capture_policy` dans `core/modules.json` et démarre la fenêtre de capture `ui-<slug>` sans aucun hardcoding dans `gravity-metrics`.
   - Les sous-commandes rapides `/gravity-ui status`, `help`, `overlay` sont ignorées (`exclude_subcommands`).

---

## `F5` — Installation, validation & portabilité (`Linux Snap` / `Windows`)

1. **Installation (`install.py` / `ecosystem_install.py`) :**
   - `python3 install.py --scope global --strict` (via `_shared.installer_core`) copie `plugin/` vers `~/.gemini/config/plugins/gravity-ui/`.
   - Sur Windows sans exécutable `python3` natif, `fix_python_cmd` réécrit automatiquement `"command": "python3"` -> `"python"` ou `"py -3"` uniquement sur la copie installée (`mcp_config.json` source conserve `"python3"`).
   - Enregistrement automatique dans `$GRAVITY_HOME/core/sources.json`.
2. **Validation (`validate.py --strict` / `audit_ecosystem.py`) :**
   - Vérifie `plugin.json` (9 champs), `module.json`, `_shared` SHA-256 (`sync_shared.py --check`), taille `< 800 L`, `0` `innerHTML` / `eval` / URL externe, `SKILL.md <= 160` car.
   - Sous **Linux Snap** (`/snap/bin/agy`, `EC-6`), `validator_core` copie temporairement `plugin/` dans un répertoire non caché avant d'appeler `agy plugin validate` puis nettoie en `finally`.
