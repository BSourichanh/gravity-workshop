# Guides UX, `/gravity help` & garde-fous

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-parcours-utilisateur-docs-ux.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
`gravity` Core (`plugin/mcp/`, `plugin/dashboard/`) expose désormais la MCP App unifiée complète (5 providers dédiés + carte OCP). Ce lot dote le hub `gravity/docs/` des **4 guides utilisateur** de référence (Windows PowerShell & POSIX bash), ajoute **`/gravity help`** (`init_env.py --guide`) en lecture seule sans altérer `-h`/`--help`, et automatise les garde-fous UX (`suggestedPrompts` + liens Markdown relatifs + présence/budget `<= 15 Ko` des 4 guides) dans `plugin/scripts/validate.py --strict`.

## Décisions figées
- **Source de vérité DRY unique (`gravity/docs/`, chacun `<= 15 Ko`, UTF-8 sans BOM, LF) :**
  1. `docs/getting-started.md` *(Démarrage J0 : prérequis Python 3.10+/`agy`/Git, 3 paliers *Essentiel* / *Pilotage* / *Multi-projets*, séquences copiables **Windows PowerShell** et **POSIX bash**, `ecosystem_install.py --tier`, `/gravity init`, `/gravity doctor`, MCP App unifiée sans édition de `config.json`, check-list 5 points).*
  2. `docs/user-journey.md` *(Diagramme **Mermaid** `flowchart LR` labels quotés sans HTML, scénario fil rouge annoté selon Paliers 1/2/3, matrice 7 phases Commande/Stockage `$GRAVITY_HOME`/Coût tokens/Résultat, frontières d'or `gravity-studio` / `dev` vs `main` / `audits/code/` vs `audits/agents/`).*
  3. `docs/command-cheatsheet.md` *(Matrice « Je veux… → Utiliser… » incluant `/gravity [init|status|modules|doctor|dashboard|help]`, `/gravity-workflow [quick|standard|deep|evo] [--no-verify]`, `/caveman`, `/gravity-metrics [start|stop|pending|archive]`, `/gravity-bridge`, `/gravity-architect`, `/learn` natif, combinaisons gagnantes et anti-patterns).*
  4. `docs/troubleshooting-and-lifecycle.md` *(Mises à jour `ecosystem_install.py --update`, migration legacy 4 étapes `init_env.py --migration-plan`, dépannage Windows/POSIX : `python3`, `agy plugin list`, arrêt/retrait sidecar `4789`, BOM/LF, `--offline`, Bridge `depth>=1`, désinstallation `--uninstall`).*
- **`docs/README.md` réorganisé en 2 sections** (*Parcours Utilisateur & UX* + *Architecture, Standards & Roadmap*), mis en avant dans `README.md` et `plugin/README.md`, + section *5. Hygiène UX & Documentation* (puis *6. Vérifications*) ajoutée dans `docs/repo-standard.md`.
- **`/gravity help` (`plugin/scripts/init_env.py --guide`) :**
  - Drapeau `--guide` dans le groupe mutuellement exclusif (`--status`, `--check`, `--migration-plan`, `--dashboard`, `--guide`) — **ne jamais modifier `-h`/`--help`**.
  - 100 % lecture seule, zéro écriture disque.
  - Sortie texte ultra-courte **`<= 20` lignes** : boucle rapide en 3 temps, commandes disponibles selon les modules réellement découverts, pointeurs vers les 4 guides `docs/`. Avec `--json` : `{"mode": "guide", "ok": true, "installed_modules": [...], "quickstart": [...], "commands": {...}, "docs": [...]}`.
- **Budgets D4 stricts :** `plugin/rules/AGENTS.md` doit rester **`<= 600` octets** (actuellement `488 o`, zéro frontmatter YAML), `plugin/skills/gravity/SKILL.md <= 6 000` octets (`description <= 160` car.), `AGENTS.md <= 2 500` octets.
- **Garde-fous `plugin/scripts/validate.py` :**
  - `_validate_manifest()` : chaque entrée de `suggestedPrompts` `<= 100` car. ; tout prompt commençant par `/` doit contenir ` — ` (ou ` - `) suivi d'un résumé non vide.
  - `_validate_skills()` : vérifier `"help"` dans les sous-commandes de `skills/gravity/SKILL.md`.
  - `_validate_markdown_links(root, report)` : vérifier les liens Markdown relatifs locaux (hors `http(s)://`, `#`, `mailto:`, `customization://`, blocs de code) dans `plugin/README.md`, `plugin/skills/*/SKILL.md`, et si `root.name == "plugin"` et `(root.parent / "docs").is_dir()` dans `../README.md` et `../docs/*.md`, ainsi que la présence et le budget `<= 15 Ko` des 4 guides UX.

## Périmètre
- **Inclus :** `docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle,README,repo-standard}.md`, `README.md`, `plugin/README.md`, `plugin/scripts/init_env.py`, `plugin/skills/gravity/SKILL.md`, `plugin/rules/AGENTS.md` (`<= 600 o`), `plugin/scripts/validate.py`, tests isolés `TemporaryDirectory` (`tests/test_init_env_guide.py` / `tests/test_validate_ux.py` ou extensions `tests/test_init_env.py` + `tests/test_validate.py`), `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** NE PAS modifier `plugin/plugin.json` (`version` reste `"0.2.0"`), `plugin/dashboard/` ou `plugin/mcp/`, ni faire de `git commit`/`git push`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/init_env.py --guide` <= 20 lignes et `init_env.py --help` inchangé.
- [x] Commandes passées avec 0 erreur depuis `../gravity` :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-c45645` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `14ccdfd` poussé sur `origin/dev` (`docs(ux): add 4 user guides, /gravity help (--guide), and validate.py UX guards`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` **`55/55` OK**, 4 guides `<= 6 986 o`, `rules/AGENTS.md` `499 o`, `SKILL.md` `2 262 o`, 15/15 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity,gravity-workflow` OK (`core/modules.json` `5/5 valid`).
