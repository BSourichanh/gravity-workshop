# Handoff — `gravity` : Note 6, rules <= 520 o & D4

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-optimisation-tokens-metrics-workflow.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
[`plugin/skills/gravity/SKILL.md`](plugin/skills/gravity/SKILL.md) (`2 001 o`) prescrit encore `init_env.py --json` (`~6,5 Ko` de sortie) pour `/gravity`, `/gravity init` et `/gravity doctor` (Note 6 ventilée). De plus, [`plugin/rules/AGENTS.md`](plugin/rules/AGENTS.md) pèse `963 o` (`> 600 o` cible éditoriale D4) et [`plugin/scripts/validate.py`](plugin/scripts/validate.py) émet encore `report.info(...)` entre `601` et `1 000 o` en attendant la compaction Phase 3, sans contrôler non plus le plafond `SKILL.md <= 6 000 o`.

L'objectif est d'appliquer la Note 6 dans `SKILL.md`, compacter `plugin/rules/AGENTS.md` à `<= 520 o`, promouvoir `> 600 o` en `report.warn` dans `validate.py`, ajouter le plafond `SKILL.md <= 6 000 o`, et aligner `docs/repo-standard.md`.

## Décisions figées
1. **Note 6 — Sortie texte compacte dans `plugin/skills/gravity/SKILL.md` (`<= 1 800 o`) :**
   - Utiliser la sortie texte compacte par défaut (`python scripts/init_env.py`, `python scripts/init_env.py --status`, `python scripts/init_env.py --check`, ~900 o) pour `/gravity init`, `/gravity` / `/gravity status`, et `/gravity doctor` (tout en conservant `--migration-plan [--shell auto|powershell|bash]`).
   - Réserver `--status --json` à `/gravity modules` (liste complète des contrats) et aux appels programmatiques/scriptés.
2. **Compaction `plugin/rules/AGENTS.md` (`963 o` → `<= 520 o`) :**
   - Prose française claire, zéro frontmatter YAML, UTF-8 sans BOM, LF, conservant tous les invariants : distinction `gravity` (`/gravity`) vs `gravity-workflow` (`/gravity-workflow`, `/caveman`), exécution non-interactive `scripts/init_env.py` (`--status`, `--check`, `--migration-plan`, `--json`), stockage 100 % `$GRAVITY_HOME` (0 fichier dans le workspace cible), détection legacy en lecture seule stricte.
3. **Standard & validateur D4 (`docs/repo-standard.md` + `plugin/scripts/validate.py`) :**
   - `docs/repo-standard.md` (§1 & §4) : documenter le plafond **`<= 6 000 octets UTF-8`** pour tout `SKILL.md` routeur (UTF-8 sans BOM, LF), et confirmer `plugin/rules/AGENTS.md <= 600 o` (avertissement bloquant sous `--strict`) / strict `<= 1 000 o` (erreur).
   - `plugin/scripts/validate.py` :
     - Dans `_validate_rules()` : promouvoir `600 < len(raw_bytes) <= 1 000` de `report.info(...)` à **`report.warn(...)`** (échoue en `--strict`, `> 1 000` reste `report.error`).
     - Dans `_validate_skills()` : vérifier que `SKILL.md` est `<= 6 000` octets UTF-8, sans BOM UTF-8 ni CRLF (`report.error` sinon).
4. **Tests & documentation :**
   - **Piège à adapter dans `tests/test_validate.py` :** les lignes 87–95 assertaient `report_mid.ok(strict=True) == True` et `report_mid.infos` pour `rules/AGENTS.md` entre `601` et `1 000 o` -> mettre à jour pour vérifier `report_mid.ok(strict=False) == True`, `report_mid.ok(strict=True) == False`, et `"600"` dans `report_mid.warnings` ; ajouter un test pour `SKILL.md > 6 000 o` rejeté.
   - Mettre à jour `README.md`, `plugin/README.md` (si nécessaire) et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `plugin/skills/gravity/SKILL.md`, `plugin/rules/AGENTS.md`, `docs/repo-standard.md`, `plugin/scripts/validate.py`, `tests/test_validate.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`.
- **Exclu :** montée de version `plugin/plugin.json`, `plugin/scripts/init_env.py`, `scripts/ecosystem_install.py`, `AGENTS.md` racine (déjà `1 555 o`).

## Fichiers probables
- `plugin/skills/gravity/SKILL.md` — *sortie texte compacte Note 6 (`<= 1 800 o`)*
- `plugin/rules/AGENTS.md` — *compaction `<= 520 o`*
- `docs/repo-standard.md` — *budget `SKILL.md <= 6 000 o` & `rules/AGENTS.md <= 600 o` warn*
- `plugin/scripts/validate.py` — *promotion `report.warn` (`> 600 o`) et contrôle `SKILL.md <= 6 000 o` + BOM/LF*
- `tests/test_validate.py`, `README.md`, `CHANGELOG.md`

## Invariants à respecter
- Branche `dev` obligatoire, jamais de commit/push direct sur `main`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Tout état sous `$GRAVITY_HOME` (`~/.gemini/gravity/`), zéro écriture dans les workspaces cibles, legacy en lecture seule stricte.
- Documentation (`README.md`, `plugin/README.md`, `docs/`, `CHANGELOG.md`) synchronisée dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/rules/AGENTS.md <= 520 o` et `plugin/skills/gravity/SKILL.md <= 1 800 o` (Note 6), UTF-8 sans BOM + LF.
- [ ] `plugin/scripts/validate.py --strict` avertit/échoue sur `rules/AGENTS.md > 600 o` et rejette `SKILL.md > 6 000 o`, tout en passant à `0` erreur et `0` avertissement sur le plugin courant.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas committer/pousser/taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) :** fichiers modifiés, état Git sur `dev`, résultats exacts des 3 vérifications obligatoires et entrée `CHANGELOG.md` proposée.
