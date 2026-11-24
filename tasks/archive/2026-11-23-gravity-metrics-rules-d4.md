# Handoff — `gravity-metrics` : Compaction rules/AGENTS & D4

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-optimisation-tokens-metrics-workflow.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
[`plugin/rules/AGENTS.md`](plugin/rules/AGENTS.md) pèse désormais `1 115 o` (au-dessus du plafond strict D4 `<= 1 000 o`), [`AGENTS.md`](AGENTS.md) racine pèse `2 203 o` avec doublons Git internes, et [`plugin/scripts/validate.py`](plugin/scripts/validate.py) borne encore `rules/AGENTS.md` à `2 048 o` sans contrôler `AGENTS.md` racine ni `SKILL.md`.

L'objectif est de compacter `plugin/rules/AGENTS.md` (`<= 520 o`) et `AGENTS.md` racine (`<= 1 650 o`) sans perdre d'invariant `v0.5.0`, d'appliquer les contrôles D4 dans `validate.py`, et de couvrir par tests unitaires isolés.

## Décisions figées
1. **Compaction `plugin/rules/AGENTS.md` (`1 115 o` → `<= 520 o`) :**
   - Prose française claire, zéro frontmatter YAML, UTF-8 sans BOM, LF, conservant tous les invariants `v0.5.0` :
     - `/gravity-metrics` (lecture seule, 0 écriture), `start`/`stop`/`archive`/`pending` gérés par `PreInvocation` + widget MCP App `open_metrics_dashboard` (aucune commande `/metrics` séparée) ;
     - `SessionStart` (`session_meta.json`) + auto-archivage `/gravity-architect archive <slug>` (bloqué sauf `--force` si job Bridge actif) ;
     - analyse via `$GRAVITY_METRICS_HOME/METRICS.md` (`$GRAVITY_HOME/metrics/METRICS.md`) ou `scripts/cli.py` (`add <UUID>|--latest`, `archive`, `pending`, `list`, `inspect`, `remove`) ;
     - stockage 100 % centralisé sous `$GRAVITY_HOME/metrics/` (zéro fichier dans le workspace cible).
2. **Compaction `AGENTS.md` racine (`2 203 o` → `<= 1 650 o`) :**
   - Conserver strictement les 3 sections canoniques (`## Périmètre & Architecture`, `## Invariants`, `## Vérifications obligatoires`), fusionner les puces Git redondantes sans perdre aucun invariant (`dev`, chef d'orchestre, KISS..CUPID, 100 % stdlib 3.10+, `"python3"` dans `hooks.json`/`mcp_config.json`, `cli.py add` avec UUID/`--latest`, préservation `--gravity-window`, zéro terme interdit, docs synchronisées), UTF-8 sans BOM, LF.
3. **Validateur D4 (`plugin/scripts/validate.py`) :**
   - `rules/AGENTS.md` : abaisser `>= 2 048` à **`report.error`** si `> 1 000 o`, BOM UTF-8, CRLF ou frontmatter YAML, et **`report.warn`** si `600 < len <= 1 000` (échoue en `--strict`).
   - `skills/gravity-metrics/SKILL.md` : contrôler `<= 6 000 o`, UTF-8 sans BOM, LF.
   - `AGENTS.md` racine (`root.name == "plugin"` et `(root.parent / "AGENTS.md").is_file()`) : contrôler `<= 2 500 o`, UTF-8 sans BOM, LF.
4. **Tests & documentation :**
   - Ajouter des tests `unittest` isolés (`tests/test_validate.py`) couvrant `rules/AGENTS.md <= 600` (OK `--strict`), `601..1 000` (`warn`, échoue `--strict`), `> 1 000` (`error`), BOM/CRLF, `SKILL.md > 6 000 o`, et `AGENTS.md` racine `> 2 500 o`.
   - Mettre à jour `README.md`, `plugin/README.md` (si pertinent) et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `plugin/rules/AGENTS.md`, `AGENTS.md`, `plugin/scripts/validate.py`, `tests/test_validate.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`.
- **Exclu :** `plugin/plugin.json` (reste `0.5.0`), `plugin/mcp/server.py`, `plugin/hooks.json`, `plugin/metrics/*`, `install.py`.

## Fichiers probables
- `plugin/rules/AGENTS.md` — *compaction `<= 520 o`*
- `AGENTS.md` — *compaction `<= 1 650 o`*
- `plugin/scripts/validate.py` — *contrôles D4 (`rules` `600`/`1000`, `SKILL <= 6000`, `AGENTS.md` racine `<= 2500`, BOM/LF)*
- `tests/test_validate.py` — *suite unitaire validateur*
- `README.md`, `plugin/README.md`, `CHANGELOG.md`

## Invariants à respecter
- Branche `dev` obligatoire, chef d'orchestre uniquement pour commit/push/tags `vX.Y.Z`.
- KISS..CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Zéro commande `/metrics` séparée ; conserver `"python3"` dans `hooks.json`/`mcp_config.json`, préserver `--gravity-window` et `cli.py add` avec UUID/`--latest`.
- Documentation (`README.md`, `plugin/README.md`, `CHANGELOG.md`) synchronisée dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/rules/AGENTS.md <= 520 o` et `AGENTS.md` racine `<= 1 650 o` en UTF-8 sans BOM + LF.
- [ ] `plugin/scripts/validate.py --strict` applique D4 (`600` warn / `1 000` error, `SKILL <= 6 000`, `AGENTS <= 2 500`) et passe avec 0 erreur ni avertissement.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas committer/pousser/taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) :** fichiers créés/modifiés, état Git sur `dev`, résultats exacts des 3 vérifications obligatoires et entrée `CHANGELOG.md` proposée.
