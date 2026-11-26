# Task — `gravity-architect` : Retrait Bridge & alignement workflow natif

- **Vague :** `1`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Retirer toute sonde et référence active à `gravity-bridge` dans `gravity-architect` (`atelier_status.py`, templates, skills et docs) et formaliser le cycle 4 phases 100 % natif (`run_workflow` `wave_runner.py` + `/swarm` hybride, routage risque `quick`/`standard`, règle `/compact` racine `> 250k`).

## Décisions figées
- Décision 1 & 2 : Plus d'envoi Bridge ; exécution Production via `wave_runner.py` (`parallel`) ou `/swarm` natif depuis l'atelier RO (`Builder` en worktree temporaire).
- Décision 4 & 8 : Routage par risque (`standard` sécurité/hooks/AST/core, `quick` docs/UI/CLI simples) et compaction racine dès `> 250k` tokens de contexte.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `atelier_status.py` (suppression `probe_bridge_ro` / `resolve_bridge_db_path`), mise à jour tests associés, `plugin/templates/AGENTS.md`, `SKILL.md`, `references/workflows-and-hygiene.md`, READMEs et `CHANGELOG.md`.
- **Exclu :** modification de `plugin/core/waves.py`, `plugin/core/io_utils.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/scripts/atelier_status.py::collect_atelier_status (~L172-L280)` — retirer `resolve_bridge_db_path (~L29-L46)`, `probe_bridge_ro (~L60-L102)`, le bloc Bridge de `collect_atelier_status`, `_build_suggested_actions (~L125-L169)` et `format_status_markdown (~L283-L343)`.
- `tests/test_hooks_and_status.py` — adapter les tests `atelier_status` sans Bridge ni `bridge.db`.
- `tests/test_init_and_install.py` — aligner les assertions templates/statut sans Bridge.
- `plugin/templates/AGENTS.md` — remplacer mentions Bridge par workflow natif `wave_runner.py` / `/swarm` et règle `/compact > 250k`.
- `plugin/skills/gravity-architect/SKILL.md` — aligner le cycle 4 phases 100 % natif et routage `quick`/`standard` (`<= 6 000` octets).
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` — documenter exécution native (`wave_runner.py`, worktrees, `<= 5` code, `/compact > 250k`), zéro mention Bridge.
- `plugin/README.md` — retirer références actives Bridge.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, manifeste 9 champs + `module.json` v1, zéro fuite privée.
- `SKILL.md <= 6 000 o`, `plugin/templates/AGENTS.md <= 2 500 o`.
- Mettre à jour `README.md` (zéro mention Bridge active) et `CHANGELOG.md` sous `[Unreleased]`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `atelier_status.py` ne sonde plus `bridge.db` et retourne un statut propre sans mention Bridge.
- [ ] Skills, templates et docs reflètent le parcours 100 % natif (`wave_runner.py` / `/swarm`, routage risque, `/compact > 250k`).
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
