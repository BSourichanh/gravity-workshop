# `gravity-workflow` : unification `install.py` & wrapper `uninstall.py`

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev` *(aucun commit sur `main`, aucun `git push` ni tag)*
- **Spec source :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done` *(livré sur `dev` commit `ee97a20`)*

---

## Contexte & Objectif
Dans `gravity-workflow`, `install.py` (`1 104 L`) inclut déjà un `--uninstall` basique qui renvoie vers un second script `uninstall.py` (`717 L`, `27 687 o`) portant les options avancées de nettoyage (`--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all`).

L'objectif est d'unifier tout le cycle installation/désinstallation/nettoyage dans `install.py` (ou un module interne local si pertinent pour éviter de gonfler `install.py` inutilement) et de réduire `uninstall.py` à un fin wrapper déprécié (`<= 50 L`) sans aucune régression CLI.

---

## Décisions figées

1. **Migration complète des options de `uninstall.py` dans `install.py` :**
   - Supporter dans `install.py` : `--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all` (en complément des 11 drapeaux du contrat commun déjà présents).
   - Préserver les gardes existantes : `--uninstall` / `--workspace-only` incompatible avec `--init-workspace` (code `2`), `--scope workspace` exigeant `--workspace`, et préservation absolue du plugin Core `gravity` (`is_core_gravity_plugin_dir`).
   - Conserver le mode `--check` en lecture seule pour l'inspection de désinstallation/nettoyage (`--uninstall --check` / `--workspace-only --check`).
2. **Wrapper mince déprécié `uninstall.py` (`<= 50 L`) :**
   - Réduire `uninstall.py` (`717 L` → `<= 50 L`) à un fin point d'entrée qui :
     1. Affiche sur `stderr` : `[DEPRECATED] Use 'python install.py --uninstall ...' instead of uninstall.py.`
     2. Injecte `--uninstall` en tête d'`argv` si ni `--uninstall` ni `--workspace-only` n'est présent (en préservant `--check` / `--dry-run` et tous les autres drapeaux).
     3. Appelle `install.main(argv)` et retourne exactement son code de sortie.
3. **Tests unitaires isolés (`tests/test_install.py` & `tests/test_uninstall.py`) :**
   - Vérifier `--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all` via `install.py --uninstall` **et** via le wrapper `uninstall.py` (assertion explicite sur l'avertissement `[DEPRECATED]` sur `stderr` et l'iso-comportement dans `TemporaryDirectory`, zéro accès à `~/.gemini/`).
   - Vérifier la protection du plugin Core `gravity` lors de `--uninstall` / `--clean-legacy`.
4. **Documentation synchronisée :**
   - Mettre à jour `AGENTS.md` (mentionner `install.py --uninstall` sans dépasser `2 500 o`), `docs/validation-and-development.md`, `README.md`, et `CHANGELOG.md` (`## [Unreleased]`).

---

## Périmètre
- **Inclus :**
  - `install.py` (intégration des options et comportements de nettoyage de `uninstall.py`).
  - `uninstall.py` (réduction à un fin wrapper déprécié `<= 50 L`).
  - `tests/test_install.py`, `tests/test_uninstall.py` (couverture complète isolée).
  - `AGENTS.md`, `docs/validation-and-development.md`, `README.md`, `CHANGELOG.md`.
- **Exclu :**
  - Modification des templates `.agents/` ou de `plugin/hooks/safety_policy.py`.
  - Découpage SRP de `safety_policy.py` / `test_unit.py` (traités en Phase 6).
  - Bump SemVer / merge `main` / tag / `git push`.

## Fichiers probables
- `install.py` — *unification des options `--clean-*`, `--purge-workspace-templates`, `--workspace-only`, `--all`*
- `uninstall.py` — *wrapper mince déprécié (`<= 50 L`) déléguant à `install.main`*
- `tests/test_install.py`, `tests/test_uninstall.py` — *tests de non-régression + avertissement `stderr`*
- `AGENTS.md`, `docs/validation-and-development.md`, `README.md`, `CHANGELOG.md` — *synchronisation doc*

---

## Invariants à respecter (`../gravity-workflow/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (sous-agents/workers `swarm` ne committent/poussent/taguent jamais).
- **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3** dans `plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/`.
- Encodage **UTF-8 sans BOM** et fins de ligne **LF** stricts.
- **Intégrité du socle :** préserver impérativement tout plugin `gravity` Core existant (`config/module.json` `id: "core"`), conserver `"python3"` dans `hooks.json`/`sidecar.json`, zéro `Module XX` dans `plugin/skills/` et `docs/`.
- Documentation vivante synchronisée sous `docs/` dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `uninstall.py` fait `<= 50` lignes, écrit `[DEPRECATED]` sur `stderr` et délègue à `install.main`.
- [ ] Toutes les options `--clean-workspace`, `--purge-workspace-templates`, `--workspace-only`, `--clean-registry`, `--clean-legacy`, `--all` fonctionnent identiquement via `install.py --uninstall` et `uninstall.py`.
- [ ] Le plugin Core `gravity` n'est jamais altéré ou supprimé par `--uninstall` / `--clean-legacy`.
- [ ] Commandes passées avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev`, le résultat exact des 5 vérifications obligatoires et l'entrée `CHANGELOG.md`.
