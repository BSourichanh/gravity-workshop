# Onboarding guidé `/gravity-architect` (`init` & `add`)

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-architect` (`v0.3.0`)
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-architect-guided-init-and-discovery.md`](../../handoffs/archive/2026-11-22-gravity-architect-guided-init-and-discovery.md)

---

## 1. Problème & Critères de succès

### Problème
L'initialisation actuelle d'un nouvel atelier (`init_workspace.py`) souffre de trois frictions majeures :
1. `/gravity-architect init` génère un `projects.json` avec `"projects": []` et `"watches": []`, obligeant soit à éditer manuellement le JSON, soit à taper une longue commande CLI répétant `--project id=chemin`.
2. Activer la veille Google Antigravity impose de copier manuellement ~45 lignes de configuration dans `watches` et d'ajouter `tracking/antigravity/IMPACT.md` à `hot_budgets`.
3. `init_workspace.py` n'enchaîne pas sur la collecte initiale ni n'offre de mécanisme simple pour ajouter un nouveau dépôt ultérieurement.

### Critères de succès
- Un atelier tout neuf est créé, peuplé et synchronisé (blocs `AUTO` + fiches éditoriales + veille optionnelle + scellement `NO_EDITORIAL_CHANGES`) en **1 à 2 tours guidés** dans le chat (ou en **1 commande CLI** non-interactive).
- **Zéro scan implicite hors du dossier courant :** `--discover` scanne uniquement `--workspace` (`./`) par défaut ; un scan ailleurs exige soit un `--scan-dir` explicite, soit une sélection utilisateur dans le chat.
- Les champs par projet (`id`, `name`, `preset`, `plugin_manifest`, `validator_script`, `main_branch`, `default_dev_branch`, `role`, `path` relatif POSIX) sont auto-détectés en lecture seule.
- L'ajout ultérieur d'un dépôt fonctionne via `--add <chemin>` (`/gravity-architect add <chemin>`) avec refus *fail-closed* des doublons, tout en gardant `init` 100 % idempotent.

---

## 2. Capacités natives Antigravity vérifiées
- **`ask_question` (multi-select natif dans le chat) :** permet de sélectionner les dépôts découverts, les veilles et la confidentialité sans script interactif bloquant (`input()`).
- **Python 3.10+ stdlib local :** exécution rapide à 0 token de la découverte Git/manifestes et génération atomique des fichiers Hot/Cold.
- Aucune primitive native Antigravity ne génère de `projects.json` multi-projets Hot/Cold ni d'auto-détection de dépôts multi-formats : l'enrichissement de `init_workspace.py` + `SKILL.md` est justifié.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives écartées | Verdict |
|---|---|---|---|
| **Mode d'onboarding** | **Hybride** : `--discover --json` (0 token) + `ask_question` dans le chat, CLI non-interactive conservée | Tout-auto CLI sans validation / wizard `input()` terminal | **Retenue** |
| **Périmètre du scan** | **Scan `./` uniquement** par défaut ; si vide, demande du dossier (`../` proposé en raccourci) ou chemins précis via `--scan-dir` | Scan implicite de `../` (biaisé si l'atelier n'est pas frère des dépôts) | **Retenue** |
| **Veilles & vie privée** | **Presets intégrés** (`--watch antigravity`, `--watch-url`) + `--public-mode`, proposés dans le flux guidé | Copier-coller JSON manuel / activation silencieuse non sollicitée | **Retenue** |
| **Chaînage & incrémental** | Enchaînement auto sur 1re synchro (`--no-sync` dans le skill ; `--run-sync` opt-in CLI) + **`--add <chemin>`** minimaliste | Arrêt après `projects.json` / CRUD complet (`remove`, `watch`) hors YAGNI | **Retenue** |

---

## 4. Architecture retenue

### A. Découverte lecture seule (`init_workspace.py --discover [--scan-dir <dir>] [--json]`)
- **Réutilisation DRY :** importer les helpers existants de `sync_tracking.py` (`detect_plugin_manifest`, `derive_validator_script`, `detect_version_source`, `run_readonly_cmd` — autorisé par `ALLOWED_LOCAL_MODULES` dans `validate.py`).
- **Périmètre strict :** scanne à **profondeur 1** les sous-dossiers directs de `--scan-dir` (défaut : `--workspace`, soit `.`). Ignore le répertoire atelier lui-même et les dossiers cachés commençant par `.`. **Aucun scan implicite de `../`**.
- **Critère candidat & extraction par dépôt (`.git` présent) :**
  - `id` : nom du dossier normalisé selon `PROJECT_ID_RE` (`^[a-z0-9][a-z0-9_-]{0,48}$`, collision résolue proprement).
  - `name` : `displayName` du manifeste plugin sinon titre lisible depuis `id`.
  - `path` : chemin relatif POSIX (`os.path.relpath(repo_dir, ws_root)` normalisé `/`) si même lecteur/volume, sinon chemin absolu résolu.
  - `preset` : `"antigravity-plugin"` si `detect_plugin_manifest(...)` trouve un manifeste, sinon `"generic"`.
  - `plugin_manifest` & `validator_script` : résolus si présents (`plugin/plugin.json`, `*-plugin/plugin.json`, `plugin.json`, et `derive_validator_script`).
  - `main_branch` : priorité `main` > `master` > branche courante (via `git rev-parse --verify` / `--abbrev-ref HEAD`).
  - `default_dev_branch` : `dev` si la branche locale existe, sinon `main_branch`.
  - `role` : `plugin.json["description"]`, sinon `package.json["description"]` / `pyproject.toml["project"]["description"]`, sinon 1re phrase utile non-titre de `README.md`, repli `"Projet suivi (<id>)"`.
  - `has_changelog`, `has_agents` : booléens informatifs.
- En sortie `--json` : `{ "workspace", "scan_dir", "initialized", "candidates": [...] }`.

### B. Initialisation enrichie (`init_workspace.py`)
- **`--project` assoupli :** accepte `id=chemin` **et** `<chemin>` seul (détecte l'id et les métadonnées du dépôt via le même extracteur).
- **Preset par projet :** chaque projet utilise son preset auto-détecté sauf si `--preset` est passé explicitement en surcharge (rétro-compatibilité totale avec l'existant).
- **Veilles intégrées :**
  - `--watch antigravity` (répétable / liste) : injecte le preset officiel Google Antigravity (`url: https://antigravity.google/docs/changelog.md`, 5 surfaces `app`/`cli`/`ide-extensions`/`sdk`/`ide`, `local_cli_check` `agy`, `relevance_keywords`), ajoute `"tracking/antigravity/IMPACT.md": 6000` dans `hot_budgets`, et crée de manière idempotente `tracking/antigravity/IMPACT.md` depuis un nouveau template `plugin/templates/impact-template.md`.
  - `--watch-url id=url` : ajoute une veille `markdown-changelog` minimale (`out_dir: tracking/<id>`).
- **Confidentialité :** `--public-mode` positionne `privacy.public_mode = true` dans `projects.json`.
- **Synchro optionnelle CLI :** `--run-sync` (+ `--offline`) lance `sync_tracking.run_sync(...)` après écriture. Laisser `--run-sync` opt-in au niveau CLI préserve l'isolation des tests existants et du dry-run E2E dans `validate.py`.

### C. Ajout incrémental (`init_workspace.py --add <chemin>` / `id=chemin`, répétable)
- Exige que `<workspace>/projects.json` existe déjà (erreur claire sinon).
- Pour chaque cible : extrait les métadonnées, résout son chemin et vérifie qu'aucun projet existant (ou autre cible du même appel) n'a le même `id` **ni** le même chemin résolu sur disque (`fail-closed`, code retour non nul sans écrire ni corrompre `projects.json`).
- Ajoute les entrées dans `projects.json` (UTF-8 sans BOM, indentation 2, `\n`) et crée `tracking/projects/<id>.md` si absent (sans toucher aux autres fichiers existants).

### D. Workflow guidé (`plugin/skills/gravity-architect/SKILL.md` & `plugin/rules/AGENTS.md`)
1. **`/gravity-architect init` :**
   - Si `projects.json` existe déjà dans l'atelier, lance `init_workspace.py --workspace .` (idempotent) et propose `/gravity-architect add <chemin>` pour ajouter des dépôts.
   - Sinon, exécute `init_workspace.py --workspace . --discover --json` (0 token).
   - Si `candidates` est vide, demande via `ask_question` où chercher les dépôts (en proposant le dossier parent `../` comme raccourci rapide, un autre dossier à scanner via `--scan-dir`, ou des chemins directs), puis relance `--discover --scan-dir <cible> --json`.
   - Présente en **1 appel `ask_question`** : sélection multi-choix des dépôts découverts + activation de la veille Antigravity (`antigravity` recommandé si au moins un plugin Antigravity est détecté) + mode public (`false` recommandé).
   - Exécute `init_workspace.py` avec les choix retenus, puis **enchaîne automatiquement** sur `sync_tracking.py --print-delta` → remplissage éditorial initial des fiches `tracking/projects/*.md` → `sync_tracking.py --offline --ack-editorial --print-delta` (sauf si l'utilisateur demande `--no-sync`).
2. **`/gravity-architect add <chemin...>` :**
   - Exécute `init_workspace.py --workspace . --add <chemin...>`, puis synchronise (`sync_tracking.py --print-delta`), met à jour la/les fiches ajoutées et scelle (`--offline --ack-editorial --print-delta`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../templates/repo-standard.md), [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md) et `../gravity-architect/AGENTS.md` :
  - **100 % stdlib Python 3.10+** ; `init_workspace.py` importe uniquement stdlib + `sync_tracking` (listé dans `ALLOWED_LOCAL_MODULES` de `validate.py`).
  - **Zéro `shell=True`** ; toutes les commandes Git passent par `run_readonly_cmd` (lecture seule stricte sur les dépôts découverts/ajoutés).
  - **Validateur strict (`plugin/scripts/validate.py`) :** maintenir `rules/AGENTS.md < 2048` octets sans frontmatter YAML, `templates/AGENTS.md <= 2500` octets, `templates/projects.json` `schema_version=5`, `PRIVATE_LEAK_RES` (zéro chemin personnel ni nom privé en dur) et inclure `impact-template.md` dans `REQUIRED_TEMPLATES`.
  - **KISS, YAGNI, DRY, SOLID, CUPID** : réutilisation directe de `sync_tracking` sans duplication de logique Git/manifeste ; aucun CRUD superflu (`remove`, `watch remove`).

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-architect-guided-init-and-discovery.md`](../handoffs/2026-11-22-gravity-architect-guided-init-and-discovery.md) — *Découverte `--discover`, presets `--watch`/`--public-mode`, ajout incrémental `--add`, workflow guidé `SKILL.md`, documentation et tests (`v0.3.0` sur `dev`).*
