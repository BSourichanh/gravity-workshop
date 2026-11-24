# Handoff — `gravity-metrics` : Fix `markdown_view` (`esc`), `DOC-02`/`09` & `validate.py`

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-24-docs-templates-ecosystem-integrity.md`
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
1. Réparer le test en échec sur `dev` (`75/76`) : `test_markdown_view_no_loop_on_gt_entities` dans `tests/test_lifecycle_and_ux_v050.py` échoue avec `ReferenceError: esc is not defined` car le harnais Node définit `escapeHtml` alors que `plugin/mcp/ui/markdown_view.py` appelle `esc(...)`.
2. Corriger la contradiction `P0` `DOC-02` dans `plugin/plugin.json:10` (`suggestedPrompts[0]` décrit encore une capture active alors que `/gravity-metrics` nu est strictement lecture seule depuis `v0.5.0`) ainsi que `DOC-09`.
3. Renforcer `plugin/scripts/validate.py` (`INT-01`, `INT-03`, `INT-04`, `INT-06`).

## Décisions figées
- Garder `esc` comme fonction unique d'échappement HTML côté UI (`app_js.py:89` définit déjà `function esc(val)`) et corriger le harnais de test dans `tests/test_lifecycle_and_ux_v050.py` ; vérifier explicitement dans ce test le non-double-échappement (`&gt;` déjà échappé ou citation `>`) afin d'écarter toute régression visuelle.
- Ne pas toucher à `plugin/metrics/collector.py` (chantier SRP dédié au backlog).

## Périmètre
- **Inclus :**
  - `tests/test_lifecycle_and_ux_v050.py` (+ `plugin/mcp/ui/markdown_view.py` uniquement si un cas limite `&gt;` est avéré) : définir `esc` dans le harnais Node du test `test_markdown_view_no_loop_on_gt_entities` et vérifier que les assertions Node (`blockquote`, `md-callout-warning`, `<h1>`, `<ul>`, `loopCheck`) passent à `100 %`.
  - `plugin/plugin.json:10` (`DOC-02`) : remplacer `suggestedPrompts[0]` par une formulation lecture seule exacte (<= 100 c, ex. `"/gravity-metrics — Ouvrir le dashboard coûts/cache en lecture seule"`).
  - `README.md`, `plugin/README.md`, `plugin/config/module.json:5`, `AGENTS.md:4` (`DOC-09`) :
    - Aligner les occurrences `v0.5.0` -> `v0.5.1`.
    - Retirer les mentions au futur (`"future unified UI host"`, `"future adaptive optimization loops"`, `"futurs signaux"`).
    - Mentionner le hook `SessionStart` (`session_start_metrics.py`, `session_meta.json`) dans `AGENTS.md:4` (en gardant `AGENTS.md <= 2 500 o`).
  - `plugin/scripts/validate.py` (`INT-01`, `INT-03`, `INT-04`, `INT-06`) :
    - Valider `ui.mode` contre `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}`.
    - Passer `suggestedPrompts != 3` de `warn` à `error` et exiger `<= 100` caractères + format `/cmd — résumé`.
    - Étendre le contrôle UTF-8 sans BOM + LF à tous les `.py`, `.md`, `.json` du plugin.
    - Ajouter la détection de fuite de chemins personnels (`/home/<user>/`, `/Users/`, `C:\Users\`, schéma `file:`).
  - `CHANGELOG.md` (`[Unreleased]`) & tests unitaires associés.
- **Exclu :** `plugin/metrics/collector.py`, tout `commit`/`push`/`tag`.

## Fichiers probables
- `tests/test_lifecycle_and_ux_v050.py`
- `plugin/plugin.json`, `plugin/config/module.json`
- `README.md`, `plugin/README.md`, `AGENTS.md`, `CHANGELOG.md`
- `plugin/scripts/validate.py`, `tests/test_validate*.py`

## Invariants à respecter
- **Branche `dev` uniquement** (0 `commit`, 0 `git push`, 0 `tag` autonome).
- KISS/YAGNI/DRY/SOLID/CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF ; jamais `/metrics` ; 0 fichier workspace, 0 `.html` disque ; `"python3"` dans `hooks.json`/`mcp_config.json` ; `cli.py add` exige UUID ou `--latest` ; `--gravity-window` et 0 terme interdit ; `AGENTS.md <= 2 500 o`, `rules/AGENTS.md <= 600 o`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `test_markdown_view_no_loop_on_gt_entities` passe sous Node (`76/76` attendu)
- [ ] `DOC-02` (`suggestedPrompts[0]` lecture seule), `DOC-09`, `CHANGELOG.md` (`[Unreleased]`) et liens relatifs synchronisés
- [ ] `validate.py --strict` vérifie `ui.mode`, `suggestedPrompts` (`error`), BOM/LF complet et chemins machine
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir : fichiers modifiés, résultats exacts des vérifications, entrée `CHANGELOG.md` proposée et `file_refs` relatifs (`<= 20`, 0 sous-dispatch si `depth >= 1`).
