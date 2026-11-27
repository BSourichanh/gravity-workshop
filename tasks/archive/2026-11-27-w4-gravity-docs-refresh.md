# Task — `gravity` : Rafraîchissement des docs publiques et manifestes post-M6

- **Task ID :** `TASK-DOC-02b`
- **Spec ID :** `SPEC-DOC-02`
- **Spec source :** `specs/2026-11-27-docs-consistency-and-dev-alignment.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `a84cdbf`)*
- **Vague :** `4`
- **Nom de vague :** `Alignement documentaire & bascule dev`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w3-gravity-live-provider-spi-decoupling`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Aligner la documentation publique, `AGENTS.md`, `plugin/plugin.json`, `plugin/rules/AGENTS.md` et `SKILL.md` de `gravity` (`CODE-02-9`) sur l'état réel livré post-M6 et post-`SPEC-ARCH-02` (`v0.3.0`, `ui.mode: "none"`, `SPI-1..4` avec vues `health` et `live-meta`, `$GRAVITY_HOME/signals/`, `export`/`import`).

## Décisions figées
- Décision 1 : Dans `plugin/plugin.json` (`L5`), remplacer `"future UI unifiée"` par la formulation UI MCP App unifiée livrée (`open_gravity_dashboard`, `SPI-1`, `description <= 160` car.).
- Décision 2 : Dans `AGENTS.md` (`<= 2 500` o), passer la référence version à `v0.3.0` (`dev`) et mentionner `shared/gravity_shared/`, `dashboard/`, `mcp/`, `hooks/`, `scripts/{sync_shared,audit_ecosystem,ecosystem_install}.py`. Dans `plugin/rules/AGENTS.md` (`<= 600` o), ajouter `--overview`, `--update`, `--export`, `--import` dans les drapeaux `init_env.py`.
- Décision 3 : Dans `plugin/skills/gravity/SKILL.md`, ajouter `export`/`import` dans `description` (`<= 160` car.) et aligner les libellés d'onglets sur `Session`, `Projets`, `Historique`, `Système`.
- Décision 4 : Actualiser `docs/architecture.md`, `docs/module-contract.md`, `docs/roadmap.md`, `docs/README.md` et `docs/repo-standard.md` (versions actuelles, `signals/`, `evo`, `SPI-1` `health`/`live-meta`, `SPI-2` `capture_policy`, retrait `transition-mcp`/`transition-sidecar`/`sidecar.json` actifs, couche Warm + `gravity_shared`, flags `audit_ecosystem.py`).

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `plugin/plugin.json` *(JSON manifeste, 1/1)*
  - `AGENTS.md`, `plugin/rules/AGENTS.md`, `plugin/skills/gravity/SKILL.md` *(docs/règles, non-code)*
  - `docs/architecture.md`, `docs/module-contract.md`, `docs/roadmap.md`, `docs/README.md`, `docs/repo-standard.md` *(docs publiques, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout fichier `.py` runtime ou test (`plugin/core/`, `plugin/dashboard/` déjà couverts en W2–W3).

## Ancres exactes
- `plugin/plugin.json (~L5)` — *remplacer `"future UI unifiée"` par l'UI MCP App unifiée livrée (`open_gravity_dashboard`, `SPI-1`, `<= 160` car.)*
- `AGENTS.md (~L4-L6)` — *aligner sur `v0.3.0` et mentionner `shared/gravity_shared/`, `dashboard/`, `mcp/`, `hooks/`, `scripts/{sync_shared,audit_ecosystem,ecosystem_install}.py` (`<= 2 500` o)*
- `plugin/rules/AGENTS.md (~L4)` — *ajouter `--overview`, `--update`, `--export`, `--import` dans la liste `init_env.py` (`<= 600` o)*
- `plugin/skills/gravity/SKILL.md (~L3, ~L21)` — *ajouter `export`/`import` dans `description` (`<= 160` car.) et aligner les noms d'onglets (`Session`, `Projets`, `Historique`, `Système`)*
- `docs/architecture.md (~L12-L14, ~L31-L38, ~L50-L77)` — *actualiser versions modules, `signals/` (`SPI-3`), `evo`, `v0.3.0` + `ui.mode: "none"` + `SPI-1` (`health`/`live-meta`)*
- `docs/module-contract.md (~L16, ~L44-L60, ~L76-L81)` — *documenter `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`), retirer `transition-*` actifs et corriger le tableau des 4 modules*
- `docs/roadmap.md (~L3, ~L12-L31)` — *actualiser à l'état livré `v0.3.0` post-M6 (`gravity_shared`, `SPI-1..4`, `signals/`)*
- `docs/README.md (~L18-L21)` — *remplacer `workflow auto` par `evo`, mentionner `SPI-1..3` et `$GRAVITY_HOME/signals/`*
- `docs/repo-standard.md (~L61, ~L67-L74, ~L87, ~L122-L126)` — *retirer `sidecar.json`, ajouter couche Warm + `gravity_shared`, `update`/`export`/`import` et flags réels d'`audit_ecosystem.py`*
- `CHANGELOG.md (~L6-L25)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, `AGENTS.md <= 2 500` o, `plugin/rules/AGENTS.md <= 600` o, `SKILL.md <= 6 000` o (`description <= 160` car.), `plugin.json` 9 champs officiels sans BOM (`description <= 160` car.), UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Aucune mention active restante de `transition-mcp`, `transition-sidecar`, `sidecar.json` actif ou `future UI unifiée` hors historique.
- [ ] Budgets taille respectés et manifestes validés (`validate.py --strict`, `agy plugin validate`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, tailles UTF-8 (`AGENTS.md`, `plugin/rules/AGENTS.md`, `SKILL.md`), résultat des validations et confirmation `CHANGELOG.md`.
