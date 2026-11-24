# Handoff — `gravity` : Alignement docs, durcissement `audit_ecosystem.py` & fix test `ateliers.json`

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-24-docs-templates-ecosystem-integrity.md`
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
1. Réparer le test `test_architect_discovery_precedence_and_code_audit_isolation` en échec sur `dev` (`73/74`) dans `tests/test_dashboard_providers.py` (lit le vrai `~/.gemini/gravity/architect/ateliers.json`).
2. Corriger les dérives documentaires (`DOC-05`, `DOC-06`, `TPL-10`) : mentions `v0.2.0`/`v0.1.0`, `"future UI"`, et `workflow` encore décrit en `transition-sidecar` (passé à `none` en `v0.4.0`).
3. Renforcer `scripts/audit_ecosystem.py` (`INT-01..05`, `INT-08`) sur les contrats `config/module.json`, liens Markdown relatifs, BOM/LF exhaustif, fuites chemins machine, `--check-installed` et cohérence docs/commandes.

## Décisions figées
- Enum officiel `ui.mode` à valider et documenter : `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}`.
- Réutiliser `validate_module_contract()` de `plugin/core/registry.py` dans `scripts/audit_ecosystem.py` (zéro duplication de logique).
- `audit_ecosystem.py` étant déjà à 823 L (`WARN > 800 L`), extraire si besoin les nouveaux contrôles dans un helper dédié sous `scripts/` (ex. `scripts/audit_checks.py`) pour rester sous `800 L`.
- Hors périmètre : `release_check.py`, `merge dev -> main`, tag SemVer.

## Périmètre
- **Inclus :**
  - `tests/test_dashboard_providers.py` : passer `gravity_home=g_home` (sous `TemporaryDirectory`) aux appels `api.get_architect_state(...)` des lignes 874, 893, 899 (et vérifier qu'aucun autre test ne touche `~/.gemini/`).
  - `README.md`, `plugin/README.md`, `AGENTS.md` (<= 2 500 o), `plugin/plugin.json:5`, `plugin/config/module.json:5`, `docs/module-contract.md`, `docs/architecture.md`, `docs/roadmap.md`, `docs/README.md`, `docs/troubleshooting-and-lifecycle.md` (`DOC-05`, `DOC-06`, `TPL-10`) :
    - Aligner les versions (`0.3.0` et table des 5 plugins : `gravity@0.3.0`, `gravity-architect@0.5.1`, `gravity-bridge@0.3.1`, `gravity-metrics@0.5.1`, `gravity-workflow@0.4.0`).
    - Remplacer `"future UI"` par `"hôte UI MCP App unifié"` / `"dashboard MCP App unifié"`.
    - Passer `gravity-workflow` à `ui.mode: "none"` partout (`module-contract.md`, `architecture.md`, `roadmap.md`) et reformuler `troubleshooting-and-lifecycle.md` sur le nettoyage de vestige pré-`v0.4.0`.
    - Compléter `AGENTS.md` (`dashboard/`, `mcp/`, `mcp_config.json`, `scripts/{ecosystem_install,audit_ecosystem}.py`) en gardant `<= 2 500 o`.
  - `scripts/audit_ecosystem.py` (+ helper éventuel + `tests/`) :
    - `INT-01` : valider `plugin/config/module.json` via `registry.validate_module_contract`, croiser `plugin_name == plugin.json["name"]` et contrôler `ui.mode` contre l'enum unifié.
    - `INT-02` : vérifier les liens Markdown relatifs (`README.md`, `plugin/README.md`, `docs/*.md`, `plugin/skills/**/*.md`, hors `templates/`) et rejeter les liens `file:`.
    - `INT-03` : scan UTF-8 sans BOM + LF sur tous `.py`, `.md`, `.json`, `.svg`, `.tmpl` sous `plugin/`, `docs/`, `scripts/`, `install.py`.
    - `INT-04` : détecter les fuites de chemins personnels (`/home/<user>/`, `/Users/`, `C:\Users\`, schéma `file:`, hors fixtures explicites de tests).
    - `INT-05` : ajouter `--check-installed` comparant `repo/plugin` vs `~/.gemini/config/plugins/<mod>` (version + arbre hors `hooks.json`/`mcp_config.json` adaptés OS).
    - `INT-08` : vérifier existence + UTF-8/LF de `README.md` & `plugin/README.md`, et présence de `module.json["commands"]` dans `SKILL.md` & `README.md`.
- **Exclu :** `collector.py` / `store.py`, `release_check.py`, tout `commit`/`push`/`tag`.

## Fichiers probables
- `tests/test_dashboard_providers.py` — *isolation `gravity_home=g_home`*
- `scripts/audit_ecosystem.py` (+ nouveau module helper éventuel sous `scripts/`) — *contrôles `INT-01..05`, `INT-08`*
- `tests/test_ecosystem_tools.py` (ou suite dédiée `tests/`) — *tests unitaires isolés `TemporaryDirectory`*
- `README.md`, `plugin/README.md`, `AGENTS.md`, `plugin/plugin.json`, `plugin/config/module.json`, `docs/*.md`, `CHANGELOG.md` — *alignement `DOC-05`/`DOC-06`/`TPL-10`*

## Invariants à respecter
- **Branche `dev` uniquement** (0 `commit`, 0 `git push`, 0 `tag` autonome).
- KISS/YAGNI/DRY/SOLID/CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, compatibilité `python3` POSIX / `python` Windows, `AGENTS.md <= 2 500 o`, `rules/AGENTS.md <= 600 o`, 0 fichier workspace, legacy RO.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `test_architect_discovery_precedence_and_code_audit_isolation` passe sans dépendre de `~/.gemini/`
- [ ] `DOC-05`, `DOC-06`, `TPL-10` et `INT-01..05`/`INT-08` implémentés et testés (`TemporaryDirectory`)
- [ ] `CHANGELOG.md` (`[Unreleased]`) et liens relatifs synchronisés (sans chemin absolu machine ni URL `file:`)
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir : fichiers modifiés, résultats exacts des 3 commandes de vérification + `audit_ecosystem.py`, entrée `CHANGELOG.md` proposée et `file_refs` relatifs (`<= 20`, 0 sous-dispatch si `depth >= 1`).
