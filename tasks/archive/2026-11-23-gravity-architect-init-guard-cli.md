# Handoff — `gravity-architect` : Garde-fou init, principes & CLI

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-notes-export-init-agents-principes.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
L'initialisation d'atelier dans [`plugin/scripts/init_workspace.py`](../plugin/scripts/init_workspace.py) accepte actuellement `--workspace .` sans bloquer un dépôt produit (`.git` + manifeste code/plugin), mute 3 listes dans `_deploy_file()`, et n'expose pas explicitement KISS/YAGNI/DRY/SOLID/CUPID dans [`plugin/templates/AGENTS.md`](../plugin/templates/AGENTS.md). Côté ergonomies et sobriété : [`plugin/rules/AGENTS.md`](../plugin/rules/AGENTS.md) pèse **`1 124 o`** (au-dessus du nouveau plafond strict D4 `<= 1 000 o`), [`plugin/scripts/validate.py`](../plugin/scripts/validate.py) n'applique pas encore D4 ni `AGENTS.md <= 2 500 o` à la racine, et [`plugin/scripts/sync_tracking.py`](../plugin/scripts/sync_tracking.py) manque encore du repli `default_architect_home()` (Note 2) et du seuil anti-troncature `--print-delta` + `--max-changelog-lines` (Note 7).

L'objectif est de sécuriser `init_workspace.py`, injecter KISS..CUPID en 1 ligne dans le template `AGENTS.md`, implémenter les Notes 2 et 7 dans `sync_tracking.py`, mettre en conformité `validate.py` et `plugin/rules/AGENTS.md` (`<= 950 o`), et compacter `AGENTS.md` racine (`<= 1 650 o`).

## Décisions figées
1. **Garde-fou dépôt produit (`plugin/scripts/init_workspace.py`) :**
   - Refuser (code retour non nul + message explicite sur `stderr`, ou sortie JSON propre si `--json`), sauf si `--force` est passé, d'initialiser un nouvel atelier dans un répertoire identifié comme dépôt produit (`.git` présent ET au moins un manifeste code/plugin tel que `plugin/plugin.json`, `pyproject.toml`, `package.json`, `Cargo.toml`, `go.mod`, `pom.xml`, `setup.py`, SANS `projects.json` existant).
   - Préserver l'idempotence lorsqu'un atelier existe déjà (`projects.json` présent) ainsi que l'initialisation dans un dossier vide ou dossier parent d'atelier.
2. **Simplification `_deploy_file()` (`plugin/scripts/init_workspace.py`) :**
   - Faire retourner un statut littéral (`"created" | "updated" | "skipped"`) par `_deploy_file(...)` au lieu de muter 3 listes (`created`, `updated`, `skipped`) passées en paramètres, et adapter les appelants.
   - *(Exclu de ce lot per décision D5 : le découpage SRP des 889 L d'`init_workspace.py` vers `plugin/core/discovery.py` est planifié en Phase 6.)*
3. **Template `plugin/templates/AGENTS.md` :**
   - Remplacer l'invariant 1 par :
     `1. **Challenger (KISS, YAGNI, DRY, SOLID, CUPID) :** questionner le besoin réel, éviter sur-ingénierie et duplication, exposer angles morts et compromis (complexité vs ROI).`
     *(~1 595 o `<= 2 500 o`, UTF-8 sans BOM, LF).*
4. **Ergonomie CLI `plugin/scripts/sync_tracking.py` (Notes 2 & 7) :**
   - **Note 2 — Repli `default_architect_home()` dans `resolve_workspace_root(...)` :** ajouter le paramètre optionnel `home_dir: Path | None = None`. Après `--config` > `--workspace` > `$GRAVITY_ARCHITECT_WORKSPACE` > `cwd/projects.json` > sous-dossier atelier unique dans `cwd`, vérifier `(default_architect_home(env=env_map, home_dir=home_dir) / "projects.json").is_file()` et s'y replier avant de lever `FileNotFoundError`. Garantir l'isolation des tests existants face au `$HOME` réel.
   - **Note 7 — Seuil anti-troncature `stdout` & `--max-changelog-lines` :**
     - Ajouter `--max-stdout-bytes` (int, défaut `8192`, `0` = illimité). Quand `--print-delta` dépasse ce seuil (`len(delta_md.encode("utf-8")) > max_stdout_bytes > 0`), imprimer un résumé compact garanti sous le seuil contenant obligatoirement l'en-tête avec le statut exact (`EDITORIAL_UPDATE_REQUIRED` ou `NO_EDITORIAL_CHANGES` — attendu par `validate.py`), `Cibles éditoriales LLM`, les statistiques synthétiques et le chemin `tracking/snapshots/delta.md` complet écrit sur disque.
     - Ajouter `--max-changelog-lines` (int, défaut `45`) propagé jusqu'à `extract_latest_changelog_section(text, max_lines=...)`.
5. **Validateur D4 & compaction `plugin/rules/AGENTS.md` :**
   - Dans `plugin/scripts/validate.py` : abaisser le seuil bloquant (`report.error`) de `plugin/rules/AGENTS.md` de `>= 2 048 o` à **`> 1 000 o`** (UTF-8 sans BOM, LF, zéro frontmatter). Entre `601` et `1 000 o`, émettre une note `report.info(...)` mentionnant la cible `<= 600 o` (ne pas émettre `report.warn` ici afin que `--strict` reste au vert jusqu'à la Phase 3).
   - Compacter `plugin/rules/AGENTS.md` de `1 124 o` à **`<= 950 o`** (UTF-8 sans BOM, LF, zéro frontmatter) sans perdre aucune directive essentielle (`/gravity-architect [...]`, `audit`, posture locale, exécution depuis le plugin installé, orchestration `init_workspace.py --discover --json` + `ask_question` + `sync_tracking.py`).
   - Contrôler `AGENTS.md` racine (`<= 2 500 o`, no-BOM, LF) lorsque `root.name == "plugin"` et `(root.parent / "AGENTS.md").is_file()`, ainsi que BOM/LF sur `plugin/templates/AGENTS.md`.
6. **Compaction `gravity-architect/AGENTS.md` & hygiène LF :**
   - Fusionner les doublons internes (`Branche dev` + `Git & versioning`) pour ramener `AGENTS.md` de `1 980 o` à `<= 1 650 o` (3 sections canoniques intactes, zéro perte d'invariant).
   - Normaliser en **LF** (`\n`) les fichiers Python édités (`init_workspace.py` et `sync_tracking.py` contiennent actuellement du CRLF sur disque).

## Périmètre
- **Inclus :** `plugin/scripts/init_workspace.py`, `plugin/scripts/sync_tracking.py`, `plugin/scripts/validate.py`, `plugin/templates/AGENTS.md`, `plugin/rules/AGENTS.md`, `AGENTS.md`, `tests/test_init_and_install.py`, `tests/test_sync_tracking.py`, `README.md`, `plugin/README.md`, `plugin/skills/gravity-architect/SKILL.md` (si options CLI listées), `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** découpage SRP de `init_workspace.py` vers `plugin/core/` (Phase 6), montée de version `plugin/plugin.json`, compaction `<= 600 o` finale (Phase 3), toute fuite de chemin personnel ou nom de projet privé dans `plugin/`.

## Fichiers probables
- `plugin/scripts/init_workspace.py` — *garde-fou dépôt produit, `_deploy_file()` retournant le statut, normalisation LF*
- `plugin/scripts/sync_tracking.py` — *Note 2 (`home_dir` / repli `default_architect_home()`), Note 7 (`--max-stdout-bytes`, `--max-changelog-lines`), normalisation LF*
- `plugin/scripts/validate.py` — *seuil D4 `plugin/rules/AGENTS.md <= 1 000 o` (+ `report.info` `> 600 o`), contrôle `AGENTS.md` racine <= `2 500 o`, BOM/LF*
- `plugin/templates/AGENTS.md` & `plugin/rules/AGENTS.md` — *invariant KISS..CUPID & compaction `<= 950 o`*
- `AGENTS.md` — *compaction `<= 1 650 o`*
- `tests/test_init_and_install.py` & `tests/test_sync_tracking.py` — *couverture complète isolée*
- `README.md`, `plugin/README.md`, `CHANGELOG.md` — *documentation & entrée `[Unreleased]`*

## Invariants à respecter
- Branche `dev` obligatoire, développement/commits/tags réservés au chef d'orchestre.
- 100 % bibliothèque standard Python 3.10+ (`plugin/`, `install.py`, `tests/`), UTF-8 sans BOM, fins de ligne LF, zéro `shell=True`.
- Zéro chemin personnel ni nom de projet tiers dans `plugin/` ; `plugin.json` limité aux 9 champs officiels.
- Documentation (`README.md`, `plugin/README.md`, `CHANGELOG.md`) synchronisée dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `init_workspace.py --workspace .` dans un dépôt produit échoue sans `--force` et réussit avec `--force` ou si `projects.json` existe déjà.
- [ ] `sync_tracking.py` résout `default_architect_home()` en dernier repli (Note 2) et tronque proprement `--print-delta` > `--max-stdout-bytes` en conservant statut + cibles éditoriales + chemin `delta.md` (Note 7).
- [ ] `plugin/rules/AGENTS.md <= 950 o` et `AGENTS.md` racine `<= 1 650 o`, validés en UTF-8 sans BOM + LF.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas pousser, ne pas taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (conversation `depth=1`, zéro sous-dispatch) :** fournir la liste des fichiers modifiés, l'état Git sur `dev`, la sortie résumée exacte des 3 vérifications obligatoires et l'entrée `CHANGELOG.md` proposée.
