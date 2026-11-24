# Consolidation CLI, cycle de vie & migration legacy

- **Date :** 2026-11-23
- **Statut :** `done` *(livré sur `dev` : `gravity@a84e03c`, `gravity-bridge@92abac9`, `gravity-workflow@ee97a20` ; Lot 4 `gravity-architect` reporté dans [`../2026-11-23-notes-export-init-agents-principes.md`](../2026-11-23-notes-export-init-agents-principes.md))*
- **Projets impactés :** `tous (5 modules)` *(lots Phase 1 : `gravity-bridge`, `gravity-workflow`, `gravity` ; lot optionnel 4 : `gravity-architect`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Ordre programme :** **1/6** *(socle installation & migration)* — relié à [`2026-11-23-optimisation-tokens-metrics-workflow.md`](../2026-11-23-optimisation-tokens-metrics-workflow.md) et [`2026-11-23-dette-technique-srp-dry.md`](../2026-11-23-dette-technique-srp-dry.md)
- **Handoffs :**
  - [`2026-11-23-gravity-bridge-cli-install-contract.md`](../../handoffs/archive/2026-11-23-gravity-bridge-cli-install-contract.md) (`done`)
  - [`2026-11-23-gravity-workflow-unify-install-uninstall.md`](../../handoffs/archive/2026-11-23-gravity-workflow-unify-install-uninstall.md) (`done`)
  - [`2026-11-23-gravity-ecosystem-install-and-migration-plan.md`](../../handoffs/archive/2026-11-23-gravity-ecosystem-install-and-migration-plan.md) (`done`)

---

## 1. Problème & Critères de succès

### Problème
L'audit des installeurs locaux révèle une forte hétérogénéité du cycle de vie J0 et de la maintenance multi-modules :
- **Dérive des contrats `install.py` :** `gravity/install.py` (`588 L`), `gravity-metrics/install.py` (`606 L`) et `gravity-architect/install.py` (`534 L`) exposent un contrat CLI quasi identique (`--check`, `--dry-run`, `--force`, `--method`, `--plugin-root`, `--scope`, `--skip-validate`, `--strict`, `--target`, `--uninstall`, `--workspace`), alors que `gravity-bridge/install.py` (`474 L`) ne propose ni `--check`, ni `--scope`, ni `--workspace`, ni `--method`, ni `--force`, ni `--skip-validate`.
- **Désinstallation dupliquée dans `gravity-workflow` :** `install.py` (`1 104 L`) inclut déjà `--uninstall`, tout en coexistant avec un second script `uninstall.py` (`717 L`, `27 687 o`) qui porte des options de nettoyage spécifiques (`--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all`).
- **Absence d'orchestrateur local multi-repos :** installer ou mettre à jour les 5 dépôts clonés reste une succession de 5 commandes manuelles sans garantie d'ordre (`gravity` Core en premier) ni de rafraîchissement automatique de `core/modules.json`.
- **Détection legacy sans guidage opérable :** `gravity/plugin/scripts/init_env.py` signale en lecture seule les 4 anciens dossiers (`~/.gemini/gravity-bridge`, `~/.gemini/gravity-metrics`, `~/.gemini/gravity-workflow`, `~/.gravity`) mais ne fournit ni inventaire des fichiers ni commandes sûres (backup + copie + vérification) pour migrer sans erreur sous Windows ou POSIX.

### Critères de succès mesurables
1. **Contrat CLI commun sur les 5 `install.py` :** tous les dépôts supportent le socle d'options standard (`--check`, `--dry-run`, `--force`, `--uninstall`, `--scope`, `--workspace`, `--target`, `--method`, `--plugin-root`, `--skip-validate`, `--strict`) tout en préservant leurs drapeaux spécifiques existants.
2. **Convergence `gravity-workflow/uninstall.py` :** les drapeaux `--clean-*` / `--purge-workspace-templates` / `--all` sont portés directement par `install.py` (ou un module interne partagé) et `uninstall.py` devient un fin wrapper déprécié (`<= 50 L`) déléguant à `install.py` avec avertissement sur `stderr` (zéro régression CLI).
3. **Orchestrateur local hors-ligne `gravity/scripts/ecosystem_install.py` :** permet en 1 commande (`--check`, `--install`, `--update`, `--uninstall`, `--tier {1,2,3}` ou `--modules`) de piloter les dépôts locaux clonés dans le bon ordre (`gravity` en premier) puis de rafraîchir `$GRAVITY_HOME/core/modules.json`, sans aucun appel réseau et sans jamais modifier `~/.gemini/config/config.json`.
4. **Plan de migration legacy 100 % lecture seule (`init_env.py --migration-plan`) :** inspecte les dossiers détectés par `detect_legacy_homes()`, signale les éventuelles collisions avec `$GRAVITY_HOME/<module>/`, et produit des commandes copiables Windows PowerShell / POSIX bash sans jamais écrire, déplacer ni supprimer de fichier.
5. **Tests `unittest` 100 % isolés :** couverture complète dans `TemporaryDirectory` (ordre topologique, échec si dépôt manquant, wrapper `uninstall.py`, options `gravity-bridge/install.py`, assertion zéro mutation disque sur `--migration-plan`).

---

## 2. Capacités existantes vérifiées

| Brique existante | État vérifié sur le snapshot local | Réutilisation / Écart à combler |
|---|---|---|
| `gravity/install.py` (`588 L`, `22` fonctions) | Référence claire du contrat 11 drapeaux (`--check`, `--dry-run`, `--force`, `--method`, `--plugin-root`, `--scope`, `--skip-validate`, `--strict`, `--target`, `--uninstall`, `--workspace`). | Sert de gabarit canonique pour l'alignement de `gravity-bridge` et l'audit inter-repos. |
| `gravity-metrics/install.py` (`606 L`, `22` fonctions) & `gravity-architect/install.py` (`534 L`, `19` fonctions) | Alignés sur le contrat à 11 drapeaux (`metrics` ajoute `--fix-python-cmd` / `--no-fix-python`). | Déjà conformes au contrat commun. |
| `gravity-bridge/install.py` (`474 L`, `11` fonctions) | Possède `--strict`, `--target`, `--uninstall`, `--plugin-root`, `--dry-run`, `--link`, `--unlink`, `--slug`, `--home`, `--configure-config`, `--no-validate`, mais manque `--check`, `--scope`, `--workspace`, `--method`, `--force`, `--skip-validate`. | Doit recevoir les 6 drapeaux manquants du contrat commun en conservant `--no-validate` comme alias rétrocompatible de `--skip-validate` (`dest="skip_validate"`), sans casser `--link` / `--unlink` / `--configure-config`. |
| `gravity-workflow/install.py` (`1 104 L`) + `uninstall.py` (`717 L`, `27 687 o`) | `--uninstall` basique dans `install.py` qui renvoie l'utilisateur vers `uninstall.py` pour `--clean-workspace`, `--clean-registry`, `--clean-legacy`. | Unifier la logique de nettoyage dans `install.py` (ou paquet local) et réduire `uninstall.py` à un wrapper déprécié. |
| `gravity/plugin/core/registry.py` (`LEGACY_HOME_SPECS`, `detect_legacy_homes`) | Liste les 4 emplacements legacy et retourne `{name, target_module, path}` en lecture seule. | Réutiliser tel quel dans `init_env.py --migration-plan` sans modifier `registry.py` au-delà du strict nécessaire. |
| Specs liées dans `gravity-studio/specs/` | [`2026-11-23-notes-export-onboarding-ecosysteme.md`](2026-11-23-notes-export-onboarding-ecosysteme.md) (Notes 1, 2 & 7 ventilées ici) ; [`2026-11-23-parcours-utilisateur-docs-ux.md`](../2026-11-23-parcours-utilisateur-docs-ux.md) (3 paliers d'adoption + guide migration). | Cette spec concrétise la consolidation CLI & cycle de vie + ergonomie CLI `gravity-architect`. |

---

## 3. Options & Arbitrage (décisions `/grill-me`)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **1. Contrat CLI & orchestration** | **Contrat CLI uniforme sur les 5 `install.py`** (aligner `gravity-bridge` + réduire `gravity-workflow/uninstall.py` à un wrapper déprécié) **+ orchestrateur local hors-ligne dans `gravity`** (`scripts/ecosystem_install.py`) **+ `init_env.py --migration-plan` 100 % lecture seule**. | Harmoniser les 5 `install.py` sans orchestrateur multi-repos ; méta-installeur réseau (`git clone`/`git pull` auto) + migration automatique des dossiers legacy (risque destructif et violation de la règle sûreté legacy). |
| **2. Autonomie des dépôts** | Chaque dépôt reste **100 % installable seul** avec zéro import Python inter-dépôts. L'orchestrateur `gravity/scripts/ecosystem_install.py` vit à la racine du dépôt `gravity` (hors `plugin/`) et invoque chaque `<repo>/install.py` par sous-processus (`shell=False`). | Dépendance d'installation obligatoire sur `gravity` pour installer un module ; copie de code partagé inter-dépôts couplé au runtime. |

---

## 4. Architecture retenue

### 4.1 Contrat CLI minimal commun des 5 `install.py`

Tous les `install.py` doivent accepter ce socle uniforme (sans rupture des options propres à chaque plugin) :

| Drapeau obligatoire | Rôle attendu | Remarques spécifiques |
|---|---|---|
| `--check` | Inspection **100 % lecture seule** (prérequis, source, cible, état installé/dérive) | Manquant aujourd'hui uniquement dans `gravity-bridge/install.py`. |
| `--dry-run` | Simulation complète sans écriture disque | Déjà présent partout. |
| `--force` | Écrase une installation existante ou une cible occupée | À ajouter dans `gravity-bridge/install.py`. |
| `--uninstall` | Désinstalle le plugin ciblé (`--scope`, `--workspace`, `--target`, `--method`) | Doit aussi porter les `--clean-*` dans `gravity-workflow/install.py`. |
| `--scope {global,workspace}` | Cible `~/.gemini/config/plugins/<name>` ou `<ws>/.agents/plugins/<name>` | À ajouter dans `gravity-bridge/install.py`. |
| `--workspace PATH` | Requis si `--scope workspace` (ou pour `--clean-workspace`) | À ajouter dans `gravity-bridge/install.py`. |
| `--target PATH` | Surcharge exacte du répertoire destination (`--method copy` uniquement) | Déjà présent partout. |
| `--method {copy,agy}` | Copie directe stdlib (`copy`) ou délégation à `agy plugin install` (`agy`) | À ajouter dans `gravity-bridge/install.py`. |
| `--plugin-root PATH` | Surcharge du dossier source du plugin | Déjà présent partout. |
| `--skip-validate` | Ignore la validation pré-installation (hors `--strict`) | À ajouter dans `gravity-bridge/install.py` avec alias rétrocompatible `--no-validate` (`dest="skip_validate"`). |
| `--strict` | Échoue sur le moindre avertissement de `validate.py` | Déjà présent partout. |

- **Spécificités `gravity-bridge/install.py` préservées :** `--link`, `--unlink`, `--slug`, `--home`, `--projects-dir`, `--sidecars-dir`, `--source`, `--source-project-id`, `--project-id`, `--configure-config`, `--no-configure-config`, `--config-path`, `--no-validate`. L'ajout des 6 drapeaux du contrat commun garantit `python install.py --check` dès l'onboarding sans casser la liaison de workspaces.
- **Unification `gravity-workflow/install.py` & `uninstall.py` :**
  - Intégrer les options `--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all` dans `gravity-workflow/install.py` (en gardant la garde `--uninstall` / `--workspace-only` incompatible avec `--init-workspace`).
  - Transformer `gravity-workflow/uninstall.py` en wrapper mince (`~30–40 L`) qui :
    1. Affiche sur `stderr` : `[DEPRECATED] Use 'python install.py --uninstall ...' instead of uninstall.py.`
    2. Injecte `--uninstall` si absent (sauf `--workspace-only` / `--check`), puis appelle `install.main(argv)` avec les mêmes arguments et codes de retour.

### 4.2 Orchestrateur local hors-ligne (`gravity/scripts/ecosystem_install.py`)

Placé à la racine du dépôt `gravity` (hors `plugin/` car il opère sur les dépôts clonés et non sur un plugin isolé dans `~/.gemini/config/plugins/`), 100 % stdlib Python 3.10+ :

- **Ordre topologique fixe :** `["gravity", "gravity-workflow", "gravity-metrics", "gravity-architect", "gravity-bridge"]`. `gravity` Core est toujours traité en premier à l'installation/mise à jour (et en dernier lors d'un `--uninstall` multi-modules).
- **Définition des paliers (cohérente avec `docs/getting-started.md`) :**
  - `--tier 1` *(Essentiel)* : `gravity`, `gravity-workflow`
  - `--tier 2` *(Pilotage)* : `gravity`, `gravity-workflow`, `gravity-metrics`
  - `--tier 3` *(Suite complète, défaut si `--modules` absent)* : les 5 dépôts
- **Modes d'action :**
  - `--check` *(mode lecture seule par défaut si aucun autre verbe n'est passé)* : exécute `<repo>/install.py --check` pour chaque module ciblé.
  - `--install` / `--update` (`--update` ajoute `--force`), `--uninstall`
  - Options propagées aux `install.py` cibles : `--dry-run`, `--scope`, `--workspace`, `--method`, `--strict`, `--skip-validate`
  - `--repos-root PATH` (défaut : parent du dépôt `gravity`, résolu relativement), `--modules m1,m2` (excluant `--tier`), `--json`
- **Post-étape déterministe (hors `--check` / `--dry-run` / `--uninstall`) :** exécute `python3 plugin/scripts/init_env.py --json` (ou `--status --json` si `--check`/`--dry-run`) afin de garder `$GRAVITY_HOME/core/modules.json` à jour sans toucher à `~/.gemini/config/config.json`.
- **Fail-closed :** si un module demandé n'existe pas sous `--repos-root` (ou n'a pas d'`install.py`), retourne une erreur structurée explicite sans ignorer silencieusement le manque ; `shell=False` strict sur tous les `subprocess.run`.

### 4.3 Plan de migration legacy 100 % lecture seule (`init_env.py --migration-plan`)

Ajouter `--migration-plan` dans `gravity/plugin/scripts/init_env.py` (mutuellement exclusif avec `--status`, `--check`, `--guide`, compatible `--json` et `--shell {auto,powershell,bash}`) :

1. **Inspection lecture seule :** appelle `detect_legacy_homes(home_dir)` et, pour chaque dossier existant (`~/.gemini/gravity-bridge`, `~/.gemini/gravity-metrics`, `~/.gemini/gravity-workflow`, `~/.gravity`) :
   - Compte les fichiers et la taille totale (avec profondeur/plafond sûr, sans suivre de symlink sortant).
   - Résout le dossier cible via `resolve_module_home(target_module, ...)` (`$GRAVITY_HOME/bridge`, `metrics`, `workflow`).
   - Détecte les collisions fichier par fichier (même nom relatif déjà présent des deux côtés) et marque `conflict: true`.
2. **Sortie structurée (non-destructive) :** génère pour chaque legacy trouvé une séquence en **4 étapes copiables** (adaptée à l'OS ou selon `--shell`) :
   - Étape 1 *(Sauvegarde)* : copie horodatée vers `~/gravity-legacy-backup/<name>/`.
   - Étape 2 *(Copie sans écrasement)* : copie des fichiers sans collision vers `$GRAVITY_HOME/<target_module>/` (`Copy-Item` / `cp -n`), et alerte manuelle s'il y a collision.
   - Étape 3 *(Vérification)* : `python scripts/init_env.py --check`.
   - Étape 4 *(Nettoyage humain explicite)* : commande commentée `#` de suppression à décommenter uniquement après vérification humaine (jamais exécutée ni non-commentée par défaut).
3. **Skill `/gravity` :** ajouter la mention `--migration-plan` sous `/gravity doctor` dans `gravity/plugin/skills/gravity/SKILL.md` sans alourdir la règle légère `plugin/rules/AGENTS.md`.

### 4.4 Ergonomie CLI `gravity-architect` (Notes 2 & 7 ventilées — Lot 4 optionnel)

Issue de la revue d'onboarding (`2026-11-23-notes-export-onboarding-ecosysteme.md`), cette extension est regroupable avec le prochain passage sur `gravity-architect` (Phase 2) pour éviter des lots fragmentés :
1. **Repli `resolve_workspace()` -> `default_architect_home()` (Note 2) :** si `--workspace` et `$GRAVITY_ARCHITECT_WORKSPACE` ne sont pas fournis et qu'aucun atelier n'est détecté dans le CWD ou ses sous-dossiers directs, replier vers `default_architect_home()` uniquement si `(default_architect_home() / "projects.json").is_file()`, sans jamais casser la priorité `--workspace` > `$GRAVITY_ARCHITECT_WORKSPACE` > CWD.
2. **Seuil anti-troncature `--print-delta` (Note 7) :** lorsque le rendu complet de `delta.md` dépasse `8 Ko` (seuil configurable, ex. `--max-stdout-bytes` + option `--max-changelog-lines`), n'imprimer sur `stdout` que le bloc d'en-tête (`Statut éditorial`, `Fichiers auto-mis à jour`, `Cibles éditoriales LLM`, chemin `tracking/snapshots/delta.md`) afin d'éviter la double injection (stdout tronqué + relecture intégrale du fichier).

### 4.5 Plan de tests `unittest` (100 % isolé dans `TemporaryDirectory`)

1. `gravity/tests/test_ecosystem_install.py` :
   - Crée une arborescence factice de 5 dépôts avec `install.py` stubs enregistrant l'ordre et les arguments reçus.
   - Vérifie `--tier 1/2/3`, l'ordre topologique (`gravity` en premier à l'install, en dernier à `--uninstall`), `--check`, `--dry-run`, `--update` → `--force`, et l'échec propre si un dépôt manque.
2. `gravity/tests/test_migration_plan.py` *(ou extension dans `test_init_env.py`)* :
   - Crée des dossiers legacy factices avec et sans collisions dans `$GRAVITY_HOME`.
   - Vérifie `--migration-plan` en `--shell powershell`, `--shell bash` et `--json`, et asserte que **strictement aucun fichier** n'a été créé, modifié ni déplacé sur disque.
3. `gravity-bridge/tests/test_install.py` :
   - Étend les tests existants avec `--check`, `--scope workspace --workspace <tmp>`, `--dry-run`, `--force`, `--skip-validate`/`--no-validate`, `--uninstall` ainsi que la non-régression de `--link` / `--unlink`.
4. `gravity-workflow/tests/test_install.py` & `tests/test_uninstall.py` :
   - Teste `--clean-workspace`, `--clean-registry`, `--clean-legacy` via `install.py --uninstall` et via le wrapper `uninstall.py` (vérifiant l'avertissement de dépréciation sur `stderr`).

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/`](../../tracking/projects/) (`v0.4.x` / `v0.2.1`) :

- **`gravity` :** nouveau script racine `scripts/ecosystem_install.py` + extension `plugin/scripts/init_env.py` (`--migration-plan`) + mise à jour `docs/repo-standard.md`, `README.md`, `plugin/skills/gravity/SKILL.md`, `CHANGELOG.md`. Vérifier que `plugin/scripts/validate.py` garde `ALLOWED_LOCAL_MODULES` propre (aucun import tiers).
- **`gravity-bridge` :** ajout des 6 drapeaux manquants du contrat commun dans `install.py` (avec alias `--no-validate`) sans casser le modèle autonome ni `--link`/`--unlink` ; zéro hook permanent, zéro pollution des workspaces suivis.
- **`gravity-workflow` :** unification des options de nettoyage dans `install.py` et réduction de `uninstall.py` (`717 L` → `<= 50 L`) ; `AGENTS.md` et `docs/validation-and-development.md` mis à jour pour recommander `install.py --uninstall` ; préservation stricte du plugin Core `gravity`.
- **`gravity-metrics` & `gravity-architect` :** déjà alignés sur le contrat à 11 drapeaux ; `gravity-architect` reçoit en Lot 4 optionnel (regroupable Phase 2) le repli `resolve_workspace()` -> `default_architect_home()` et le seuil anti-troncature `--print-delta`.
- **Invariants transverses respectés :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict, zéro `shell=True`, dossiers legacy jamais modifiés ni supprimés automatiquement, branche `dev`.

---

## 6. Découpage en lots & handoffs

1. **Lot 1 (`gravity-bridge`) — Alignement `install.py` sur le contrat commun :**
   - [`2026-11-23-gravity-bridge-cli-install-contract.md`](../../handoffs/archive/2026-11-23-gravity-bridge-cli-install-contract.md) (`done`).
2. **Lot 2 (`gravity-workflow`) — Unification `install.py` & wrapper déprécié `uninstall.py` :**
   - [`2026-11-23-gravity-workflow-unify-install-uninstall.md`](../../handoffs/archive/2026-11-23-gravity-workflow-unify-install-uninstall.md) (`done`).
3. **Lot 3 (`gravity`) — `scripts/ecosystem_install.py`, `init_env.py --migration-plan` & doc :**
   - [`2026-11-23-gravity-ecosystem-install-and-migration-plan.md`](../../handoffs/archive/2026-11-23-gravity-ecosystem-install-and-migration-plan.md) (`done`).
4. **Lot 4 optionnel (`gravity-architect`, regroupable avec Phase 2) — Repli `default_architect_home()` & seuil `--print-delta`.**

---

## 7. Checklist de re-vérification (effectuée le 2026-11-23)

- [x] Drapeaux exacts d'`install.py` relevés sur les 5 dépôts (`gravity-bridge` possède déjà `--no-validate` et manque les 6 drapeaux du contrat commun).
- [x] Options exactes de `gravity-workflow/uninstall.py` (`717 L`) vérifiées (`--all`, `--check`, `--clean-legacy`, `--clean-registry`, `--clean-workspace`, `--dry-run`, `--method`, `--purge-workspace-templates`, `--scope`, `--target`, `--workspace`, `--workspace-only`).
- [x] `LEGACY_HOME_SPECS` et `detect_legacy_homes` vérifiés dans `gravity/plugin/core/registry.py` (`303 L`).
- [x] Compatibilité vérifiée avec [`2026-11-23-dette-technique-srp-dry.md`](../2026-11-23-dette-technique-srp-dry.md) (`audit_ecosystem.py` contrôlera le contrat commun à 11 drapeaux).
- [x] Spec passée en `validated` et handoffs Phase 1 (lots 1 à 3) générés dans `handoffs/`.
