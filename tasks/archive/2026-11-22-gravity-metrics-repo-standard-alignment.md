# Handoff — `gravity-metrics` : Alignement `AGENTS.md` sur le squelette standard 3 sections

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-22-ecosystem-standard-and-hot-cold-archiving.md` *(Gravity Architect)*
- **Date / Statut :** `2026-11-22` — `done` *(livré en `v0.1.2` / `9d7c7ee` sur `dev` & `main`)*

---

## Contexte & Objectif
Dans le cadre de l'uniformisation structurelle des dépôts de l'écosystème Gravity (pour réduire le coût en tokens et homogénéiser les audits automatiques), il faut restructurer le fichier racine `AGENTS.md` de `gravity-metrics` selon le squelette canonique à **3 sections** et **≤ 2 500 octets**, en conservant 100 % de ses invariants existants et en ajoutant la règle Git & versioning chef d'orchestre uniquement.

## Décisions figées
1. **Ne pas modifier `gravity-metrics-plugin/plugin.json` :** ses 9 champs actuels correspondent déjà exactement à la liste officielle `OFFICIAL_PLUGIN_FIELDS` vérifiée en mode strict par `gravity-metrics-plugin/scripts/validate.py --strict` ; ne jamais y ajouter `$schema`, `license` ou `keywords`.
2. Conserver la taille de `AGENTS.md` **≤ 2 500 octets** (UTF-8).
3. Structurer `AGENTS.md` autour de exactement ces **3 sections H2 (`##`)** :
   - `## Périmètre & Architecture` — reprendre les points actuels : plugin compagnon `gravity-metrics-plugin/` (`PreInvocation` `/gravity-metrics`, `skills/gravity-metrics/SKILL.md`, serveur MCP App `mcp/server.py` `open_metrics_dashboard` `aux_pane`/`global`, `rules/AGENTS.md`), pas de commande `/metrics` séparée, stockage **100 % centralisé** dans `~/.gemini/gravity-metrics/` (ou `$GRAVITY_METRICS_HOME`, zéro fichier dans workspaces cibles, zéro `.html` statique sur disque), périmètre strict métriques (aucun terme hors périmètre ni jargon interdit).
   - `## Invariants` — reprendre tous les invariants actuels + alignement Git chef d'orchestre :
     - branche de développement **`dev`** obligatoire (fusionnée vers `main` aux releases) ;
     - conventions Git & versioning réservées au chef d'orchestre uniquement (`dev` / branches dédiées, jamais de commit/push direct sur `main`, *Conventional Commits*, SemVer synchronisé dans `gravity-metrics-plugin/plugin.json` + `CHANGELOG.md`, tags annotés `vX.Y.Z` aux releases ; sous-agents et workers `swarm` ne committent, ne poussent et ne taguent jamais) ;
     - documentation synchronisée dans le même lot (`README.md`, `gravity-metrics-plugin/README.md`, `CHANGELOG.md`) ;
     - **100 % bibliothèque standard Python 3** dans `gravity-metrics-plugin/`, `install.py` et `tests/` ;
     - portabilité `"python3"` conservée dans `gravity-metrics-plugin/hooks.json` et `mcp_config.json` (adaptation Windows via `install.py` sur copie installée uniquement) ;
     - CLI strictement non-interactif (`add <UUID>` / `--latest` requis dans les terminaux non-interactifs).
   - `## Vérifications obligatoires` — lister les 3 commandes exactes (`validate.py --strict`, `agy plugin validate ./gravity-metrics-plugin`, `python -m unittest discover -s tests -p "test_*.py" -v`).

## Périmètre
- **Inclus :** `AGENTS.md` uniquement.
- **Exclu :** aucune modification dans `gravity-metrics-plugin/`, `install.py`, `tests/`, `README.md` ni `CHANGELOG.md` (et ne pas créer de release/tag sauf demande explicite de l'utilisateur).

## Fichiers probables
- `AGENTS.md` — *restructuration en 3 sections sous 2 500 octets*

## Invariants à respecter
- Travailler sur la branche `dev`.
- Taille finale vérifiée `<= 2500` octets en UTF-8.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AGENTS.md` contient les 3 sections (`## Périmètre & Architecture`, `## Invariants`, `## Vérifications obligatoires`) et pèse `<= 2500` octets.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-metrics-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-metrics-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour Gravity Architect
Fournir à l'utilisateur : la taille en octets de `AGENTS.md`, le hash du commit éventuel sur `dev`, et le résultat des vérifications.
