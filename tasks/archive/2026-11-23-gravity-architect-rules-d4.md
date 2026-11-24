# Handoff — `gravity-architect` : Compaction rules/SKILL & D4

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-optimisation-tokens-metrics-workflow.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Après la Phase 2, [`plugin/rules/AGENTS.md`](plugin/rules/AGENTS.md) pèse `889 o` (encore au-dessus de la cible éditoriale `<= 600 o`), [`plugin/skills/gravity-architect/SKILL.md`](plugin/skills/gravity-architect/SKILL.md) pèse `6 162 o` (au-dessus du plafond D4 `<= 6 000 o`), et [`plugin/scripts/validate.py`](plugin/scripts/validate.py) émet encore `report.info(...)` entre `601` et `1 000 o`.

L'objectif est de compacter `plugin/rules/AGENTS.md` à `<= 520 o`, d'alléger `SKILL.md` sous `<= 5 800 o` sans perte d'instruction, et d'activer dans `validate.py` l'avertissement bloquant sous `--strict` (`> 600 o`) ainsi que le plafond `SKILL.md <= 6 000 o`.

## Décisions figées
1. **Compaction `plugin/rules/AGENTS.md` (`889 o` → `<= 520 o`) :**
   - Prose française claire, zéro frontmatter YAML, UTF-8 sans BOM, LF, conservant tous les invariants : `/gravity-architect [init|add|sync|status|spec|handoff|archive|audit]` (atelier Hot/Cold, `audits/code/` séparé d'`audits/agents/`), posture stricte lecture seule uniquement dans un atelier initialisé (jamais sur projets de code ordinaires), scripts exécutés depuis le plugin installé (`sync_tracking.py`, `init_workspace.py`, `validate.py`), orchestration `init`/`add` via `--discover --json` + `ask_question` (jamais scanner hors CWD sans accord) puis `sync_tracking.py --print-delta` → édition → `--offline --ack-editorial`.
2. **Allègement `plugin/skills/gravity-architect/SKILL.md` (`6 162 o` → `<= 5 800 o`) :**
   - Resserrer ~400 o de formulations redondantes sans perdre aucune sous-commande ni règle (`init`, `add`, `sync`, `status`, `spec`, `handoff`, `archive`, `audit`, `--max-stdout-bytes`, `--max-changelog-lines`, lecture seule hors atelier, protection `<!-- AUTO -->`), en UTF-8 sans BOM et LF.
3. **Validateur D4 (`plugin/scripts/validate.py`) :**
   - Dans `_validate_rules_and_templates()` : promouvoir `600 < len(rules/AGENTS.md) <= 1 000` de `report.info(...)` à **`report.warn(...)`** (échoue en `--strict` ; `> 1 000` reste `report.error`).
   - Dans `_validate_skills()` : contrôler que `skills/gravity-architect/SKILL.md` est `<= 6 000` octets UTF-8, sans BOM UTF-8 ni CRLF (`report.error` sinon).
4. **Tests & documentation :**
   - **Piège à adapter dans `tests/test_init_and_install.py` :** les lignes 489–497 assertaient `ok_rep.ok(strict=True) == True` et `ok_rep.infos` pour `rules/AGENTS.md` entre `601` et `1 000 o` -> mettre à jour pour vérifier `<= 600 o` OK en `--strict`, `601..1 000 o` OK hors `--strict` mais échoue en `--strict` avec `"600"` dans `warnings`, et ajouter un test pour `SKILL.md > 6 000 o` rejeté.
   - Mettre à jour `README.md`, `plugin/README.md` (si pertinent) et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `plugin/rules/AGENTS.md`, `plugin/skills/gravity-architect/SKILL.md`, `plugin/scripts/validate.py`, `tests/test_init_and_install.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`.
- **Exclu :** montée de version `plugin/plugin.json`, `plugin/scripts/init_workspace.py`, `plugin/scripts/sync_tracking.py`, `AGENTS.md` racine (déjà `1 621 o`).

## Fichiers probables
- `plugin/rules/AGENTS.md` — *compaction `<= 520 o`*
- `plugin/skills/gravity-architect/SKILL.md` — *allègement `<= 5 800 o`*
- `plugin/scripts/validate.py` — *promotion `report.warn` (`> 600 o`) et contrôle `SKILL.md <= 6 000 o` + BOM/LF*
- `tests/test_init_and_install.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`

## Invariants à respecter
- Branche `dev` obligatoire, développement/commits/tags réservés au chef d'orchestre.
- 100 % stdlib Python 3.10+ (`plugin/`, `install.py`, `tests/`), UTF-8 sans BOM, LF, zéro `shell=True`.
- Zéro chemin personnel ni projet tiers dans `plugin/` (`plugin.json` limité aux 9 champs officiels).
- Documentation (`README.md`, `plugin/README.md`, `CHANGELOG.md`) synchronisée dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/rules/AGENTS.md <= 520 o` et `plugin/skills/gravity-architect/SKILL.md <= 5 800 o`, UTF-8 sans BOM + LF.
- [ ] `plugin/scripts/validate.py --strict` avertit sur `rules/AGENTS.md > 600 o`, rejette `SKILL.md > 6 000 o` et passe à `0` erreur et `0` avertissement sur le dépôt.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas committer/pousser/taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) :** fichiers modifiés, état Git sur `dev`, résultats exacts des 3 vérifications obligatoires et entrée `CHANGELOG.md` proposée.
