# Retrait sidecar 4789 et alignement UX

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Specs sources :** `specs/2026-11-23-gravity-dashboard-mcp-app.md`, `specs/2026-11-23-parcours-utilisateur-docs-ux.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
La MCP App native unifiée de `gravity` Core (`v0.2.0` sur `dev`) embarque désormais la vue Workflow (`workflow_provider.py`, `/gravity dashboard`) et les 4 guides UX du hub `gravity/docs/`. Ce lot final sur `gravity-workflow` (`dev`, après le découpage SRP `safety_policy.py`) retire définitivement le sidecar HTTP transitoire `4789` (`plugin/sidecars/live-widget/`), aligne `suggestedPrompts` et les README sur le parcours utilisateur, et ajoute le drapeau CLI `--strict` dans `install.py` (`11/11` contrat écosystème).

## Décisions figées — A. Retrait complet du sidecar transitoire 4789
- **`plugin/sidecars/live-widget/` :** supprimer `server.py`, `sidecar.json` et tout le dossier `plugin/sidecars/`.
- **`plugin/config/module.json` :** changer `"ui"` de `{"mode": "transition-sidecar", "target": "gravity"}` à `{"mode": "none", "target": "gravity"}`.
- **`plugin/scripts/validate.py` :** retirer le bloc `sidecars/live-widget/sidecar.json` de `_fix_python_cmd()` et mettre à jour le message d'aide de `--fix-python-cmd` (`hooks.json` uniquement).
- **`plugin/scripts/validators/plugin_validator.py` :** retirer `"server"` de `local_mods`, retirer `Path("sidecars/live-widget/server.py")` de `exec_scripts`, et remplacer le bloc `sidecar_json` (qui émettait un `warn` si absent) par un contrôle léger : 0 erreur ni avertissement lorsque `plugin/sidecars/` est absent ; émettre un avertissement uniquement si un vestige `plugin/sidecars/live-widget` réapparaît.
- **`install.py` :**
  - Retirer `"sidecars/live-widget/server.py"` de `EXEC_SCRIPTS`.
  - Ajouter le drapeau CLI `--strict` dans `build_parser()` (compatible avec `--check` et l'installation stricte par défaut) pour atteindre **11/11** drapeaux du contrat CLI `audit_ecosystem.py`.
  - Dans `print_next_steps()`, remplacer le bloc d'activation du sidecar `http://127.0.0.1:4789` par un pointeur vers le cockpit MCP App unifié `/gravity dashboard` (plugin `gravity` Core).
  - **Conserver `detect_manual_config_entries()`** (lecture seule sur `~/.gemini/config/config.json`) afin d'avertir l'utilisateur s'il reste une ancienne entrée `gravity-workflow/live-widget` ou `gravity/live-widget` à retirer manuellement de `config.json`.
- **`plugin/observability/state_writer.py` :** **conserver 100 % intacte** la persistance atomique `$GRAVITY_HOME/workflow/live_workspaces.json` + `workspaces/<slug>-<sha256_8>/live_state.json` (consommée directement par `gravity/plugin/dashboard/providers/workflow_provider.py`) ; mettre à jour uniquement la docstring L188 (référence au dashboard `gravity` Core au lieu du sidecar).
- **`tests/_unit_helpers.py` & `tests/test_sidecar_widget.py` :** retirer `load_live_widget_server()` ; adapter `tests/test_sidecar_widget.py` pour tester 100 % `state_writer` (écriture atomique, `MAX_EVENTS`, précédence `$GRAVITY_WORKFLOW_HOME > $GRAVITY_HOME/workflow > ~/.gemini/gravity/workflow`, `workspaces/<slug>-<sha256_8>/`, compatibilité monkeypatch `REGISTRY_PATH`) sans importer `sidecars/live-widget/server.py` (conserver `>= 43` tests unitaires via `test_unit.py`).
- **`tests/test_install.py` & `tests/test_uninstall.py` :** retirer les assertions sur `sidecars/live-widget/{server.py,sidecar.json}` ; dans `test_upgrade_in_place_fallback_when_directory_locked`, poser le verrou Windows sur `target / "hooks"` au lieu de `target / "sidecars" / "live-widget"` ; conserver le test de `detect_manual_config_entries()` dans `test_uninstall.py` ; ajouter une vérification du drapeau `--strict` (`--dry-run --strict` / `--check --strict`).
- **Documentation & skills :** aucune présentation du port `4789` comme surface active (mention de migration vers `/gravity dashboard` uniquement) dans `AGENTS.md` (`<= 2 500 o`), `docs/architecture.md`, `docs/observability.md`, `docs/README.md`, `plugin/skills/gravity-workflow/references/01-project-scoping.md`, `plugin/skills/gravity-workflow/references/09-observability-dashboard.md` (3 surfaces locales + cockpit MCP App unifié `/gravity dashboard`).

## Décisions figées — B. Alignement Docs UX
- **`plugin/plugin.json` (`9` champs officiels inchangés, `version` conservée `"0.3.0"`, UTF-8 sans BOM, LF) :**
  Remplacer `suggestedPrompts` par exactement ces 3 chaînes (`<= 100 c`, format `/cmd — résumé`, vocabulaire v0.3.0) :
  1. `"/gravity-workflow — Lancer le routage adaptatif (quick, standard, deep, evo)"`
  2. `"/gravity-workflow deep — Exécuter une tâche critique avec plan et revue"`
  3. `"/caveman lite — Activer le mode de communication concis et économique"`
- **Encart standard « Démarrage 2 min & Place dans l'écosystème » (6–8 lignes max) :**
  Ajouter en tête de `README.md` et `plugin/README.md` : **Palier 1 — Essentiel** *(avec `gravity` Core)*, rôle en 1 phrase, première commande (`/gravity-workflow`), mention du cockpit `/gravity dashboard`, et liens directs vers les 4 guides `https://github.com/BSourichanh/gravity/blob/main/docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`.
- **Entrée `CHANGELOG.md` :** sous `## [Unreleased]`.

## Périmètre & Exclus
- **Exclus :** NE PAS modifier `.agents/rules/01-safety-boundaries.md`, `plugin/hooks/`, ni `version` (`0.3.0`) ; pas de `git commit` ni `git push` ; zéro `Module XX` dans `plugin/skills/` et `docs/` ; 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → `0` erreur, `0` avertissement.
- [x] `python plugin/scripts/validate.py --workspace workspace-template --strict` → `0` erreur, `0` avertissement.
- [x] `agy plugin validate ./plugin --strict` → `sidecars 0`, `Validation passed`.
- [x] `python plugin/scripts/test_unit.py` → `>= 43` tests `OK`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert.
- [x] `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-workflow` → `0` erreur, `install 11/11`, `SemVer/UX 0.3.0(OK)`, `Monoliths E:0`.

## Transmission & Retour (`gravity-studio`)
- **Retour via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers créés/supprimés/modifiés + `git status --short`, résultats/comptages exacts des 6 commandes obligatoires (y compris sortie `audit_ecosystem.py`) et entrée `CHANGELOG.md`.
## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-6ac09e`
- **Commit `dev` :** `88dd6f2` *(poussé vers `origin/dev` après `f9056da` ; 2 fichiers supprimés sous `plugin/sidecars/live-widget/`, 20 fichiers modifiés)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity-workflow` OK (`v0.3.0` in-place, `Strict plugin validation passed`, notice verrou OS temporaire sur `sidecars` tant que l'instance App tourne, registre `5/5 valid`)
- **Vérification atelier :**
  - `python plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `python plugin/scripts/validate.py --workspace workspace-template --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS (`sidecars 0`)
  - `python plugin/scripts/test_unit.py` : `44/44` OK
  - `tests/test_install.py` (3 cas modifiés ciblés) : `3/3` OK (`75/75` suite complète rapportés par l'agent)
  - `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-workflow` : `WARN` (`0` erreur, `install 11/11`, `SemVer/UX 0.3.0==0.3.0`, `Monoliths E:0 W:3`)
  - Encodage UTF-8 sans BOM + LF strict : OK (`20/20` fichiers)
