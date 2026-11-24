# Handoff — `gravity-workflow` : Init DRY & principes KISS..CUPID

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-notes-export-init-agents-principes.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Le script [`plugin/scripts/init_workspace.py`](../plugin/scripts/init_workspace.py) (`14 821 o`, 342 L post `v0.3.0`) duplique verbatim 12 des 13 fichiers de [`workspace-template/`](../workspace-template/) en constantes Python, duplique `PROGRESS_*` et `LIVE_STATE_*`, déploie inconditionnellement des règles Python/API (`02-python-stdlib.md`, `03-api-architecture.md`) dans tout projet `--mode full`, écrit sans `newline="\n"`, et n'injecte pas les principes **KISS, YAGNI, DRY, SOLID, CUPID**. Parallèlement, [`plugin/agents/planner.md`](../plugin/agents/planner.md) code en dur `100 % stdlib Python 3` et [`plugin/agents/reviewer.md`](../plugin/agents/reviewer.md) ne contrôle pas encore ces principes ni les duplications de source de vérité, tandis que `validate.py` ne borne pas `AGENTS.md <= 2 500 o`.

L'objectif est d'aligner l'initialisation, les templates, les agents lecture seule, le validateur et `AGENTS.md` racine sur KISS/YAGNI/DRY/SOLID/CUPID avec une empreinte `always_on` minimale.

## Décisions figées
1. **Source de vérité unique `plugin/templates/` (DRY) :**
   - Créer `plugin/templates/` comme source unique consommée par `plugin/scripts/init_workspace.py` pour les fichiers statiques :
     - `plugin/templates/AGENTS.md` (ajout du point `7. **Ingénierie & sobriété :** appliquer **KISS, YAGNI, DRY, SOLID, CUPID** (critères détaillés chargés à la demande via `.agents/rules/06-engineering-principles.md` en conception, refactor ou revue).` — `~1 556 o <= 2 500 o`) ;
     - `plugin/templates/.agents/mcp_config.json` ;
     - `plugin/templates/.agents/rules/01-safety-boundaries.md.tmpl` *(déployé en `.agents/rules/01-safety-boundaries.md` ; suffixe `.tmpl` pour respecter `safety_policy.py` sans toucher au garde-fou)* ;
     - `plugin/templates/.agents/rules/02-python-stdlib.md` *(opt-in stack)* ;
     - `plugin/templates/.agents/rules/03-api-architecture.md` *(opt-in stack)* ;
     - `plugin/templates/.agents/rules/04-release-checklist.md` ;
     - `plugin/templates/.agents/rules/05-git-versioning.md` ;
     - `plugin/templates/.agents/rules/06-engineering-principles.md` *(NOUVEAU, `trigger: model_decision`, 0 token `always_on`, ~750 o, langage-agnostique)* ;
     - `plugin/templates/.agents/gravity-workflow/.gitignore` ;
     - `plugin/templates/.agents/gravity-workflow/BACKLOG.md` ;
     - `plugin/templates/.agents/gravity-workflow/profile.json` *(schéma v2 `v0.3.0` inchangé : `schema_version: 2`, `mode: "evo"`, `current_level: "standard"`, `suggested_profile`, `allow_pro`, `model_overrides`, `signals`)*.
   - Ne pas dupliquer `evals/cases.json` dans `plugin/templates/` (continuer la copie depuis `PLUGIN_ROOT / "evals/cases.json"`).
   - Contenu exact cible de `06-engineering-principles.md` :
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
2. **Refactoring `plugin/scripts/init_workspace.py` :**
   - Supprimer les constantes de contenu dupliquées (`AGENTS_MD`, `MCP_CONFIG_JSON`, `RULE_01_*`..`RULE_05_*`, `PROGRESS_*`, `BACKLOG_MD`, `LIVE_STATE_*`, `PROFILE_JSON`, `GRAVITY_GITIGNORE`) et lire les templates statiques depuis `PLUGIN_ROOT / "templates"`.
   - Remplacer les 2 paires dupliquées `PROGRESS_*` / `LIVE_STATE_*` par deux fonctions pures paramétrées par `mode` : `_render_progress_md(mode: str) -> str` et `_render_live_state_json(mode: str) -> str` (préservant strictement tous les champs `v0.3.0` de `live_state.json`).
   - Ajouter un helper `_write_utf8_lf(dest: Path, content: str) -> None` (`encoding="utf-8", newline="\n"`, normalisation `\r\n` -> `\n`) utilisé pour toute écriture (y compris `ensure_git_versioning_rule` et le déploiement de templates).
   - Déployer `.agents/rules/06-engineering-principles.md` en `--mode quickstart` ET `--mode full`.
   - **Opt-in stacks (YAGNI) :** retirer le déploiement par défaut de `02-python-stdlib.md` et `03-api-architecture.md` en `--mode full` ; ajouter l'option CLI répétable `--with-stack` (`choices=("python", "api")`, `action="append"`, `default=[]`) et le paramètre optionnel `stacks: Sequence[str] = ()` dans `init_workspace(...)` pour les déployer sur demande explicite.
3. **Parité `workspace-template/` :** mettre à jour `workspace-template/AGENTS.md`, ajouter `workspace-template/.agents/rules/06-engineering-principles.md`, et synchroniser octet pour octet avec `plugin/templates/` (ainsi que `PROGRESS.md` / `live_state.json` générés en mode `full`), tout en vérifiant si `workspace-template/.agents/rules/` doit retirer `02-python-stdlib.md`/`03-api-architecture.md` ou garder la cohérence attendue par `workspace_validator.py`.
4. **Mise à jour `plugin/agents/planner.md` & `plugin/agents/reviewer.md` :**
   - `planner.md` : remplacer `100 % stdlib Python 3` codé en dur par les invariants déclarés dans `AGENTS.md` et les règles actives du projet cible, et vérifier KISS/YAGNI/DRY avant de planifier tout nouveau fichier ou abstraction. Conserver strictement les outils lecture seule (`read_file`, `grep_search`, `find_by_name`, `list_dir`, `send_message`).
   - `reviewer.md` : sous *Protocole d'audit obligatoire* / *Grille de sévérité*, préciser que `MAJOR` couvre également toute duplication avérée de source de vérité ou violation manifeste d'un invariant KISS/YAGNI/DRY/SOLID/CUPID prouvée sur le diff (avec triplet *Preuve ou Silence* obligatoire), et `NIT` les simplifications optionnelles. Conserver strictement les outils lecture seule et la règle de verdict.
5. **Garde-fous `validate.py` :**
   - `workspace_validator.py` (`_validate_rules_and_charter`) : contrôler `ws / "AGENTS.md"` (`<= 2 500` octets UTF-8, sans BOM UTF-8, sans CRLF).
   - `plugin_validator.py` : contrôler les templates requis dans `plugin/templates/` (UTF-8 sans BOM, LF), contrôler `AGENTS.md` racine du dépôt (`<= 2 500 o`, sans BOM, sans CRLF) lorsque `root.name == "plugin"` et `(root.parent / "AGENTS.md").is_file()`, et contrôler l'absence de dérive entre `plugin/templates/` et `workspace-template/` lorsqu'il est présent.
6. **Compaction `gravity-workflow/AGENTS.md` :** fusionner les doublons internes (ex. `Branche dev obligatoire` répété dans `Conventions Git & versioning`) pour ramener de `2 261 o` à `<= 1 650 o` (UTF-8 sans BOM, LF, 3 sections canoniques intactes, zéro perte d'invariant).

## Périmètre
- **Inclus :** `plugin/templates/`, `plugin/scripts/init_workspace.py`, `install.py` (`_load_canonical_templates()` uniquement), `tests/test_uninstall.py` (si ajustement requis), `workspace-template/`, `plugin/agents/{planner,reviewer}.md`, `plugin/scripts/validators/{workspace_validator,plugin_validator}.py`, `plugin/scripts/test_unit.py`, `AGENTS.md`, `docs/`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** montée de version `plugin/plugin.json` (lot non-release sur `dev`), `uninstall.py`, `hooks.json`, `plugin/hooks/safety_policy.py`, `sidecar.json`, suppression de `FORBIDDEN_READONLY_TOOLS`, création de `plugin/rules/AGENTS.md` (exception volontaire de `gravity-workflow`).

## Fichiers probables
- `plugin/templates/**` — *source de vérité unique des templates d'init (dont `01-safety-boundaries.md.tmpl`)*
- `plugin/scripts/init_workspace.py` — *suppression constantes dupliquées, `_write_utf8_lf`, fonctions pures `PROGRESS`/`live_state`, `--with-stack`, mapping `.tmpl -> .md`*
- `install.py` & `tests/test_uninstall.py` — *alignement `_load_canonical_templates()` sur `plugin/templates/` (`.tmpl -> .md`, ajout `06-engineering-principles.md`)*
- `workspace-template/AGENTS.md` & `.agents/rules/06-engineering-principles.md` — *alignement avec `plugin/templates/`*
- `plugin/agents/planner.md` & `plugin/agents/reviewer.md` — *généricité invariants projet & grille KISS..CUPID*
- `plugin/scripts/validators/workspace_validator.py` & `plugin_validator.py` — *contrôles `AGENTS.md <= 2 500 o`, no-BOM, LF, parité templates*
- `plugin/scripts/test_unit.py` — *mise à jour assertions (`init_workspace.AGENTS_MD`/`RULE_*` supprimés) + nouveaux tests*
- `AGENTS.md`, `docs/README.md` (ou guide init), `CHANGELOG.md` — *compaction <= 1 650 o et documentation synchronisée*

## Invariants à respecter
- Branche `dev` obligatoire (jamais sur `main`), aucun commit/push/tag par sous-agents ou workers `swarm`.
- 100 % stdlib Python 3 (`plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/`), encodage UTF-8 sans BOM et fins de ligne LF.
- Conserver `hooks.json` et `sidecar.json` portables (`"python3"`), préserver `gravity` Core, zéro jargon `Module XX` dans `plugin/skills/` et `docs/`.
- Documentation vivante (`docs/` + `CHANGELOG.md`) mise à jour dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/scripts/init_workspace.py` ne contient plus de templates statiques dupliqués et écrit strictement en UTF-8 sans BOM + LF.
- [ ] `--mode quickstart` et `--mode full` déploient `.agents/rules/06-engineering-principles.md` (`trigger: model_decision`) ; `02-python-stdlib.md` et `03-api-architecture.md` ne sont déployés qu'avec `--with-stack`.
- [ ] `AGENTS.md` racine <= `1 650 o` et `plugin/templates/AGENTS.md` <= `2 500 o`, validés automatiquement (taille, BOM, LF).
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas pousser, ne pas taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (conversation `depth=1`, zéro sous-dispatch) :** fournir la liste des fichiers créés/modifiés, l'état Git sur `dev`, la sortie résumée exacte des 5 vérifications obligatoires et l'entrée `CHANGELOG.md` proposée.
