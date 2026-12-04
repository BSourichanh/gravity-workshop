# Task — `gravity-ui` : Moteur SSOT `Cibler UI`, export overlay & UI Studio

- **Task ID :** `TASK-UI-03`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `3`
- **Nom de vague :** `Moteur Cibler UI & Interface Studio`
- **Dépôt cible :** `gravity-ui` (`../gravity-ui`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w2-gravity-ui-core-domain-and-session-store`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Construire la source unique de vérité JS pur DOM `Cibler UI` (`plugin/mcp/ui/cibler_ui_js.py`), son assembleur d'export autonome `generative_ui` (`plugin/core/overlay_bundle.py`) et toute l'interface du Studio MCP App (`styles.py`, `studio_js.py`, `studio_html.py`) sans aucun `innerHTML`, `eval` ni URL externe, sous le budget `< 450 Ko`.

## Décisions figées
- Décision 1 : `cibler_ui_js.py` (`<= 650 L`) construit tout son DOM via `createElement` + `textContent` uniquement (`0` `innerHTML`/`eval`), inclut remontée intelligente au contrôle parent, double surlignage zone/cible, navigation clavier `↑`/`↓`, fil d'Ariane cliquable, pastilles `#1..#N` ré-éditables + état détaché, inspecteur visuel léger + contraste WCAG 2.1 (`contraste: n/a (fond composite)` si transparent/dégradé), filtre anti-Tailwind/anti-hash 3 niveaux et format `[UX-PIN]` v2 (`+ Styles` opt-in).
- Décision 2 : `overlay_bundle.py` réutilise exclusivement `cibler_ui_js.py` pour produire `overlay.js` et l'export HTML autonome `generative_ui` avec dock flottant et bouton `Copier pour Antigravity (N)`.
- Décision 3 : `styles.py` n'utilise que des tokens CSS sémantiques Antigravity (`0` URL ext.) ; `studio_js.py` gère `app.connect()`, `hostCapabilities` (`EC-UI-3`), file `<= 4` appels parallèles, presets viewports + orientation, switch thème `Auto`/`Clair`/`Sombre`, scénarios, persistance eager `ui_upsert_pin`/`ui_delete_pin` (`EC-UI-4`), `postMessage` sécurisé par token vers `iframe` `srcdoc`, et bouton `Ouvrir dans le navigateur` (`app.openLink`).
- Décision 4 : `studio_html.py` génère le HTML5 brut non minifié (`< 450 000 B`, `0` `innerHTML`, `0` `eval`).

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/cibler_ui_js.py` *(code — SSOT JS pur DOM `Cibler UI`)*
  - `plugin/core/overlay_bundle.py` *(code — export `overlay.js` & `generative_ui`)*
  - `plugin/mcp/ui/styles.py` *(code — CSS tokens sémantiques)*
  - `plugin/mcp/ui/studio_js.py` *(code — bridge SEP-1865, viewports, thème, transport)*
  - `plugin/mcp/ui/studio_html.py` *(code — assembleur HTML5 pur DOM `< 450 Ko`)*
  - `plugin/mcp/__init__.py` *(plomberie, hors quota)*
  - `plugin/mcp/ui/__init__.py` *(plomberie, hors quota)*
  - `tests/test_cibler_ui_dom.py` *(test, non-code)*
  - `tests/test_studio_ui.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout serveur stdio MCP, proxy HTTP ou CLI réservé aux vagues suivantes

## Ancres exactes
- *(Création de nouveaux fichiers sous `plugin/mcp/ui` et `plugin/core` — aucune ancre préexistante requise.)*

## Invariants à respecter
- Branche `dev` (`../gravity-ui`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, zéro `innerHTML`/`eval`/URL externe, zéro `localStorage` comme source de vérité, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `cibler_ui_js` et `studio_js` validés syntaxiquement (`node --check` si disponible), `0` occurrence `innerHTML`/`eval`/URL externe.
- [ ] `render_studio_html()` produit `< 450 000 B` ; `overlay_bundle` génère un bundle autonome valide.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers créés, taille exacte en octets de `render_studio_html()`, résultats `node --check` / tests DOM / tests Studio et confirmation `CHANGELOG.md`.
