# Parcours utilisateur et documentation UX

- **Date :** 2026-11-23
- **Statut :** `done`
- **Projets impactés :** `tous (5 modules)` *(hub `gravity`, alignement `gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Ordre programme :** **5/6** *(parallélisable par dépôt indépendant : satellites d'abord, hub `gravity` après Dashboard Lot 2)*
- **Handoffs :** [`2026-11-23-gravity-bridge-docs-ux-alignment.md`](../../handoffs/archive/2026-11-23-gravity-bridge-docs-ux-alignment.md) *(Bridge — `done`, `43a5c2d`)* ; [`2026-11-23-gravity-metrics-docs-ux-alignment.md`](../../handoffs/archive/2026-11-23-gravity-metrics-docs-ux-alignment.md) *(Metrics — `done`, `2371ce9`)* ; [`2026-11-23-gravity-architect-docs-ux-alignment.md`](../../handoffs/archive/2026-11-23-gravity-architect-docs-ux-alignment.md) *(Architect — `done`, `a5b579d`)* ; [`2026-11-23-gravity-docs-ux-hub.md`](../../handoffs/archive/2026-11-23-gravity-docs-ux-hub.md) *(Hub `gravity` — `done`, `14ccdfd`)* ; [`2026-11-23-gravity-workflow-retire-4789-docs-ux.md`](../../handoffs/archive/2026-11-23-gravity-workflow-retire-4789-docs-ux.md) *(Alignement `workflow` + retrait `4789` — `done`, `88dd6f2`)*

---

## 1. Problème & Critères de succès

### Problème
Aujourd'hui, l'écosystème **Gravity** dispose de documentations techniques par dépôt, mais aucun fil conducteur utilisateur de bout en bout (*départ → fin*) :
- **`gravity/docs/`** ne contient que 4 documents d'architecture et de contrats développeur (`architecture.md`, `module-contract.md`, `repo-standard.md`, `roadmap.md`) et **zéro guide utilisateur**.
- **`gravity-metrics`**, **`gravity-bridge`** et **`gravity-architect`** n'ont aucun dossier `docs/`.
- **Hétérogénéité des points d'entrée (`plugin.json`) :** les `suggestedPrompts` des 5 plugins n'obéissent à aucun format uniforme (`gravity` utilise `/cmd — résumé`, `gravity-workflow` des phrases longues sans `/` initial, tandis que `gravity-metrics`, `gravity-bridge` et `gravity-architect` affichent des commandes nues sans bénéfice explicite).
- **Onboarding & boucle quotidienne peu lisibles :** un utilisateur ne sait pas dans quel ordre installer les modules selon son besoin réel, quelles commandes enchaîner sur une session complète (cadrage → exécution → mesure → release/archivage), quels fichiers sont écrits sous `$GRAVITY_HOME` vs dans son workspace, ni comment diagnostiquer ou mettre à jour proprement son installation (Windows PowerShell / POSIX bash).

### Critères de succès mesurables
1. **Source de vérité DRY unique dans `gravity/docs/` :** 4 guides ciblés (`getting-started.md`, `user-journey.md`, `command-cheatsheet.md`, `troubleshooting-and-lifecycle.md`) indexés dans `gravity/docs/README.md` et mis en avant depuis `gravity/README.md` et `gravity/plugin/README.md`.
2. **Montée en puissance en 3 paliers progressifs :** Palier 1 *Essentiel* (`gravity` + `gravity-workflow`), Palier 2 *Pilotage* (`+ gravity-metrics` + **MCP App unifiée `gravity` Core**), Palier 3 *Multi-projets* (`+ gravity-architect` + `gravity-bridge`), avec séquences copiables **Windows PowerShell** et **POSIX bash**.
3. **Parcours concret de bout en bout :** `user-journey.md` combine un diagramme **Mermaid**, un scénario fil rouge pas-à-pas annoté selon les 3 paliers, et une matrice complète *Phase / Commande / Stockage touché / Coût tokens / Résultat visible*.
4. **Harmonisation UX in-app :** les 3 `suggestedPrompts` de chaque `plugin/plugin.json` adoptent un format homogène (`<= 100` car.), les 4 dépôts satellites intègrent un bloc standard « Démarrage 2 min + liens hub `gravity/docs/` » dans `README.md` / `plugin/README.md`, et `/gravity help` s'appuie sur `init_env.py --guide` (sortie statique lecture seule, 0 exploration supplémentaire).
5. **Garde-fous anti-dérive automatisés :** règles ajoutées dans `gravity/docs/repo-standard.md` et vérifiées par `gravity/plugin/scripts/validate.py --strict` (liens Markdown relatifs locaux non cassés, format/longueur des `suggestedPrompts`), couvertes par des tests `unittest` isolés.
6. **Alignement avec les specs actives de l'atelier :** cohérence totale avec [`archive/2026-11-23-notes-export-onboarding-ecosysteme.md`](2026-11-23-notes-export-onboarding-ecosysteme.md) (Note 5), [`2026-11-23-notes-export-init-agents-principes.md`](2026-11-23-notes-export-init-agents-principes.md) et [`2026-11-23-gravity-dashboard-mcp-app.md`](2026-11-23-gravity-dashboard-mcp-app.md).

---

## 2. Capacités existantes vérifiées (`2026-11-23` — `v0.4.x` / `v0.2.1`)

| Dépôt | Documentation & UX existantes | `suggestedPrompts` actuels (`plugin/plugin.json`) | Réutilisation / Écart à combler |
|---|---|---|---|
| `gravity` (`v0.1.0`) | `README.md`, `plugin/README.md`, `docs/{README,architecture,module-contract,repo-standard,roadmap}.md`, `scripts/init_env.py` (`--status`, `--check`, `--json`), `scripts/validate.py` (`--strict`). | 1. `/gravity init — Initialiser ~/.gemini/gravity/ et découvrir les modules`<br>2. `/gravity status — Inspecter l'environnement et le registre des modules`<br>3. `/gravity doctor — Diagnostiquer l'installation et détecter les anciens dossiers` | Format `suggestedPrompts` exemplaire ; manque les 4 guides utilisateur `docs/`, `init_env.py --guide` (`/gravity help`), et le contrôle liens/`suggestedPrompts` dans `validate.py`. |
| `gravity-workflow` (`v0.2.1`) | `README.md`, `plugin/README.md`, 7 docs dans `docs/` + `references/00..09`. | 1. `Lancer /gravity-workflow pour initialiser le projet et démarrer en mode evo (medium)` (`84 c`)<br>2. `Exécuter /gravity-workflow high fast, /gravity-workflow unsafe ou /caveman [lite\|full\|ultra\|off\|auto]` (**`101 c > 100`**)<br>3. `Afficher le bilan /gravity-workflow status ou lancer la suite /gravity-workflow evals` (`85 c`) | Docs très détaillées mais aucune porte d'entrée « Démarrage 2 min » reliée au hub `gravity` ; `suggestedPrompts` verbeux sans `/` initial dont un dépasse `100` car. |
| `gravity-metrics` (`v0.4.3`) | `README.md`, `plugin/README.md`, `SKILL.md` minimal, `rules/AGENTS.md` ; aucun dossier `docs/`. | 1. `/gravity-metrics`<br>2. `/gravity-metrics pending`<br>3. `Analyse les coûts et le taux de cache de mes sessions Gravity` | Inclut désormais `pending` et `archive` + onglet `Audits Agents` ; manque le lien vers le parcours global et la description des 2 premiers prompts. |
| `gravity-bridge` (`v0.2.0`) | `README.md`, `plugin/README.md`, `SKILL.md`, `rules/AGENTS.md` ; aucun dossier `docs/`. | 1. `/gravity-bridge`<br>2. `/gravity-bridge workspaces`<br>3. `/gravity-bridge status` | Inclut le callback retour `notify_caller` ; prompts nus sans description du cycle `workspaces → link → send → read/take/reply/done`. |
| `gravity-architect` (`v0.4.0`) | `README.md`, `plugin/README.md`, `SKILL.md`, `rules/AGENTS.md` ; aucun dossier `docs/`. | 1. `/gravity-architect init`<br>2. `/gravity-architect sync`<br>3. `/gravity-architect status` | Inclut désormais `add` et `audit` (`audits/code/`) ; prompts nus sans résumé du cycle Hot/Cold. |

---

## 3. Options & Arbitrage (décisions `/grill-me`)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **1. Périmètre prioritaire** | **Parcours utilisateur & documentation UX de bout en bout** (les 3 autres axes de consolidation relevés durant l'audit sont consignés en section 7 *Pistes futures* hors lot). | Lancer simultanément 4 chantiers transverses (risque de dispersion et couplage). |
| **2. Source de vérité (DRY)** | **Hub centralisé dans `gravity/docs/`** (source de vérité unique du parcours transverse) + bloc concis « Démarrage 2 min » et lien hub dans chacun des 4 `README` satellites. | Dupliquer le parcours complet dans les 5 dépôts ; confiner la doc dans l'atelier privé `gravity-studio`. |
| **3. Montée en puissance** | **3 paliers d'adoption progressifs :** Palier 1 *Essentiel* (`Core + Workflow`) → Palier 2 *Pilotage* (`+ Metrics & MCP App Dashboard`) → Palier 3 *Multi-projets* (`+ Architect & Bridge`). | Imposer les 5 plugins dès J0 ; supprimer toute notion de paliers. |
| **4. Découpage documentaire** | **4 guides ciblés dans `gravity/docs/` :** `getting-started.md`, `user-journey.md`, `command-cheatsheet.md`, `troubleshooting-and-lifecycle.md`. | 2 gros guides fourre-tout ; 1 seul monolithe `USER_JOURNEY.md`. |
| **5. UX in-app & aide** | **Docs Markdown + harmonisation légère in-app :** format uniforme sur les 3 `suggestedPrompts` des 5 `plugin.json`, bloc standard « Démarrage 2 min » dans les 4 `README` satellites, et **`/gravity help`** routé sur `init_env.py --guide` (statique, 0 exploration). | Documentation Markdown seule sans toucher aux points d'entrée ; assistant conversationnel interactif `/gravity guide` coûteux en tokens. |
| **6. Concrétisation & anti-dérive** | **Scénario fil rouge concret** (OS Windows PowerShell + POSIX bash), **garde-fous `repo-standard.md` + `validate.py --strict`**, et **section Pistes futures**. | Guides abstraits sans commandes OS concrètes ; aucune vérification automatisée anti-liens cassés. |

---

## 4. Architecture documentaire & UX retenue

### 4.1 Carte du hub `gravity/docs/`

Réorganiser [`gravity/docs/README.md`](../../tracking/projects/gravity.md) en deux sections lisibles, relayées depuis `gravity/README.md` et `gravity/plugin/README.md` :

1. **Parcours Utilisateur & UX (point d'entrée conseillé) :**
   - `getting-started.md` — *Démarrage J0 : installation par paliers (Windows PowerShell & POSIX bash), init, doctor et MCP App Dashboard*
   - `user-journey.md` — *Parcours complet Départ → Fin (diagramme, scénario fil rouge, stockage & coût tokens)*
   - `command-cheatsheet.md` — *Aide-mémoire quotidien des commandes slash et anti-patterns*
   - `troubleshooting-and-lifecycle.md` — *Mises à jour, migration legacy manuelle (`--migration-plan`), dépannage et désinstallation*
2. **Architecture, Standards & Roadmap (développeurs / mainteneurs) :**
   - `architecture.md`, `module-contract.md`, `repo-standard.md`, `roadmap.md` *(existants, conservés et mis à jour ponctuellement pour les règles UX)*.

### 4.2 Spécification détaillée des 4 guides UX (`gravity/docs/`)

#### Guide 1 — `gravity/docs/getting-started.md` *(Départ J0)*
- **Prérequis :** Python 3.10+, Antigravity CLI (`agy`), Git.
- **Choix du palier d'entrée :**
  - *Palier 1 — Essentiel :* `gravity` + `gravity-workflow` (travailler en sécurité sur 1 projet avec `Planner → Builder → Reviewer`, garde-fous et `/caveman`).
  - *Palier 2 — Pilotage :* ajouter `gravity-metrics` + **MCP App unifiée `gravity` Core** (`global` plein écran + `aux_pane`) pour suivre coûts USD, taux de cache et état live à **0 token LLM**, sans configuration manuelle.
  - *Palier 3 — Multi-projets :* ajouter `gravity-architect` (atelier `gravity-studio` séparé pour specs/handoffs/audits code/suivi) + `gravity-bridge` (coordination inter-workspaces avec callback retour `notify_caller`).
- **Procédure pas-à-pas (2 onglets / blocs : Windows PowerShell & POSIX bash) :**
  1. Vérifier avant d'écrire : `python scripts/ecosystem_install.py --tier <1|2|3> --check` *(ou `python install.py --check` par plugin — désormais uniforme sur les 5 dépôts)*.
  2. Installer : `python scripts/ecosystem_install.py --tier <1|2|3> --install` *(ou `install.py` par plugin ; expliquer la différence entre copie `~/.gemini/config/plugins/` et registre `agy plugin list`, **Note 5**)* .
  3. Initialiser le socle centralisé : `/gravity init` puis `/gravity doctor` (contrôle de `$GRAVITY_HOME`, `core/modules.json` et détection lecture seule des éventuels dossiers legacy).
  4. *(Si Palier 2+)* Ouvrir la **MCP App unifiée `Gravity`** depuis la barre latérale (`global`), le panneau latéral (`aux_pane`) ou `/gravity dashboard` — **zéro édition de `~/.gemini/config/config.json` requise**.
  5. Initialiser son premier terrain de jeu : `/gravity-workflow` dans le dépôt cible (ou `/gravity-architect init` dans un atelier séparé pour le Palier 3).
- **Check-list « Prêt à travailler »** en 5 cases à cocher.

#### Guide 2 — `gravity/docs/user-journey.md` *(Parcours complet Départ → Fin)*
- **Diagramme Mermaid `flowchart LR` (compatible Antigravity, labels quotés si parenthèses, zéro HTML) :**

```mermaid
flowchart LR
    J0["1. J0 Init & Doctor (/gravity init, doctor)"] --> Spec["2. Cadrage & Spec (/gravity-architect spec)"]
    Spec --> Handoff["3. Handoff borné (/gravity-architect handoff)"]
    Handoff --> Exec["4. Exécution cadrée (/gravity-workflow + /caveman)"]
    Exec --> Bridge["5. Coordination optionnelle (/gravity-bridge)"]
    Bridge --> Measure["6. Mesure & Cockpit (/gravity-metrics + MCP App)"]
    Measure --> Release["7. Release dev->main & Archivage (/gravity-architect archive)"]
```

- **Scénario fil rouge concret** *(de bout en bout sur une fonctionnalité réaliste)* annoté explicitement :
  - *En Palier 1 :* on passe directement de J0 à l'étape 4 (`/gravity-workflow` → `Planner` → `Builder` → `Reviewer` sur branche `dev`) puis release manuelle.
  - *En Palier 2 :* on ajoute l'étape 6 (suivi `pending`/`archive` via `/gravity-metrics` + ouverture plein écran de la **MCP App unifiée `gravity`** à **0 token LLM**).
  - *En Palier 3 :* on utilise la boucle complète `gravity-studio` (`spec` → `handoff` → exécution sur dépôt cible → `bridge` avec callback retour `notify_caller` si un deuxième repo dépend du changement → `audit` code / `archive`).
- **Matrice par étape :**

| Phase | Objectif utilisateur | Commande principale | Où sont écrits les fichiers ? | Coût tokens & levier d'économie | Résultat visible |
|---|---|---|---|---|---|
| 1. Init & Santé | Préparer l'écosystème | `/gravity init`, `/gravity doctor` | `$GRAVITY_HOME/core/modules.json` | Quasi nul (sortie texte compacte) | Modules détectés, alertes legacy |
| 2. Cadrage *(P3)* | Éviter de coder au hasard | `/gravity-architect spec <slug>` | Atelier `gravity-studio/specs/` | Élevé en conception seule → évite les reprises | Spec `draft`/`validated` |
| 3. Handoff *(P3)* | Isoler le lot exécutable | `/gravity-architect handoff` | Atelier `gravity-studio/handoffs/` | Faible (copie structurée) | Brief prêt pour un dépôt |
| 4. Exécution | Implémenter & vérifier | `/gravity-workflow`, `/caveman` | Dépôt cible (`dev`) + `$GRAVITY_HOME/workflow/` | Maîtrisé via `low/medium`, `fast/slow`, `caveman` | Code, tests et revue à froid |
| 5. Relais *(P3)* | Synchroniser un 2e projet | `/gravity-bridge send/read/reply` | `$GRAVITY_HOME/bridge/bridge.db` | Minimal (zéro hook permanent) | Fil traité avec accord humain |
| 6. Mesure *(P2)* | Piloter coût & cache | `/gravity-metrics [pending\|archive]`, `/gravity dashboard` | `$GRAVITY_HOME/metrics/data/history.jsonl` | **0 token LLM** dans la MCP App (`visibility: app`) | KPIs, historique, audits agents, live |
| 7. Clôture *(P3)* | Boucler & garder Hot léger | `/gravity-architect archive <slug>`, `audit` | `specs/archive/`, `handoffs/archive/`, `audits/code/` | Réduit la charge des sessions futures | `ECOSYSTEM.md` propre |

- **Rappel des frontières d'or :** séparation stricte entre l'atelier `gravity-studio` (lecture seule hors atelier), les dépôts produits (toujours sur `dev`, jamais de commit direct sur `main`), séparation `audits/code/` (`gravity-architect`) vs `audits/agents/` (`gravity-metrics`), et stockage centralisé `$GRAVITY_HOME`.

#### Guide 3 — `gravity/docs/command-cheatsheet.md` *(Aide-mémoire quotidien)*
- **Matrice orientée intention (« Je veux… → Utiliser… ») :**
  - Vérifier mon install / voir le dashboard / obtenir l'aide rapide : `/gravity status`, `/gravity doctor`, `/gravity dashboard`, `/gravity help`.
  - Travailler sur un projet avec plan, garde-fous et revue : `/gravity-workflow [low|medium|high|ultra|evo] [slow|fast] [safe|unsafe]`, `/gravity-workflow status`, `/gravity-workflow evals`.
  - Réduire la verbosité des réponses / messages de commit / contexte : `/caveman [lite|full|ultra|off|auto]`.
  - Mesurer coûts, tokens et cache d'une session : `/gravity-metrics [label] [-n "note"] [--full]`, `/gravity-metrics pending`, `/gravity-metrics archive <uuid>`.
  - Échanger avec un autre workspace : `/gravity-bridge [workspaces|link|send|read|take|reply|status|done|prune]`.
  - Concevoir, ajouter un repo, synchroniser, auditer le code ou archiver : `/gravity-architect [init|add|sync|status|spec|handoff|archive|audit]`.
  - Capitaliser une correction ou erreur récurrente : `/learn` *(commande native Antigravity — cibler `.agents/rules/` en `trigger: model_decision` ou `glob`, sans gonfler `AGENTS.md`)* puis ajouter le cas de non-régression dans `.agents/gravity-workflow/evals/cases.json` et rejouer `/gravity-workflow evals`.
- **Combinaisons gagnantes** (ex. `/gravity-workflow medium fast` + `/caveman lite` pour tâche standard ; `high slow safe` pour refacto critique ; `/gravity-architect sync` → `/gravity-workflow` → `/gravity-metrics` → MCP App `Gravity`).
- **Anti-patterns à éviter (règles d'or) :**
  - Ne jamais laisser un agent modifier `~/.gemini/config/config.json`.
  - Ne jamais lancer `gravity-metrics` `cli.py add` sans UUID ni `--latest`.
  - Ne jamais déclencher de sous-dispatch `/gravity-bridge` depuis une conversation ouverte en `depth >= 1`.
  - Ne jamais inspecter manuellement un dépôt suivi dans `gravity-studio` avant `sync_tracking.py --print-delta`.
  - Ne jamais committer ni pousser directement sur `main`.
  - Avec `/learn` natif, ne pas gonfler `AGENTS.md` (`<= 2 500 o`), ne pas créer de 2e règle `trigger: always_on`, ni enregistrer une règle spécifique à un dépôt en global (`~/.gemini/config/rules/`) ou depuis l'atelier `gravity-studio`.

#### Guide 4 — `gravity/docs/troubleshooting-and-lifecycle.md` *(Maintenance, Migration & Dépannage)*
- **Mettre à jour la suite proprement :** vérifier l'état (`git status`, branche `main`/`dev` alignée), exécuter `python scripts/ecosystem_install.py --update` (qui traite `gravity` Core en premier puis rafraîchit `core/modules.json`), vérifier `/gravity doctor` et `agy plugin validate`.
- **Migrer manuellement d'anciens dossiers legacy sans risque :** procédure en 4 temps générée en lecture seule via `python scripts/init_env.py --migration-plan` (1. sauvegarde horodatée, 2. copie sans écrasement vers `$GRAVITY_HOME/<module>/`, 3. `/gravity doctor`, 4. nettoyage manuel commenté — zéro automatisme destructif).
- **Tableau de dépannage Windows & POSIX :**
  - *`python3` introuvable sous Windows dans hooks/MCP* → cause (alias dépôt POSIX) + solution (`install.py` sans `--no-fix-python` ou `validate.py --fix-python-cmd` sur copie installée).
  - *`agy plugin list` vide après installation `copy` (`Note 5`)* → différence entre chargement App/IDE (`~/.gemini/config/plugins/`) et registre CLI `agy`.
  - *Ancien sidecar `4789` encore actif / port occupé* → retirer ou désactiver l'entrée `gravity-workflow/live-widget` dans `config.json` si migré vers la MCP App unifiée `gravity`.
  - *`agy plugin validate ./plugin --strict` échoue* → vérifier les 9 champs de `plugin.json`, `viewBox` carré `1:1` du SVG, absence de BOM UTF-8 et fins de ligne LF.
  - *`sync_tracking.py` lent ou sans réseau / GitHub CLI absent* → utiliser `--offline`.
  - *Message Bridge bloqué / refus de sous-dispatch* → vérifier le feu vert humain (`dispatch=true`) et `depth=0`.
- **Désinstallation propre :** `python scripts/ecosystem_install.py --uninstall` (ou `python install.py --uninstall` par plugin, y compris `--clean-*` dans `gravity-workflow`).

### 4.3 Harmonisation UX in-app & points d'entrée

#### A. Convention & harmonisation des 3 `suggestedPrompts` (`plugin/plugin.json`)
Règle uniforme : **3 chaînes non vides**, `<= 100` caractères chacune, et pour toute commande slash le format **`/<commande> — <bénéfice court à l'infinitif>`** :

| Plugin | Proposition des 3 `suggestedPrompts` harmonisés |
|---|---|
| `gravity` *(déjà conforme)* | 1. `/gravity init — Initialiser ~/.gemini/gravity/ et découvrir les modules`<br>2. `/gravity status — Inspecter l'environnement et le registre des modules`<br>3. `/gravity doctor — Diagnostiquer l'installation et détecter les anciens dossiers` |
| `gravity-workflow` | 1. `/gravity-workflow — Initialiser le projet et lancer le routage adaptatif`<br>2. `/gravity-workflow high slow — Exécuter une tâche critique avec plan et revue`<br>3. `/caveman lite — Activer le mode de communication concis et économique` |
| `gravity-metrics` | 1. `/gravity-metrics — Capturer les métriques et ouvrir le dashboard coûts/cache`<br>2. `/gravity-metrics pending — Lister les sessions en attente d'archivage`<br>3. `Analyser les coûts, économies de cache et tendances de mes sessions Gravity` |
| `gravity-bridge` | 1. `/gravity-bridge workspaces — Lister les dépôts liés à la boîte inter-projets`<br>2. `/gravity-bridge read — Consulter les fils et messages en attente`<br>3. `/gravity-bridge status — Inspecter l'état des relais et sidecars actifs` |
| `gravity-architect` | 1. `/gravity-architect init — Créer un atelier Hot/Cold de conception multi-projets`<br>2. `/gravity-architect sync — Synchroniser les dépôts suivis via micro-delta`<br>3. `/gravity-architect audit — Auditer code et architecture en lecture seule` |

#### B. Bloc standard « Démarrage 2 min & Place dans l'écosystème » (4 README satellites)
Ajouter en tête de `README.md` et `plugin/README.md` de `gravity-workflow`, `gravity-metrics`, `gravity-bridge` et `gravity-architect` un encart uniforme de 6–8 lignes :
- **Palier d'adoption** (`Palier 1 Essentiel` / `Palier 2 Pilotage` / `Palier 3 Multi-projets`) et prérequis (`gravity` Core).
- **Rôle en 1 phrase** + **première commande après installation**.
- **Liens directs vers le hub utilisateur `gravity` :** guide d'installation (`getting-started.md`), parcours complet (`user-journey.md`) et aide-mémoire (`command-cheatsheet.md`).

#### C. Sous-commande `/gravity help` (`init_env.py --guide`)
- **Piège d'implémentation à éviter :** `argparse` réserve `-h` / `--help` à l'aide des arguments CLI Python. Il ne faut **pas** désactiver ou détourner `--help` ; l'option CLI ajoutée dans `gravity/plugin/scripts/init_env.py` doit s'appeler **`--guide`** (mutuellement exclusive avec `--status` et `--check`, compatible avec `--json`), et la commande utilisateur dans `gravity/plugin/skills/gravity/SKILL.md` est **`/gravity help`**, routée directement vers :
  ```powershell
  python scripts/init_env.py --guide
  ```
- **Comportement strict :**
  - **100 % lecture seule, zéro écriture disque**, 0 création de dossier ni modification de `modules.json`.
  - **Sortie texte ultra-courte (<= 20 lignes)** :
    1. Boucle rapide en 3 temps (*Initialiser `/gravity init`* → *Travailler `/gravity-workflow`* → *Mesurer `/gravity-metrics` ou dashboard*).
    2. Commandes disponibles filtrées selon les modules réellement découverts dans `$GRAVITY_HOME` / `default_plugin_roots()` (ex. n'affiche `/gravity-bridge` que si `bridge` est installé, ou l'indique comme optionnel non installé).
    3. Pointeurs exacts vers les 4 guides (`docs/getting-started.md`, `docs/user-journey.md`, `docs/command-cheatsheet.md`, `docs/troubleshooting-and-lifecycle.md`).
  - Avec `--json` : renvoie un payload compact `{ "mode": "guide", "ok": true, "installed_modules": [...], "quickstart": [...], "commands": {...}, "docs": [...] }`.
  - `SKILL.md` précise que sur `/gravity help`, l'agent exécute cette seule commande et affiche son résultat sans lire d'autres fichiers.

### 4.4 Garde-fous anti-dérive (`repo-standard.md`, `validate.py` & plan de tests)

1. **`gravity/docs/repo-standard.md` :** ajouter une section courte *« 5. Hygiène UX & Documentation »* documentant :
   - La convention `suggestedPrompts` (3 chaînes, `<= 100` car., format `/cmd — résumé` pour tout prompt commençant par `/`).
   - La liste des 4 guides UX attendus dans `gravity/docs/` et leur budget de lisibilité (`<= 15 Ko` par guide pour rester synthétique et scannable).
   - L'interdiction de liens Markdown relatifs cassés dans `README.md`, `plugin/README.md` et `docs/*.md`.
2. **`gravity/plugin/scripts/validate.py` :**
   - Étendre `_validate_manifest()` pour vérifier que chaque entrée de `suggestedPrompts` fait `<= 100` caractères et que tout prompt commençant par `/` respecte le séparateur ` — ` (tiret cadratin ou tiret explicite avec description non vide après la commande).
   - Ajouter une fonction `_validate_markdown_links(repo_root_or_plugin_root, report)` appelée lorsque les docs dépôt sont présentes (ou sur `plugin/README.md` et `plugin/skills/*/SKILL.md` lors d'une validation isolée du dossier `plugin/`) : analyse des liens Markdown `[texte](cible)` hors URLs `http(s)://` / ancres `#` / blocs de code, vérifiant l'existence du fichier cible relatif (après retrait du suffixe `#ancre`).
   - Vérifier également la présence des 4 guides UX dans `docs/` lorsque `validate.py --strict` est exécuté depuis la racine du dépôt `gravity` (présence de `../docs/README.md`).
3. **Plan de tests `unittest` (`tests/`, 100 % isolé dans `TemporaryDirectory`, zéro accès `~/.gemini/`) :**
   - `test_init_env_guide.py` : vérifie `--guide` en sortie humaine (<= 25 lignes, contient les pointeurs `docs/` et n'écrit rien sur disque), `--guide --json` (schéma stable), et prise en compte dynamique des modules découverts vs absents ; vérifie que `--help` CLI continue de fonctionner normalement.
   - `test_validate_ux.py` : vérifie que `validate.py --strict` accepte des `suggestedPrompts` conformes, rejette un prompt `> 100` car. ou un `/cmd` sans résumé, accepte des liens Markdown relatifs valides et rejette un lien relatif cassé.

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre les fiches projet [`tracking/projects/`](../../tracking/projects/) :

- **`gravity` (dépôt hub principal) :**
  - `plugin/plugin.json` : reste strictement aux 9 champs officiels (`suggestedPrompts` déjà conformes au standard proposé).
  - `plugin/scripts/init_env.py` : ajout de `--guide` dans le groupe mutuellement exclusif sans altérer le comportement existant de `init`, `--status`, `--check`, `--json`.
  - `plugin/skills/gravity/SKILL.md` et `plugin/rules/AGENTS.md` : ajout de `/gravity help` en respectant strictement `plugin/rules/AGENTS.md < 2 048 octets` (cible `<= 1 000 octets`, zéro frontmatter YAML) et racine `AGENTS.md <= 2 500 octets` (3 sections).
  - `docs/` + `README.md` + `plugin/README.md` + `CHANGELOG.md` : synchronisés dans le même lot ; `plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin --strict` et `python -m unittest discover -s tests -p "test_*.py" -v` verts.
- **Dépôts satellites (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`) :**
  - Impacts strictement limités à l'harmonisation des 3 `suggestedPrompts` dans `plugin/plugin.json` (`<= 160` car. sur `description` préservée, 9 champs officiels inchangés), l'ajout du bloc concis « Démarrage 2 min + liens hub `gravity` » dans `README.md` et `plugin/README.md`, et l'entrée `CHANGELOG.md`.
  - Respect du contrat spécifique `gravity-workflow` : zéro `Module XX` dans `plugin/skills/` et `docs/`, préservation des hooks fail-closed et de `"python3"` dans les manifests.
  - Respect du contrat spécifique `gravity-bridge` : zéro hook permanent, zéro pollution des workspaces suivis.
- **Invariants transverses :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict, zéro chemin personnel dans `plugin/` ou `docs/`, développement exclusif sur `dev` (jamais de commit direct sur `main`).

---

## 6. Découpage en lots & futurs handoffs

> **Rappel export :** ne pas générer les handoffs tant que cette spec n'a pas été re-vérifiée face à la version à jour des 5 dépôts.

1. **Lot 1 (`gravity`) — Création des 4 guides UX & mise à jour du hub `docs/` :**
   - Rédaction de `docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`, mise à jour de `docs/README.md`, `docs/repo-standard.md`, `README.md`, `plugin/README.md`.
2. **Lot 2 (`gravity`) — Commande `/gravity help` (`--guide`), garde-fous `validate.py` & tests :**
   - Ajout de `--guide` dans `init_env.py`, mise à jour `skills/gravity/SKILL.md` et `rules/AGENTS.md`, contrôles `suggestedPrompts` et liens Markdown dans `validate.py`, suite `unittest`, `CHANGELOG.md`.
3. **Lot 3 (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity-architect`) — Alignement des points d'entrée satellites :**
   - Harmonisation des 3 `suggestedPrompts` dans chaque `plugin/plugin.json`, ajout du bloc standard « Démarrage 2 min + liens hub `gravity` » dans `README.md` / `plugin/README.md`, mise à jour des `CHANGELOG.md` et exécution des vérifications obligatoires de chaque dépôt. *(Possibilité d'appliquer l'alignement `validate.py` sur les `suggestedPrompts` dans les 4 validateurs satellites lors de la convergence outillage.)*

---

## 7. Articulation avec le programme complet (D6)

Les autres chantiers structurants (anciens axes de consolidation identifiés lors de l'audit UX) sont cadrés séparément et exécutés **avant** cette Phase 5/6 afin que les guides documentent une CLI et un cockpit stabilisés :
1. **Phase 1/6 :** [`2026-11-23-consolidation-cli-lifecycle.md`](2026-11-23-consolidation-cli-lifecycle.md) (`validated`, 3 handoffs prêts).
2. **Phase 2/6 :** [`2026-11-23-notes-export-init-agents-principes.md`](2026-11-23-notes-export-init-agents-principes.md).
3. **Phase 3/6 :** [`2026-11-23-optimisation-tokens-metrics-workflow.md`](2026-11-23-optimisation-tokens-metrics-workflow.md).
4. **Phase 4/6 :** [`2026-11-23-gravity-dashboard-mcp-app.md`](2026-11-23-gravity-dashboard-mcp-app.md).
5. **Phase 6/6 :** [`2026-11-23-dette-technique-srp-dry.md`](2026-11-23-dette-technique-srp-dry.md).

---

## 8. État de re-vérification (`2026-11-23` — `v0.4.x` / `v0.2.1`)

- [x] État actuel de `gravity/docs/` (`5` docs architecture/contrats, `0` guide utilisateur) confirmé.
- [x] `suggestedPrompts` actuels des 5 dépôts relevés (`gravity-workflow` prompt #2 à `101 c > 100` ; `gravity-metrics` utilise `pending`).
- [x] Pivot **MCP App native** (`gravity v0.2.0`) et contrat CLI unifié (`Phase 1`) alignés dans les 4 guides.
- [x] Spec validée puis 5/5 lots exécutés et vérifiés sur `dev` (hub `gravity` `14ccdfd`, Bridge `43a5c2d`, Metrics `2371ce9`, Architect `a5b579d`, Workflow `88dd6f2`).
