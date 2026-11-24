# Principes KISS..CUPID sur init et AGENTS.md

- **Date :** 2026-11-23
- **Statut :** `done`
- **Projets impactés :** `tous (5 modules)` *(principalement `gravity-workflow`, `gravity-architect`, `gravity`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Ordre programme :** **2/6** *(après Phase 1 CLI/Lifecycle ; avant Phase 3 tokens & signaux)*
- **Handoffs :** [`gravity-workflow`](../../handoffs/archive/2026-11-23-gravity-workflow-init-principles.md), [`gravity-architect`](../../handoffs/archive/2026-11-23-gravity-architect-init-guard-cli.md), [`gravity`](../../handoffs/archive/2026-11-23-gravity-core-agents-validate.md)

---

## 1. Objectif & décisions de cadrage (issues du `/grill-me`)

Assurer que l'écosystème Gravity applique **KISS, YAGNI, DRY, SOLID et CUPID** à la fois **dans ce que génère l'initialisation** et **dans les scripts d'initialisation eux-mêmes**, tout en vérifiant que l'ensemble des `AGENTS.md` restent conformes à ces principes, économes en tokens et contrôlés par des garde-fous légers.

**Décisions validées :**
1. **Double périmètre `init` :** (a) contenu injecté dans les projets/ateliers initialisés (`AGENTS.md` + règles) **et** (b) architecture/code des 3 scripts d'init (`gravity/plugin/scripts/init_env.py`, `gravity-architect/plugin/scripts/init_workspace.py`, `gravity-workflow/plugin/scripts/init_workspace.py`).
2. **Audit `AGENTS.md` multi-couches :** couvrir les 4 couches (`5` dépôts Gravity, `4` `plugin/rules/AGENTS.md`, `2` templates d'init + `gravity-studio/AGENTS.md`) et leurs redondances inter-couches.
3. **Stratégie d'injection économe en tokens :**
   - **1 ligne d'ancrage ultra-compacte** dans `AGENTS.md` (`always_on`, ~100–175 o),
   - **+ 1 règle dédiée chargée à la demande** (`trigger: model_decision`, **0 token permanent**, chargée uniquement en conception, refactor ou revue).
4. **Garde-fous légers (harmonisés D4) :** budgets octets vérifiés dans `validate.py` (`<= 2 500 o` pour `AGENTS.md` racine/workspace ; pour `plugin/rules/AGENTS.md` : **cible éditoriale `<= 600 o`** avec avertissement et **plafond strict bloquant `<= 1 000 o`**) + critère KISS/YAGNI/DRY/SOLID/CUPID dans `reviewer` (et `planner`).
5. **Séparation SRP :** fiche dédiée ; les notes d'onboarding générales ont été ventilées puis archivées dans [`archive/2026-11-23-notes-export-onboarding-ecosysteme.md`](2026-11-23-notes-export-onboarding-ecosysteme.md).

---

## 2. Audit des 12 `AGENTS.md` (état actuel `v0.4.x` / `v0.2.1`)

### 2.1 Inventaire chiffré par couche

*100 % des 12 fichiers sont propres en encodage (UTF-8 sans BOM, LF). Estimation : `1 token ≈ 4 octets`.*

| Couche | Fichier | Taille | ~Tokens | Lignes | Cite KISS..CUPID | Budget vérifié (`validate.py`) |
|---|---|---:|---:|---:|:---:|---|
| `plugin/rules/` *(always_on)* | `gravity/plugin/rules/AGENTS.md` | 963 o | ~241 | 6 | Non | `< 2 048 o` |
| `plugin/rules/` *(always_on)* | `gravity-architect/plugin/rules/AGENTS.md` | **1 124 o** | ~281 | 7 | Non | `< 2 048 o` *(dépasse `1 000 o`)* |
| `plugin/rules/` *(always_on)* | `gravity-bridge/plugin/rules/AGENTS.md` | **649 o** | ~162 | 5 | Non | `< 2 048 o` + `<= 5 L` |
| `plugin/rules/` *(always_on)* | `gravity-metrics/plugin/rules/AGENTS.md` | **1 008 o** | ~252 | 6 | Non | `< 2 048 o` *(dépasse `1 000 o`)* |
| `plugin/rules/` *(always_on)* | `gravity-workflow/plugin/rules/` | *(absent)* | 0 | — | — | *(non requis)* |
| **Sous-total `plugin/rules/`** | **4 fichiers** | **3 744 o** | **~936** | — | — | — |
| Racine dépôt | `gravity/AGENTS.md` | 2 084 o | ~521 | 18 | Oui | **Aucun** *(doc seul)* |
| Racine dépôt | `gravity-architect/AGENTS.md` | 1 980 o | ~495 | 19 | Oui | **Aucun** *(doc seul)* |
| Racine dépôt | `gravity-bridge/AGENTS.md` | 2 221 o | ~555 | 22 | Oui | **Aucun** *(doc seul)* |
| Racine dépôt | `gravity-metrics/AGENTS.md` | 2 203 o | ~551 | 18 | Oui | **Aucun** *(doc seul)* |
| Racine dépôt | `gravity-workflow/AGENTS.md` | 2 195 o | ~549 | 23 | Oui | **Aucun** *(doc seul)* |
| **Sous-total dépôts** | **5 fichiers** | **10 683 o** | **~2 671** | — | **5/5** | — |
| Template init | `gravity-architect/plugin/templates/AGENTS.md` | 1 549 o | ~387 | 18 | Implicite | `<= 2 500 o` |
| Template init | `gravity-workflow/workspace-template/AGENTS.md` | 1 367 o | ~342 | 14 | **Non** | **Aucun** *(existence seule)* |
| Atelier actif | `gravity-studio/AGENTS.md` | ~1 549 o | ~387 | 18 | Implicite | `<= 2 500 o` *(atelier)* |
| **Total global** | **12 fichiers** | **~18 892 o** | **~4 723** | — | — | — |

### 2.2 Constats par principe (KISS, YAGNI, DRY, SOLID, CUPID) & sobriété

1. **Dérive mesurée sur `plugin/rules/AGENTS.md` :** les 4 règles cumulées pèsent désormais **`3 744 o`** (`~936` tokens `always_on`), et deux d'entre elles (`gravity-architect` `1 124 o`, `gravity-metrics` `1 008 o`) dépassent déjà `1 000 o`. D'où le **double seuil D4** : avertissement au-delà de **`600 o`** (cible de compaction en Phase 3 vers `<= 2 000 o` cumulés) et blocage strict au-delà de **`1 000 o`** (remplaçant `< 2 048 o` dans `validate.py`).
2. **Écart standard `gravity-workflow/plugin/rules/` :** `gravity/docs/repo-standard.md` §1 déclare `plugin/rules/AGENTS.md` pour tout dépôt plugin, mais `gravity-workflow` n'en a pas (choix pertinent côté sobriété car il déploie `.agents/rules/` dans le workspace cible). Trancher explicitement l'exception dans `repo-standard.md` (DRY/cohérence documentaire).
3. **Redondances intra-fichier et inter-couches dans les 5 `AGENTS.md` racine :**
   - Chaque `AGENTS.md` racine contient 2 puces qui répètent la même règle (`Branche dev obligatoire` + `Git & versioning : jamais sur main`), et ré-explique la distinction `gravity` vs `gravity-workflow` / `$GRAVITY_*_HOME` déjà présente dans `plugin/rules/AGENTS.md`.
   - En workspace mono-dépôt, une autonomie minimale est voulue (**CUPID — Composable**), mais en multi-workspace les 5 dépôts chargent `~2 671` tokens `always_on`. Fusionner les doublons internes et élaguer ce que couvre déjà `plugin/rules/AGENTS.md` permet de ramener chaque `AGENTS.md` racine de `~2 100 o` à **`~1 450–1 650 o`** (`-25 %` à `-30 %`, soit ~`700–850` tokens économisés en multi-workspace) sans perte d'information.
4. **Slogan passif vs critère vérifiable :** les 5 `AGENTS.md` racine citent « KISS, YAGNI, DRY, SOLID, CUPID », mais sans contrôle outillé ni grille de revue (preuve : la duplication massive constatée dans `gravity-workflow/plugin/scripts/init_workspace.py` malgré l'invariant DRY affiché).
5. **Absence des principes dans les templates d'init :** `gravity-workflow/workspace-template/AGENTS.md` ne mentionne aucun des 5 principes ; `gravity-architect/plugin/templates/AGENTS.md` couvre implicitement KISS/YAGNI (Challenger, Natif d'abord) mais pas DRY/SOLID/CUPID.
6. **Angle mort `validate.py` :** `gravity/docs/repo-standard.md` §4 fixe `<= 2 500 o` pour les `AGENTS.md` racine, mais aucun des 5 `validate.py` (ni `workspace_validator.py` côté `gravity-workflow`) ne contrôle la taille de `AGENTS.md` racine/workspace.

---

## 3. Audit KISS / YAGNI / DRY / SOLID / CUPID des 3 scripts `init`

### 3.1 `gravity-workflow/plugin/scripts/init_workspace.py` (`14 821 o`, 342 L post `v0.3.0`) — Priorité haute

- **Violation DRY majeure (source de vérité dupliquée) :** **12 fichiers sur 13** de `workspace-template/` sont recopiés verbatim en constantes chaînes Python dans `init_workspace.py` (`AGENTS_MD`, `MCP_CONFIG_JSON`, `RULE_01_SAFETY` à `RULE_05_GIT_VERSIONING`, `PROGRESS_*`, `BACKLOG_MD`, `LIVE_STATE_*`, `PROFILE_JSON`, `GRAVITY_GITIGNORE`). Seul `evals/cases.json` est copié depuis le disque.
- **Violation DRY interne :** `PROGRESS_FULL_MD` vs `PROGRESS_QUICKSTART_MD` (L103–147) et `LIVE_STATE_JSON` vs `LIVE_STATE_QUICKSTART_JSON` (L154–190) dupliquent ~95 % de leur texte alors que seules 2–4 lignes changent.
- **Violation YAGNI / généricité projet :**
  - En `--mode full`, `init_workspace.py` crée inconditionnellement `.agents/rules/02-python-stdlib.md` et `.agents/rules/03-api-architecture.md` dans **n'importe quel projet cible** (même non-Python ou sans API).
  - Parallèlement, `plugin/agents/planner.md` (L28) code en dur `100 % stdlib Python 3` comme invariant universel de tout projet initialisé.
- **Défaut portabilité LF :** `dest.write_text(content, encoding="utf-8")` sans `newline="\n"` (risque CRLF sous Windows, contraire à l'invariant LF).
- **Violation SOLID (SRP) :** 230 lignes de contenu statique mélangées à la logique CLI/déploiement dans un même script.
- **Pistes retenues :**
  1. Faire de `plugin/templates/` (comme `gravity-architect`) la **source de vérité unique** consommée par `init_workspace.py` (et garantir la parité avec `workspace-template/` par génération ou test unitaire strict).
  2. Paramétrer `PROGRESS.md` et `live_state.json` selon `mode` via une petite fonction pure au lieu de 2 paires de constantes dupliquées.
  3. Utiliser un helper `_write_utf8_lf()` (`newline="\n"`).
  4. Rendre `02-python-stdlib.md` et `03-api-architecture.md` opt-in ou conditionnés au profil/stack (ex. `--stack python` / détection légère), ou les garder en exemples clairement optionnels plutôt qu'imposés par défaut à tout dépôt non-Python.
  5. Retirer `100 % stdlib Python 3` codé en dur dans `plugin/agents/planner.md` L28 au profit des invariants déclarés dans l'`AGENTS.md` du projet cible.

### 3.2 `gravity-architect/plugin/scripts/init_workspace.py` (`31 781 o`, `889 L` en `v0.4.0`) — Bonne base comportementale, croissance monolithique

- **Points forts :** source de vérité unique dans `plugin/templates/` (DRY respecté), écriture UTF-8 + `newline="\n"`, sortie JSON/résumé propre et idempotente, support complet `--discover`/`--add`/`audits/code/`.
- **Ajustements retenus :**
  1. **CUPID (Predictable) / KISS (Phase 2) :** `--workspace` par défaut vaut `.` ; `plugin.json` n'est inspecté aujourd'hui que pour la découverte (L477) — ajouter un garde-fou refusant (sauf `--force`) d'initialiser un atelier dans un dépôt produit détecté (`.git` + `plugin/plugin.json` ou manifeste code sans `projects.json`).
  2. **SOLID / CUPID (Phase 2) :** simplifier `_deploy_file()` pour qu'il retourne un statut (`"created" | "updated" | "skipped"`) au lieu de muter 3 listes passées en paramètres.
  3. **Template `AGENTS.md` (Phase 2) :** intégrer KISS/YAGNI/DRY/SOLID/CUPID en 1 ligne dans l'invariant 1 (`Challenger`) — `+45 o` seulement (`~1 595 o`, largement `<= 2 500 o`).
  4. **Ergonomie CLI `gravity-architect` (Notes 2 & 7 ventilées depuis Phase 1) :**
     - *Note 2 :* repli explicite de `resolve_workspace()` vers `default_architect_home()` si `(default_architect_home() / "projects.json").is_file()` sans atelier local dans le CWD (en préservant `--workspace` > `$GRAVITY_ARCHITECT_WORKSPACE` > CWD).
     - *Note 7 :* seuil anti-troncature `stdout` (`> 8 Ko`) sur `sync_tracking.py --print-delta` + option `--max-changelog-lines` pour éviter la double injection de `delta.md`.
  5. **Découpage SRP (`889 L > 800 L`, D5) :** renvoyé explicitement en **Phase 6** ([`2026-11-23-dette-technique-srp-dry.md`](2026-11-23-dette-technique-srp-dry.md), Lot 2 `gravity-architect` via `plugin/core/discovery.py` + `io_utils.py`).

### 3.3 `gravity/plugin/scripts/init_env.py` (`21 597 o`, 602 L post Phase 1) & `core/registry.py` (`303 L`) — Très propre

- **Points forts :** séparation stricte `core/registry.py` (domaine/contrat) vs `scripts/init_env.py` (CLI), zéro fichier créé dans le workspace utilisateur (SRP strict vis-à-vis de `gravity-workflow` et `gravity-architect`), détection legacy 100 % lecture seule.
- **Ajustements retenus :**
  1. **KISS / sobriété :** aucun fichier `AGENTS.md` ne doit être écrit par `/gravity init` dans les projets cibles (préserver strictement SRP).
  2. **Standard écosystème (`docs/repo-standard.md`) :** documenter les plafonds vérifiés D4 (`AGENTS.md` racine `<= 2 500 o`, `plugin/rules/AGENTS.md` cible `<= 600 o` / strict `<= 1 000 o`), l'exception `gravity-workflow/plugin/rules/`, et coordonner avec le Lot 3 de Phase 1 (`ecosystem_install.py` / `--migration-plan`).

---

## 4. Spécification cible de l'injection économe & des garde-fous

### 4.1 Ancre `AGENTS.md` (1 ligne, `always_on`)

- **`gravity-workflow` (`workspace-template/AGENTS.md` / `plugin/templates/AGENTS.md`) :**
  ```markdown
  7. **Ingénierie & sobriété :** appliquer **KISS, YAGNI, DRY, SOLID, CUPID** (critères détaillés chargés à la demande via `.agents/rules/06-engineering-principles.md` en conception, refactor ou revue).
  ```
  *Impact : `+189 o` (~47 tokens), total `~1 556 o` (`<= 2 500 o`).*

- **`gravity-architect` (`plugin/templates/AGENTS.md`) :**
  ```markdown
  1. **Challenger (KISS, YAGNI, DRY, SOLID, CUPID) :** questionner le besoin réel, éviter sur-ingénierie et duplication, exposer angles morts et compromis (complexité vs ROI).
  ```
  *Impact : `+46 o` (~12 tokens), total `~1 595 o` (`<= 2 500 o`).*

### 4.2 Règle conditionnelle dédiée (`gravity-workflow` : `.agents/rules/06-engineering-principles.md`)

- **Coût `always_on` :** **0 token** (`trigger: model_decision`). Déployée dès `--mode quickstart` et `--mode full`.
- **Contenu cible (~750 o, langage-agnostique) :**
  ```markdown
  ---
  trigger: model_decision
  description: Critères vérifiables KISS, YAGNI, DRY, SOLID et CUPID à charger lors de toute conception, création de module/script, refactorisation ou revue.
  ---

  # Principes d'ingénierie (KISS, YAGNI, DRY, SOLID, CUPID)

  1. **KISS :** choisir la solution la plus simple qui couvre le besoin prouvé ; rejeter toute couche ou abstraction non justifiée.
  2. **YAGNI :** ne générer ni configurer aucune option, règle spécifique de langage ou fonctionnalité spéculative « au cas où ».
  3. **DRY :** maintenir une source de vérité unique par donnée, template ou règle (ne pas dupliquer des fichiers de template en constantes).
  4. **SOLID :** séparer logique métier, I/O et interface CLI (responsabilité unique) ; privilégier des contrats petits et extensibles sans casser l'existant.
  5. **CUPID :** concevoir des unités composables, prévisibles, idiomatiques et centrées domaine, testables isolément.
  ```

### 4.3 Garde-fous légers (`reviewer`, `planner`, `validate.py`)

| Composant | Évolution ciblée | Impact tokens |
|---|---|---|
| `gravity-workflow/plugin/agents/reviewer.md` | Ajouter un critère sous *Preuve ou Silence* : `MAJOR` en cas de duplication avérée de source de vérité ou de violation manifeste d'un invariant KISS/YAGNI/DRY/SOLID/CUPID sur le diff ; `NIT` pour les simplifications optionnelles. | ~+45 tok *(uniquement à l'invocation du reviewer)* |
| `gravity-workflow/plugin/agents/planner.md` | Remplacer `100 % stdlib Python 3` codé en dur (L28) par les invariants du projet cible (`AGENTS.md` / règles actives) et vérifier KISS/YAGNI/DRY avant de planifier tout nouveau fichier/abstraction. | ~0 tok *(remplacement neutre)* |
| `validate.py` *(5 dépôts + `workspace_validator.py`)* | Vérifier `AGENTS.md` racine/workspace `<= 2 500 o` (UTF-8 sans BOM, LF) ; abaisser le plafond bloquant (`report.error`) de `plugin/rules/AGENTS.md` de `2 048 o` à **`<= 1 000 o`** (compaction immédiate d'`architect` de `1 124 o` à `<= 950 o`), avec note informative `report.info` entre `601` et `1 000 o` pour préserver `--strict` avant la compaction globale `<= 600 o` de Phase 3 (`report.warn`) ; vérifier la parité `plugin/templates/` vs `workspace-template/` côté `gravity-workflow`. | **0 tok** *(contrôle 100 % déterministe)* |

---

## 5. État vérifié sur les dépôts actuels (`2026-11-23` — `v0.4.x` / `v0.3.0-dev`)

- [x] **`gravity-workflow` :** `init_workspace.py` (`342 L` post `v0.3.0`) duplique toujours `AGENTS_MD` en constantes Python, n'utilise pas `newline="\n"` et génère encore `02-python-stdlib.md` ; `workspace-template/AGENTS.md` ne cite pas encore KISS..CUPID ; `planner.md` mentionne toujours `stdlib` ; `reviewer.md` ne vérifie pas encore KISS..CUPID.
- [x] **`gravity-architect` :** `init_workspace.py` (`889 L`) ne bloque pas encore `--workspace .` dans un dépôt produit ; `templates/AGENTS.md` ne cite pas encore explicitement KISS..CUPID ; `plugin/rules/AGENTS.md` pèse `1 124 o`.
- [x] **`gravity` (`docs/repo-standard.md`) + `validate.py` (5 dépôts) :** seuils `AGENTS.md` (`<= 2 500 o`) et `plugin/rules/AGENTS.md` (`<= 600 o` cible / `<= 1 000 o` strict) non encore appliqués.
- [x] **5 `AGENTS.md` racine :** entre `1 980 o` et `2 261 o` — compactables sous `~1 650 o` chacun.
- [x] **Prochaine étape :** après clôture de la Phase 1, spec passée en `validated` avec génération et dispatch Bridge des 3 `handoffs/` (`gravity-workflow`, `gravity-architect`, `gravity`) ; Phase 3 compactera ensuite `plugin/rules/AGENTS.md <= 600 o` (promotion de `> 600 o` en `report.warn`).
