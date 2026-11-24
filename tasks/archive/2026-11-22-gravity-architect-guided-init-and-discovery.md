# `gravity-architect` : init guidé, `--discover` & `--add` (`v0.3.0`)

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev` *(préparer `0.3.0` sur `dev` ; aucun merge `main`, tag ni push)*
- **Spec source :** `specs/2026-11-22-architect-guided-init-and-discovery.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `4b8167f`)*

---

## Contexte & Objectif
Aujourd'hui, `/gravity-architect init` génère un `projects.json` vide (`"projects": []`, `"watches": []`), ce qui force l'utilisateur soit à éditer du JSON à la main (dont ~45 lignes pour la veille Google Antigravity), soit à taper une longue commande CLI `--project id=chemin`, puis à relancer manuellement une première synchronisation.

L'objectif pour **`gravity-architect v0.3.0`** est de transformer cet onboarding en un flux **hybride, sûr et rapide** :
1. Découverte Python 0-token en lecture seule (`--discover`), sans scan implicite hors du dossier courant.
2. Presets intégrés (`--watch antigravity`, `--watch-url`, `--public-mode`) et ajout incrémental minimaliste (`--add`).
3. Orchestration guidée dans `SKILL.md` (`ask_question` dans le chat + enchaînement automatique sur la 1re synchro et le scellement `--ack-editorial`).

---

## Décisions figées
1. **Onboarding hybride (`--discover --json` + `ask_question`) :** aucune boucle `input()` interactive dans le terminal ; la CLI reste 100 % non-interactive et scriptable.
2. **Zéro scan implicite hors du dossier courant :**
   - `init_workspace.py --discover [--scan-dir <dir>] [--json]` scanne par défaut uniquement `--workspace` (`./`, profondeur 1, hors répertoire atelier et dossiers `.xxx`).
   - Il ne scanne **jamais** `../` automatiquement si `./` est vide ; côté `SKILL.md`, si `candidates` est vide, l'agent demande via `ask_question` le dossier à scanner (en proposant `../` comme raccourci rapide) ou des chemins directs, puis relance `--discover --scan-dir <cible> --json`.
3. **Extraction DRY par dépôt (réutiliser `sync_tracking.py`) :**
   - Ajouter `SCRIPT_DIR` à `sys.path` si absent et importer depuis `sync_tracking` (`detect_plugin_manifest`, `derive_validator_script`, `detect_version_source`, `run_readonly_cmd` — autorisé par `ALLOWED_LOCAL_MODULES`).
   - Détecter tout dossier contenant `.git` (répertoire ou fichier gitdir) et extraire :
     - `id` : nom du dossier normalisé (`[a-z0-9_-]`, conforme `PROJECT_ID_RE`),
     - `name` : `displayName` du manifeste plugin sinon titre lisible depuis `id`,
     - `path` : relatif POSIX (`os.path.relpath(repo_dir, ws_root)` converti en `/`) si sur le même volume/lecteur, sinon chemin absolu résolu,
     - `preset` : `"antigravity-plugin"` si `detect_plugin_manifest(...)` trouve un manifeste, sinon `"generic"`,
     - `plugin_manifest` & `validator_script` (si `antigravity-plugin` ou trouvés),
     - `main_branch` : `main` si existante, sinon `master` si existante, sinon branche courante,
     - `default_dev_branch` : `dev` si la branche existe localement, sinon `main_branch`,
     - `role` : `description` de `plugin.json` / `package.json` / `pyproject.toml`, sinon 1re phrase non-titre de `README.md` (tronquée proprement), sinon `"Projet suivi (<id>)"`,
     - `has_changelog`, `has_agents`.
4. **Initialisation enrichie & rétro-compatible (`init_workspace.py`) :**
   - `--project` accepte `id=chemin` (existant) **et** `<chemin>` seul (auto-détection complète).
   - Chaque projet utilise son preset détecté sauf si `--preset` est explicitement fourni par l'appelant CLI (si `--preset` est omis, le `default_preset` de `projects.json` vaut `"antigravity-plugin"` si tous les projets sont des plugins, sinon `"generic"`).
   - `--watch antigravity` (répétable) injecte le preset veille officiel Google Antigravity (`url: https://antigravity.google/docs/changelog.md`, `type: "antigravity-changelog"`, `out_dir: "tracking/antigravity"`, `impact_file: "tracking/antigravity/IMPACT.md"`, `releases_per_surface: 5`, `local_cli_check: {"cmd": "agy", "surface_slug": "cli"}`, les 5 surfaces officielles `app`/`cli`/`ide-extensions`/`sdk`/`ide` et mots-clés pertinents), ajoute `"tracking/antigravity/IMPACT.md": 6000` à `hot_budgets`, et crée `tracking/antigravity/IMPACT.md` (idempotent sans `--force`) depuis `plugin/templates/impact-template.md`.
   - `--watch-url id=url` (répétable) ajoute une veille `type: "markdown-changelog"` (`out_dir: "tracking/<id>"`).
   - `--public-mode` positionne `privacy.public_mode = true`.
   - `--run-sync` (opt-in CLI) + `--offline` exécutent `sync_tracking.run_sync(...)` après écriture de l'atelier (laisser `--run-sync` opt-in en CLI pour préserver les tests existants et `validate.py`).
   - Comportement sans `--force` strictement idempotent sur un atelier existant.
5. **Ajout incrémental (`init_workspace.py --add <cible>`, répétable) :**
   - Exige un `projects.json` existant dans `--workspace` (erreur claire, code retour non nul sinon).
   - Accepte `<chemin>` ou `id=chemin`, auto-détecte les métadonnées, vérifie l'absence de collision d'`id` et de chemin résolu avec `projects.json` (et entre cibles `--add`) **avant toute écriture** (*fail-closed*).
   - Ajoute les entrées dans `projects.json` (UTF-8 sans BOM, LF) et déploie `tracking/projects/<id>.md` si absent.
6. **Workflow guidé (`plugin/skills/gravity-architect/SKILL.md` & `plugin/rules/AGENTS.md`) :**
   - `/gravity-architect init` :
     1. Vérifier si `projects.json` existe : si oui, lancer `init_workspace.py --workspace .` (idempotent) et rappeler `/gravity-architect add <chemin>`.
     2. Sinon, lancer `init_workspace.py --workspace . --discover --json`.
     3. Si `candidates` est vide, demander via `ask_question` le dossier à scanner (`../` proposé en raccourci) ou des chemins directs, puis relancer `--discover --scan-dir <cible> --json`.
     4. En **1 appel `ask_question`**, proposer : sélection multi-choix des projets détectés, veille (`antigravity` recommandé si au moins un plugin Antigravity détecté, sinon aucune) et confidentialité (`public_mode` false par défaut).
     5. Lancer `init_workspace.py` avec les options choisies, puis **enchaîner automatiquement** sur `sync_tracking.py --print-delta` → remplissage éditorial initial des fiches `tracking/projects/*.md` → `sync_tracking.py --offline --ack-editorial --print-delta` (sauf si `--no-sync` demandé).
   - `/gravity-architect add <chemin...>` : exécuter `init_workspace.py --workspace . --add ...`, puis `sync_tracking.py --print-delta` → mettre à jour la fiche ajoutée → `--offline --ack-editorial --print-delta`.

---

## Périmètre
- **Inclus :**
  - Évolution `plugin/scripts/init_workspace.py` (`--discover`, `--scan-dir`, `--json`, `--add`, `--watch`, `--watch-url`, `--public-mode`, `--run-sync`, `--offline`, auto-détection par projet).
  - Nouveau template générique `plugin/templates/impact-template.md` (sans fuite privée).
  - Mise à jour `plugin/skills/gravity-architect/SKILL.md` et `plugin/rules/AGENTS.md` (< 2048 octets, sans frontmatter).
  - Mise à jour `plugin/scripts/validate.py` (`REQUIRED_TEMPLATES` incluant `impact-template.md` + contrôle E2E léger si pertinent).
  - Bump version `0.3.0` dans `plugin/plugin.json` (strictement 9 champs officiels, UTF-8 sans BOM) + entrée `CHANGELOG.md` + mise à jour synchronisée `README.md` et `plugin/README.md`.
  - Tests unitaires isolés (`TemporaryDirectory`) dans `tests/test_init_and_install.py`.
- **Exclu :**
  - Commandes destructives ou CRUD complet (`remove`, `watch remove`, édition interactive de config).
  - Wizard interactif `input()` dans le terminal.
  - Changement de `schema_version` (`projects.json` reste en `schema_version: 5`).
  - Merge vers `main`, création de tag Git ou `git push`.

---

## Fichiers probables
- `plugin/scripts/init_workspace.py` — découverte `--discover`, extracteur dépôt DRY via `sync_tracking`, `--watch`, `--watch-url`, `--public-mode`, `--add`, `--run-sync`.
- `plugin/templates/impact-template.md` — modèle générique minimaliste pour `tracking/antigravity/IMPACT.md`.
- `plugin/skills/gravity-architect/SKILL.md` — routage `/gravity-architect init` (guidé + enchaînement synchro) et `/gravity-architect add <chemin...>`.
- `plugin/rules/AGENTS.md` — mention synthétique de `init` guidé et `add` (rester `< 2048` octets, sans frontmatter YAML).
- `plugin/scripts/validate.py` — ajouter `"impact-template.md"` dans `REQUIRED_TEMPLATES`.
- `plugin/plugin.json` — bump `"version": "0.3.0"` (UTF-8 sans BOM, 9 champs officiels).
- `README.md`, `plugin/README.md`, `CHANGELOG.md` — documentation des nouvelles options/sous-commandes et section `## [0.3.0] - 2026-11-22`.
- `tests/test_init_and_install.py` — couverture complète des nouveaux flux et cas limites.

---

## Invariants à respecter
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (jamais par sous-agents/`swarm`).
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` ; `init_workspace.py` ne doit importer que des modules stdlib + `sync_tracking` (`ALLOWED_LOCAL_MODULES = {"sync_tracking", "init_workspace", "validate"}`).
- **Zéro `shell=True`** ; toutes les commandes Git passent par `run_readonly_cmd` en lecture seule stricte.
- **Zéro fuite privée :** aucune chaîne correspondant à `PRIVATE_LEAK_RES` dans `plugin/` ni dans les templates ; UTF-8 sans BOM, fins de ligne LF.
- `plugin/rules/AGENTS.md` `< 2048` octets sans frontmatter ; `plugin/templates/AGENTS.md` `<= 2500` octets ; `plugin/plugin.json` limité aux 9 champs officiels.
- Appliquer **KISS, YAGNI, DRY, SOLID, CUPID** et garder `README.md`, `plugin/README.md` et `CHANGELOG.md` synchronisés.

---

## Critères d'acceptation & Vérifications obligatoires
- [ ] `--discover --json` scanne uniquement `--workspace` par défaut (zéro scan de `../` implicite), ignore le dossier atelier et détecte correctement un repo `antigravity-plugin` (`plugin/plugin.json`) vs un repo `generic` (ex. `master` sans `dev`, `package.json`/`README.md`), en retournant des chemins relatifs POSIX.
- [ ] `init_workspace.py --project <chemin>` sans `=` et `--watch antigravity --public-mode` génèrent un `projects.json` `schema_version=5` complet, `hot_budgets["tracking/antigravity/IMPACT.md"] = 6000` et `tracking/antigravity/IMPACT.md` (tout en restant idempotent sans `--force`).
- [ ] `--add <chemin>` ajoute proprement le projet + sa fiche `tracking/projects/<id>.md`, et échoue *fail-closed* (code != 0, `projects.json` intact) en cas de doublon d'`id` ou de chemin résolu, ou d'atelier non initialisé.
- [ ] Rétro-compatibilité totale : `--project id=chemin`, `--preset` explicite et `validate.py --strict` passent sans régression.
- [ ] Toutes les vérifications ci-dessous passent avec `0` erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour l'atelier `gravity-studio` :** fournir via `reply_thread` (ou directement à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev`, la sortie exacte des vérifications obligatoires et le résumé `CHANGELOG.md` (`0.3.0`).
