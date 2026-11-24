# Collecte uniformisée v2 optimisée en tokens & skill `/gravity-architect`

- **Date :** 2026-11-22
- **Statut :** `validated`
- **Projets impactés :** `gravity-architect` *(dépôt courant ; aucune modification dans `gravity` ni `gravity-metrics`)*
- **Compatibilité Antigravity ciblée :** App `v2.34.0+` / CLI `agy` (`1.1.23+` / `v1.5+`)
- **Handoffs générés :** aucun *(spécification interne implémentée directement dans le dépôt courant)*

---

## 1. Problème & Objectif

Lors des mises à jour des dépôts frères (`../gravity`, `../gravity-metrics`) ou des releases Google Antigravity, le rafraîchissement de l'atelier de conception nécessitait jusqu'ici plusieurs appels manuels (`git status`, `git tag`, `git log`, lecture des `CHANGELOG.md`, `plugin.json`, `AGENTS.md`) puis la réécriture complète des tableaux et fiches Markdown.

**Objectif :**
1. **Uniformiser la collecte de données (`schema_version: 2`)** 100 % côté Gravity Architect à partir des sources natives des dépôts frères (sans ajouter de fichier contrat dans `../gravity` ni `../gravity-metrics`).
2. **Réduire drastiquement la consommation de tokens** grâce à un **micro-delta** (`delta.json` / `delta.md`) et à la mise à jour automatique à **0 token** des zones factuelles via balises `<!-- AUTO:START/END -->`.
3. **Exposer la commande `/gravity-architect`** (`.agents/skills/gravity-architect/SKILL.md`), avec chemins 100 % relatifs et alignée sur le futur renommage du dossier `gravity-concept` → `gravity-architect`.

---

## 2. Vérification des capacités natives Antigravity

| Mécanisme natif évalué | Analyse | Décision |
|---|---|---|
| **Hook `PreInvocation` dans `.agents/hooks.json`** | Permettrait 0 token avant le tour modèle comme `gravity-metrics`, mais entrerait en conflit avec l'auto-protection `PreToolUse` de `gravity` (blocage d'écriture sur `.agents/hooks.json`) et imposerait une adaptation Windows sur `python3` | **Rejeté** pour l'atelier de conception |
| **Skill workspace `.agents/skills/gravity-architect/SKILL.md`** | Découvert nativement avec chargement progressif (`progressive disclosure`, 0 token hors invocation), sans conflit `PreToolUse` et portable OS | **Retenu** |

---

## 3. Options évaluées & Arbitrages

| Option | Avantages | Inconvénients / Risques | Coût / Maintenance |
|---|---|---|---|
| **Option A — Skill `/gravity-architect` + `sync_tracking.py` v2 (micro-delta + blocs `<!-- AUTO:START/END -->`)** *(retenue)* | 1 seule commande Python, mise à jour mécanique 0 token des tableaux/alertes/handoffs, LLM sollicité uniquement si `EDITORIAL_UPDATE_REQUIRED`, zéro écriture hors dépôt | Nécessite de préserver les commentaires HTML `<!-- AUTO:START/END -->` lors des éditions manuelles | Faible, 100 % stdlib Python 3 |
| **Option B — Micro-delta seul sans balises** | Aucun marqueur HTML dans les Markdown | Le LLM consomme encore des tokens pour mettre à jour chaque tableau/ligne de date/liste à chaque relance | Moyen en tokens |
| **Option C — Régénération 100 % Python des fiches** | 0 token total sur les fiches | Écrase les analyses humaines, arbitrages et pistes d'évolution | Rigide |

**Décision retenue :** **Option A** (architecture hybride à blocs balisés + micro-delta compact + skill `/gravity-architect`).

---

## 4. Architecture retenue

### 4.1 Schéma canonique `projects.json` v2 & collecte uniforme (`scripts/sync_tracking.py`)
- Champs normalisés par projet dans `projects.json` (`schema_version: 2`) : `main_branch`, `default_dev_branch`, `agents_file`, `runtime_ignore_paths` (`[".agents/", ".agents"]`).
- Données collectées par `collect_project_snapshot()` :
  - **Manifest vs installé :** comparaison entre `plugin_version` (dépôt) et `installed_version` (`~/.gemini/config/plugins/`), exposant `install_drift`.
  - **Divergence de branches (`stable.branches`) :** `main_head`, `dev_head`, `main_tag`, `main_ahead_of_dev`, `dev_ahead_of_main`, `branch_drift`.
  - **`CHANGELOG.md` structuré :** `changelog_sha256` + `extract_latest_changelog_section()` (dernière section bornée à 45 lignes).
  - **`AGENTS.md` structuré :** `agents_md_sha256` + `agents_md_lines` pour calcul de diff unifié compact (≤ 35 lignes) en cas de modification.
  - **WIP code vs runtime :** filtrage des `runtime_ignore_paths` exposant `code_wip_count` et `runtime_only_wip`.
- **Inventaire local (`collect_concept_artifacts`) :** indexation de `specs/*.md`, `handoffs/*.md` et `handoffs/archive/*.md` (hors `_TEMPLATE.md`).
- **Veille Antigravity (`parse_antigravity_changelog`) :** extraction des titres descriptifs `release_titles` et zéro réécriture de `tracking/antigravity/<slug>.md` lorsque seules les dates de synchro changent (`_strip_sync_line`).

### 4.2 Micro-delta (`delta.json` / `delta.md`) & Mise à jour hybride `<!-- AUTO:START/END -->`
- `compute_delta()` compare le snapshot courant avec le précédent (`ecosystem_snapshot.json`) et émet :
  - `needs_editorial_update` (`NO_EDITORIAL_CHANGES` vs `EDITORIAL_UPDATE_REQUIRED`)
  - `editorial_targets` (`tracking/projects/<id>.md`, `AGENTS.md`, `tracking/antigravity/IMPACT.md`)
  - `hygiene_alerts` (`dev` vs `main`, écart plugin installé, absence de `CHANGELOG.md`, WIP code non commité, `agy` local en retrait)
- `apply_auto_doc_updates()` met à jour les blocs balisés datés au jour (`YYYY-MM-DD`) pour garantir une **idempotence stricte** (0 diff au 2e passage si rien n'a changé) :
  - `ECOSYSTEM.md` : `ecosystem-meta`, `ecosystem-projects`, `ecosystem-antigravity`, `ecosystem-artifacts`, `ecosystem-hygiene`
  - `tracking/projects/<id>.md` : `project-meta:<id>`, `project-handoffs:<id>`
  - `tracking/antigravity/IMPACT.md` : `antigravity-meta`
- Options CLI : `--print-delta`, `--check` / `--dry-run`, `--no-apply-docs`, `--concept-root`, `--offline`, `--save-raw`, `--releases`.

### 4.3 Skill `/gravity-architect` (`.agents/skills/gravity-architect/SKILL.md`)
- `/gravity-architect` / `/gravity-architect sync` : lance `python scripts/sync_tracking.py --print-delta`, s'arrête sans lire d'autres fichiers si `NO_EDITORIAL_CHANGES`, sinon n'édite que les `Cibles éditoriales LLM`.
- `/gravity-architect status` : lit uniquement `tracking/snapshots/delta.md` (ou `ECOSYSTEM.md`).
- Pas de commit automatique par défaut (uniquement sur `--commit` ou demande explicite).

---

## 5. Impacts inter-projets & Invariants vérifiés
- **`gravity` & `gravity-metrics` :** strictement en lecture seule ; aucun fichier ajouté ou modifié dans les dépôts frères.
- **Atelier `Gravity Architect` :** 100 % Python 3 stdlib, encodage UTF-8 explicite, zéro `shell=True`, chemins 100 % relatifs prêts pour le renommage du dossier `gravity-concept` → `gravity-architect`.

---

## 6. Découpage en handoffs
Aucun handoff externe requis : implémenté directement dans le dépôt courant et couvert par `tests/test_sync_tracking.py`.
