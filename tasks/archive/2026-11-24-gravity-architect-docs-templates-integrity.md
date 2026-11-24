# Handoff — `gravity-architect` : Templates renforcés, `validate.py`, hygiène `sync_tracking` & docs

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-24-docs-templates-ecosystem-integrity.md`
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
1. Synchroniser et renforcer les templates de `plugin/templates/` (`TPL-02`, `TPL-03`, `TPL-04`, `TPL-07`, `TPL-08`) sur les modèles durcis de l'atelier `gravity-studio` et aligner `core/renderers.py` sur `ECOSYSTEM.md` / `project-card-template.md`.
2. Aligner `plugin/scripts/validate.py` sur le contrat écosystème (`INT-01`, `INT-03`, `INT-06`).
3. Ajouter une alerte hygiène légère dans `sync_tracking.py` (`INT-07`) si les `_TEMPLATE.md` d'un atelier dérivent de `plugin/templates/` ou si un lien relatif cassé / URL `file:` apparaît en couche Hot ou dans `audits/*/README.md`.
4. Corriger les contradictions dans `CHANGELOG.md [Unreleased]` et `README.md` (`DOC-08`).

## Décisions figées
- Enum `ui.mode` accepté par `validate.py` : `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}` (conserver `"native-mcp-app"` uniquement en tolérance legacy si déjà couvert par un test existant, ou mettre à jour le test si alignement strict).
- `sync_tracking.py` reste lecture seule sur les dépôts suivis et ne bloque pas `--ack-editorial` pour une simple alerte hygiène de template/lien (alerte informative dans la section hygiène / delta).
- Hors périmètre : `merge dev -> main`, tag SemVer, modification directe de `gravity-studio`.

## Périmètre
- **Inclus :**
  - `plugin/templates/` (`TPL-02`, `TPL-03`, `TPL-04`, `TPL-07`, `TPL-08`) :
    - `handoff-template.md` (`< 1 400 o`) : fence ```bash (note `python3`/`python`), invariants systématiques (0 `commit`/`push`/`tag` cible, sync docs/templates/CHANGELOG/liens, tests isolés `TemporaryDirectory`), contrat retour (`file_refs <= 20`, 0 sous-dispatch si `depth >= 1`).
    - `spec-template.md` (`< 1 300 o`) : `Statut` (`draft | validated | done | backlog | superseded`), puces §5 (impacts docs/templates/validateurs + budgets/non-régression), placeholder §6 homogène (`../handoffs/YYYY-MM-DD-<projet>-<slug>.md`).
    - `AGENTS.md` (`<= 2 500 o`) : préciser `/gravity-architect sync --commit` à la ligne 20.
    - `audit-code-template.md` : colonne `Installé local` en §1, seuils monolithes `> 800 L WARN / > 1 500 L FAIL` en §2, dérive templates/docs/liens en §3, absence chemins machine en §4.
    - `project-card-template.md` : ligne `Installé local` dans `project-meta`, 3 puces structurées en §3 Invariants (Git, Qualité/docs, Vérifications).
    - `ECOSYSTEM.md` + `plugin/core/renderers.py` : harmoniser le libellé `Espace de conception` et l'inclusion du lien `audits/code/README.md` si pertinent, sans casser les tests `renderers` existants.
  - `plugin/scripts/validate.py` (`INT-01`, `INT-03`, `INT-06`) :
    - Ajouter `"transition-mcp"` à l'enum `ui.mode`.
    - Étendre le contrôle UTF-8 sans BOM + LF aux `10` `REQUIRED_TEMPLATES` et à tous `.py` / `.json` du plugin.
    - Valider SemVer strict (`^\d+\.\d+\.\d+$`), types de `displayName`/`author`/`homepage`/`repository`, et `3` `suggestedPrompts <= 100` caractères au format `/cmd — résumé` en erreur.
  - `plugin/core/delta.py` / `plugin/scripts/sync_tracking.py` (`INT-07`) :
    - Détecter le drift entre `plugin/templates/{spec,handoff,audit-code,project-card}-template.md` et les `_TEMPLATE.md` présents dans l'atelier, ainsi que les liens Markdown relatifs cassés ou URL `file:` dans les fichiers Hot et `audits/*/README.md` (en excluant les templates eux-mêmes et `archives/`/`specs/archive/`/`handoffs/archive/`).
  - `CHANGELOG.md` & `README.md` (`DOC-08`) : fusionner les entrées contradictoires `[Unreleased]` (`never automatic git push` vs clôture auto `dev`) ; corriger `v0.5.0` -> `v0.5.1` et le classement `plugin/core/` dans `README.md`.
- **Exclu :** tout `commit`/`push`/`tag`, écriture hors `../gravity-architect`.

## Fichiers probables
- `plugin/templates/{handoff-template,spec-template,audit-code-template,project-card-template,AGENTS,ECOSYSTEM}.md`
- `plugin/core/renderers.py`, `plugin/core/delta.py`, `plugin/scripts/sync_tracking.py`
- `plugin/scripts/validate.py`
- `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/test_*.py`

## Invariants à respecter
- **Branche `dev` uniquement** (0 `commit`, 0 `git push`, 0 `tag` autonome).
- KISS/YAGNI/DRY/SOLID/CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro `shell=True`, zéro fuite chemin/projet tiers dans `plugin/`, aucun atelier suivi Git, `plugin/core/` <= 650 L par module.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/templates/` alignés avec les modèles renforcés et couverts par tests `TemporaryDirectory`
- [ ] `validate.py --strict` couvre `ui.mode`, SemVer, `suggestedPrompts <= 100 c`, BOM/LF complet
- [ ] `sync_tracking.py` signale drift templates et liens cassés/URL `file:` Hot + `audits/*/README.md`
- [ ] `README.md`, `plugin/README.md`, `CHANGELOG.md` (`[Unreleased]`) et liens relatifs synchronisés
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir : fichiers modifiés, résultats exacts des vérifications, entrée `CHANGELOG.md` proposée et `file_refs` relatifs (`<= 20`, 0 sous-dispatch si `depth >= 1`).
