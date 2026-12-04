# 00 — Index maître du dossier de conception `gravity-ui`

> **Document :** `docs/conception/gravity-ui/00-INDEX.md` · **Statut :** Exécution achevée sur `dev` (`SPEC-UI-01` `done`)
> **Portée :** 5e module plugin autonome `../gravity-ui` (`DEC-ARCH-01` Option C2) + points d'intégration minimaux dans `../gravity` et `gravity-workshop`
> **Spécification associée :** [`SPEC-UI-01`](../../../specs/archive/2026-12-04-gravity-ui-module.md)

---

## 1. Navigation du dossier complet (`00..04`)

Ordre de lecture recommandé pour tout relecteur, planificateur ou auditeur :

| Ordre | Fichier | Rôle normatif | Couverture principale |
|---|---|---|---|
| **1** | [`00-INDEX.md`](00-INDEX.md) *(ce document)* | Index maître, synthèse exécutive, décisions `DEC-UI-01..05` et matrice de traçabilité `R1–R5` / `AC-1..AC-6`. | `R1–R5`, `AC-1..AC-6`, `DEC-UI-01..05` |
| **2** | [`01-cahier-des-charges.md`](01-cahier-des-charges.md) | Périmètre v1 vs backlog v2, **14 groupes fonctionnels (`#1–#14`)**, grammaire `[UX-PIN]` v2, **6 cas limites (`EC-UI-1..6`)** et **6 contrats (`C-UI-1..6`)**. | `R1–R5`, `#1–#14`, `EC-UI-1..6`, `C-UI-1..6` |
| **3** | [`02-userflows.md`](02-userflows.md) | Userflows bout-en-bout sur **5 familles (`F1–F5`)** (prototypes `srcdoc` / `generative_ui`, `localhost` proxy + navigateur, rafale `Cibler UI`, `SPI-1`/`SPI-2`, install/Windows/Snap). | `F1–F5`, `EC-UI-1..6` |
| **4** | [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md) | Architecture Hexagonale & DDD, arborescence cible `../gravity-ui`, **4 diagrammes Mermaid** (topologie, SSOT JS, séquence proxy, états `Cibler UI`) et modèle de sécurité. | `DEC-UI-01..05`, `SPI-1/2/4`, sécurité |
| **5** | [`04-plan-execution.md`](04-plan-execution.md) | Plan incrémental `U1–U5` calibré `<= 5` fichiers code/task (`waves.py`), impacts `../gravity` & `gravity-workshop`, et commandes de vérification. | `U1–U5`, `AC-1..AC-6`, `SPEC-UI-01` |

---

## 2. Synthèse exécutive & Décisions contraignantes (`DEC-UI-01..05`)

**Vision produit :** `gravity-ui` est un studio de co-design et d'itération UI/UX interactive sans capture d'écran, permettant d'inspecter aussi bien des **prototypes HTML/CSS/JS autonomes** (maquettes, Dashboard, artefacts `generative_ui`) que des **applications web locales (`localhost:<port>`)**, puis de renvoyer à l'agent des retours structurés `[UX-PIN]` en un clic.

| ID | Décision contraignante | Justification & invariants clés |
|---|---|---|
| **`DEC-UI-01`** | **5e dépôt plugin autonome `../gravity-ui` aligné `DEC-ARCH-01`** | Suit 100 % `templates/repo-standard.md` : Python 3.10+ stdlib uniquement, `< 800 L`/fichier, `plugin.json` (9 champs), `config/module.json` (`ui.mode: "mcp-app"` déjà accepté par `audit_checks.py::ALLOWED_UI_MODES`), `plugin/_shared/` SHA-256 (`sync_shared.py`), stockage `$GRAVITY_HOME/ui/` (`$GRAVITY_UI_HOME`). |
| **`DEC-UI-02`** | **Architecture hybride : MCP App `aux_pane` + overlay `generative_ui`** | Le Studio principal tourne en MCP App SEP-1865 (`ui://gravity-ui/studio.html`, `aux_pane` + `global`) avec envoi natif `app.sendMessage()` et `app.updateModelContext()`. Le moteur JS `Cibler UI` reste une source unique (`cibler_ui_js.py`, pur DOM sans `innerHTML`) réutilisable dans tout artefact `generative_ui` (fallback dock copier-coller). |
| **`DEC-UI-03`** | **Reverse-proxy loopback stdlib `127.0.0.1:<P>` monté à la racine `/`** | Pour inspecter une app `localhost:<port>` sans modifier le projet cible ni casser la Same-Origin Policy, le serveur démarre un proxy HTTP loopback sur port éphémère réservé `127.0.0.1:<P>` (déclaré dès `resources/read` dans `_meta.ui.csp.frameDomains`), servant la cible à la racine `/` (préserve `/assets/*`, `/@vite/*`, `/api/*`), injectant `<script src="/__gravity_ui/overlay.js?tok=<tok>">` dans les réponses HTML et synchronisant un éventuel onglet navigateur externe via `POST /__gravity_ui/pins`. |
| **`DEC-UI-04`** | **Format `[UX-PIN]` v2 hybride progressif** | Conserve par défaut la ligne compacte du prototype (`[UX-PIN #N] Vue: <vue> (<viewport>) · Zone: <zone> › Cible: <type "libellé"> — <consigne>`), résout automatiquement la zone en 3 niveaux (`data-ux-id` -> `data-testid`/`id`/landmark ARIA -> sélecteur CSS court `<= 3` segments filtrant utilitaires Tailwind et IDs générés), et n'ajoute la sous-ligne `Styles: ...` (issue de l'inspecteur visuel léger) que si la case opt-in **`+ Styles`** est cochée. |
| **`DEC-UI-05`** | **Intégration écosystème complète `SPI-1` & `SPI-2`, zéro couplage inverse** | Déclare `scripts/dashboard_provider.py` (`--view health`, `--view ui-summary`) dans `module.json` pour `gravity` Core (`SPI-1`) et `capture_policy` sur `/gravity-ui` (excluant `status`, `help`, `overlay`) pour `gravity-metrics` (`SPI-2`). Zéro dépendance vers `gravity-workflow` ou `gravity-architect`. |

---

## 3. Matrice de traçabilité (`R1–R5`, `AC-1..AC-6`)

| Exigence / Critère | Intitulé synthétique | Sections couvrantes | Jalon(s) |
|---|---|---|---|
| **`R1` / `AC-1`** | Socle dépôt `../gravity-ui` conforme `DEC-ARCH-01`, `100 %` Python 3.10+ stdlib, `< 800 L`, `plugin/_shared/` SHA-256 | [`01 § 1, § 2 (#12, #14)`](01-cahier-des-charges.md), [`03 § 2`](03-architecture-et-diagrammes.md), [`04 § 1 (U1)`](04-plan-execution.md) | `U1`, `U5` |
| **`R2` / `AC-2`** | Moteur SSOT `Cibler UI` pur DOM (hiérarchie, `↑/↓`, fil d'Ariane, épingles `#1..#N`, inspecteur visuel & contraste WCAG 2.1, `[UX-PIN]` v2, export `generative_ui`) | [`01 § 2 (#6–#9), § 3`](01-cahier-des-charges.md), [`02 § F1, F3`](02-userflows.md), [`03 § 3.2, § 3.4`](03-architecture-et-diagrammes.md) | `U2` |
| **`R3` / `AC-3`** | MCP App Studio SEP-1865 (`open_gravity_ui_studio` + 9 outils app-only, `srcdoc`, multi-viewports, thème, scénarios, `sendMessage`/`updateModelContext`/persistance eager `$GRAVITY_HOME/ui/`) | [`01 § 2 (#2, #3, #10, #11), § 4 (EC-UI-3, EC-UI-4), § 5`](01-cahier-des-charges.md), [`02 § F1, F3`](02-userflows.md) | `U3` |
| **`R4` / `AC-4`** | Reverse-proxy loopback `127.0.0.1:<P>` sécurisé (anti-SSRF, token session, CSP, injection `overlay.js`, mode navigateur synchronisé) | [`01 § 2 (#4, #5), § 4 (EC-UI-1, EC-UI-2, EC-UI-6), § 5`](01-cahier-des-charges.md), [`02 § F2`](02-userflows.md), [`03 § 3.3, § 4`](03-architecture-et-diagrammes.md) | `U4` |
| **`R5` / `AC-5`** | Intégration `SPI-1` (`dashboard_provider.py`), `SPI-2` (`capture_policy`), enregistrement `../gravity/scripts/*` et `projects.json` | [`01 § 2 (#1, #13), § 5`](01-cahier-des-charges.md), [`02 § F4, F5`](02-userflows.md), [`03 § 3.1`](03-architecture-et-diagrammes.md) | `U5` |
| **`AC-6`** | Garde-fous sécurité fail-closed (`EC-UI-1..6`), portabilité Linux Snap / Windows et validation `audit_ecosystem.py --verify-parallel --strict --check-installed` (`5/5`) | [`01 § 4`](01-cahier-des-charges.md), [`02 § F5`](02-userflows.md), [`03 § 4`](03-architecture-et-diagrammes.md), [`04 § 2–3`](04-plan-execution.md) | `U1–U5` |
