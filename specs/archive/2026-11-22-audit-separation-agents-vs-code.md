# Séparation Audits Agents vs Audits Code

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` (`v0.4.1`), `gravity-architect` (`v0.4.0`)
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-metrics-agent-audits-scope-v0.4.1.md`](../../handoffs/archive/2026-11-22-gravity-metrics-agent-audits-scope-v0.4.1.md) · [`2026-11-22-gravity-architect-code-audit-and-hygiene-v0.4.0.md`](../../handoffs/archive/2026-11-22-gravity-architect-code-audit-and-hygiene-v0.4.0.md)

---

## 1. Problème & Critères de succès

### Problème constaté
Trois responsabilités distinctes étaient jusqu'ici mélangées sous `audits/` :
1. **Metrics (`gravity-metrics`) :** la **mesure factuelle chiffrée** des sessions (coûts, tokens, cache, appels outils, arbre d'agents).
2. **Audit Agent (`audits/agents/`) :** le **diagnostic qualitatif** du comportement et de la conformité d'exécution des agents sur une trajectoire.
3. **Audit Code & Architecture (`audits/code/`) :** le **diagnostic technique** des dépôts, contrats `module.json`, invariants `AGENTS.md` et qualité logicielle (géré par `gravity-architect`).

Dans `gravity-metrics v0.4.0`, `audits_reader.py` scannait tout dossier `audits/` sans distinction et l'onglet UI s'appelait simplement `Audits`. Côté `gravity-architect`, `init_workspace.py` ne déployait pas encore `audits/{agents,code}` ni `/gravity-architect audit`, et `sync_tracking.py` présentait deux anomalies relevées lors de l'audit `#01` (`AUD-01-04` dépassement `ECOSYSTEM.md` via la liste non bornée des handoffs archivés, `AUD-01-05` faux positif SemVer sur `agy 1.5.14` vs `v1.5.12`).

### Critères de succès
- Deux sous-dossiers explicites et séparés dans l'atelier : `audits/agents/` et `audits/code/`, chacun avec son `README.md` et son `_TEMPLATE.md`.
- `gravity-metrics v0.4.1` ne découvre, ne liste et ne lit **strictement que** `audits/agents/` (jamais `audits/code/`), et renomme son libellé UI `Audits` → `Audits Agents` tout en restant rétrocompatible (`view="audits"`).
- `gravity-architect v0.4.0` déploie `audits/code/` + `audits/agents/.gitkeep`, documente `/gravity-architect audit [projet|all]` pour les audits Code/Architecture uniquement, et corrige `AUD-01-04` + `AUD-01-05` dans `sync_tracking.py`.

---

## 2. Capacités natives Antigravity vérifiées
- Les MCP Apps (`gravity-metrics`) et skills (`/gravity-architect`, `/gravity-metrics`) s'appuient sur les conventions d'arborescence définies dans chaque plugin : le filtrage strict de chemin côté lecteur Python et la séparation des templates dans `gravity-architect` ne sont couverts par aucune option native Antigravity.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives écartées | Verdict |
|---|---|---|---|
| **Organisation dans l'atelier** | **2 sous-dossiers explicites :** `audits/agents/` et `audits/code/` (+ `README.md` et `_TEMPLATE.md` propres) | Dossier plat `audits/` avec champ YAML/métadonnée `Type:` ; ou 2 dossiers racine `audits-agents/` / `audits-code/` | **Retenue** |
| **Rôle de `gravity-metrics`** | Mesure chiffrée + lecteur **lecture seule** strict de `audits/agents/` (libellé UI `Audits Agents`) | Lecture indifférenciée de `audits/` ; ou retrait total de l'onglet Audits ; ou écriture d'audits par `gravity-metrics` | **Retenue** |
| **Portée de mise en œuvre** | **Alignement complet** : réorg `gravity-studio` + `gravity-metrics v0.4.1` + `gravity-architect v0.4.0` (avec `AUD-01-04`/`AUD-01-05`) | Patch `gravity-metrics` seul sans `/gravity-architect audit` | **Retenue** |

---

## 4. Architecture retenue

### Lot 1 — `gravity-metrics v0.4.1` (scoping `audits/agents/`)
- **`plugin/metrics/audits_reader.py` :**
  - `discover_audit_roots()` cible `<ws>/audits/agents` pour `workspace_dirs`, `cwd` et `bridge_db`.
  - Si `audits_dir` explicite ou `$GRAVITY_AUDITS_DIR` pointe un dossier parent `audits/` contenant `agents/` (ou `agents/` et `code/`), résoudre vers `<dir>/agents` (ou rejeter `<dir>/code`).
  - Dans `list_audits()` et `read_audit()`, exclure/refuser *fail-closed* tout chemin dont la résolution ou les segments traversent un dossier `code` (`audits/code/` jamais listé ni lu).
- **UI & MCP (`plugin/mcp/ui/app_js.py`, `plugin/mcp/server.py`) :**
  - Renommer le libellé affiché de l'onglet `Audits` → `Audits Agents` et clarifier le message d'état vide (`audits/agents/`).
  - Préserver `open_metrics_dashboard.view == "audits"` et les noms d'outils MCP (`metrics_list_audits`, `metrics_read_audit`) pour 100 % de rétrocompatibilité.

### Lot 2 — `gravity-architect v0.4.0` (`audits/code/`, `/gravity-architect audit` & fixes `AUD-01-04`/`AUD-01-05`)
- **Templates & initialisation (`plugin/templates/`, `init_workspace.py`, `validate.py`) :**
  - Ajouter `plugin/templates/audit-code-template.md` et `plugin/templates/audit-code-readme.md` (génériques, 0 fuite `PRIVATE_LEAK_RES`).
  - `init_workspace.py` déploie idempotemment `audits/code/README.md`, `audits/code/_TEMPLATE.md` et `audits/agents/.gitkeep`.
  - `validate.py` inclut ces 2 templates dans `REQUIRED_TEMPLATES`.
- **Skill & règle (`SKILL.md`, `rules/AGENTS.md` < 2 048 o) :**
  - Ajouter `/gravity-architect audit [projet|all]` : audit **Code & Architecture** en lecture seule sur les dépôts suivis → `audits/code/<YYYY-MM-DD>-audit-code-<cible>.md` + mise à jour `audits/code/README.md` (sans jamais produire d'audit agent ni de métriques).
- **Corrections `sync_tracking.py` (`AUD-01-04` & `AUD-01-05`) :**
  - `_build_ecosystem_blocks()` : résumer `Handoffs archivés` sur **1 ligne** comme `Spécifications archivées` (`{N} *(dernier : [...])*`).
  - `_format_project_handoffs_block()` : limiter l'affichage des handoffs archivés par fiche projet aux **3** plus récents + `*(+N plus anciens dans `handoffs/archive/`)*`.
  - `_parse_semver_tuple()` : comparer les versions SemVer en tuples d'entiers pour `local_cli_check` dans `compute_delta_with_state()` et `impact_path`, n'émettant l'alerte `en retrait` / `écart` que lorsque `local_tuple < latest_tuple`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../../templates/repo-standard.md), [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) et [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md) :
  - 100 % stdlib Python 3.10+ (UTF-8 sans BOM, LF), zéro `shell=True`, zéro fuite `PRIVATE_LEAK_RES`, `rules/AGENTS.md` `< 2 048` octets sans frontmatter, `plugin.json` strictement 9 champs.
  - Zéro écriture dans `audits/` par `gravity-metrics` ; lecture seule stricte sur les dépôts suivis par `gravity-architect`.

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-metrics-agent-audits-scope-v0.4.1.md`](../../handoffs/archive/2026-11-22-gravity-metrics-agent-audits-scope-v0.4.1.md) — *Scoping strict `audits/agents/` et libellé `Audits Agents` dans `gravity-metrics v0.4.1`.*
2. [`2026-11-22-gravity-architect-code-audit-and-hygiene-v0.4.0.md`](../../handoffs/archive/2026-11-22-gravity-architect-code-audit-and-hygiene-v0.4.0.md) — *`audits/code/`, `/gravity-architect audit`, et correctifs `AUD-01-04` + `AUD-01-05` dans `gravity-architect v0.4.0`.*
