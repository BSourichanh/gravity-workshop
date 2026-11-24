# Handoff — `gravity` : Standard AGENTS.md & validate.py

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-notes-export-init-agents-principes.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
[`docs/repo-standard.md`](../docs/repo-standard.md) fixe actuellement `AGENTS.md` racine à `<= 2 500 octets` (sans contrôle dans [`plugin/scripts/validate.py`](../plugin/scripts/validate.py)) et `plugin/rules/AGENTS.md` à `< 2 048 octets`, tout en omettant l'exception de `gravity-workflow/plugin/rules/`. Par ailleurs, [`AGENTS.md`](../AGENTS.md) racine (`2 084 o`) duplique deux puces Git (`Branche dev` + `Git & versioning`).

L'objectif est d'inscrire le double seuil harmonisé D4 dans le standard (`<= 2 500 o` racine ; `<= 600 o` cible éditoriale / `<= 1 000 o` plafond strict bloquant pour `plugin/rules/AGENTS.md`), d'outiller ces contrôles dans `plugin/scripts/validate.py`, de documenter l'exception SRP de `gravity-workflow`, et de compacter `gravity/AGENTS.md` (`<= 1 650 o`) tout en maintenant `init_env.py` strictement sans écriture dans les workspaces cibles.

## Décisions figées
1. **SRP strict `plugin/scripts/init_env.py` :** `/gravity init` ne doit JAMAIS créer ni modifier de fichier `AGENTS.md` dans les workspaces utilisateur cibles (aucun changement fonctionnel sur `init_env.py`).
2. **Mise à jour [`docs/repo-standard.md`](../docs/repo-standard.md) (§1 & §4) :**
   - Remplacer `< 2 048 octets` pour `plugin/rules/AGENTS.md` par la règle D4 harmonisée :
     - **cible éditoriale `<= 600 octets UTF-8`** (note/avertissement au-delà),
     - **plafond strict bloquant `<= 1 000 octets UTF-8`** (UTF-8 sans BOM, LF, zéro frontmatter YAML `---`).
   - Documenter explicitement l'exception volontaire de **`gravity-workflow/plugin/rules/`** (absent afin de ne pas alourdir les sessions hors harnais ; ses règles sont déployées dans `.agents/rules/` du workspace cible).
   - Préciser que `AGENTS.md` racine (`<= 2 500 o`, UTF-8 sans BOM, LF, 3 sections canoniques) est contrôlé par `validate.py`.
3. **Mise à jour [`plugin/scripts/validate.py`](../plugin/scripts/validate.py) :**
   - Dans `_validate_rules(root, report)` :
     - abaisser le plafond bloquant (`report.error`) de `>= 2 048` à **`> 1 000`** octets UTF-8 ;
     - rejeter en `report.error` le BOM UTF-8 (`b"\xef\xbb\xbf"`) et les fins de ligne CRLF (`b"\r\n"`) ;
     - conserver l'interdiction du frontmatter YAML (`---`) ;
     - émettre `report.info(...)` (et NON `report.warn` à ce stade) si `600 < len(raw_bytes) <= 1000`, afin que `gravity/plugin/rules/AGENTS.md` (`963 o` actuellement) passe `--strict` jusqu'à sa compaction dédiée en Phase 3.
   - Ajouter `_validate_repo_agents_md(root, report)` appelé dans `validate_plugin()` lorsque `root.name == "plugin"` et `(root.parent / "AGENTS.md").is_file()` : vérifier `<= 2 500` octets UTF-8, absence de BOM UTF-8 et absence de CRLF.
4. **Compaction [`AGENTS.md`](../AGENTS.md) racine :** fusionner les deux puces Git redondantes (`Branche de développement (dev)` + `Git & versioning`) pour passer de `2 084 o` à **`<= 1 650 o`** (UTF-8 sans BOM, LF, 3 sections canoniques conservées, zéro perte d'invariant).
5. **Tests & documentation :**
   - Mettre à jour [`tests/test_validate.py`](../tests/test_validate.py) : adapter l'assertion L77 (`"2048"` -> `"1000"`), couvrir `rules/AGENTS.md > 1 000 o` (erreur), `rules/AGENTS.md` entre `601` et `1 000 o` (passe `--strict` avec message info), BOM/CRLF rejetés, et `AGENTS.md` racine `> 2 500 o` / BOM / CRLF rejeté dans un dépôt temporaire.
   - Synchroniser `README.md`, `plugin/README.md` (si pertinent) et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `docs/repo-standard.md`, `plugin/scripts/validate.py`, `AGENTS.md`, `tests/test_validate.py`, `README.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** `plugin/rules/AGENTS.md` (`963 o <= 1 000 o`, compaction `<= 600 o` prévue en Phase 3), `plugin/scripts/init_env.py`, `scripts/ecosystem_install.py`, montée de version `plugin/plugin.json`.

## Fichiers probables
- `docs/repo-standard.md` — *seuils D4 et exception `gravity-workflow/plugin/rules/`*
- `plugin/scripts/validate.py` — *contrôles `rules/AGENTS.md <= 1 000 o` (+ info `> 600 o`) et `AGENTS.md` racine <= `2 500 o`, BOM, LF*
- `AGENTS.md` — *compaction `<= 1 650 o` sans perte d'invariants*
- `tests/test_validate.py` — *mise à jour assertion `1000` + tests budgets/BOM/LF*
- `README.md`, `CHANGELOG.md` — *synchronisation documentaire*

## Invariants à respecter
- Branche `dev` obligatoire, jamais de commit/push direct sur `main`.
- 100 % bibliothèque standard Python 3.10+ (`plugin/`, `install.py`, `tests/`), encodage UTF-8 sans BOM et fins de ligne LF.
- Tout état sous `$GRAVITY_HOME` (`~/.gemini/gravity/`), zéro fichier créé dans les workspaces cibles, legacy en lecture seule stricte.
- Documentation (`README.md`, `plugin/README.md`, `docs/`, `CHANGELOG.md`) synchronisée dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `docs/repo-standard.md` documente `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md` cible `<= 600 o` / strict `<= 1 000 o`, et l'exception `gravity-workflow`.
- [ ] `plugin/scripts/validate.py --strict` contrôle `rules/AGENTS.md <= 1 000 o` + `AGENTS.md` racine `<= 2 500 o` (BOM/LF) et passe avec 0 erreur ni avertissement.
- [ ] `gravity/AGENTS.md` <= `1 650 o` en UTF-8 sans BOM + LF.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas pousser, ne pas taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (conversation `depth=1`, zéro sous-dispatch) :** fournir la liste des fichiers modifiés, l'état Git sur `dev`, la sortie résumée exacte des 3 vérifications obligatoires et l'entrée `CHANGELOG.md` proposée.
