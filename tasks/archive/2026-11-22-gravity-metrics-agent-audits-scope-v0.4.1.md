# `gravity-metrics` : scoping strict `audits/agents/` (`v0.4.1`)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(sur `v0.4.0` `9874e80` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** [`specs/archive/2026-11-22-audit-separation-agents-vs-code.md`](../../specs/archive/2026-11-22-audit-separation-agents-vs-code.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(commit `dev` `68c445f`, installé localement `v0.4.1`)*

---

## Contexte & Objectif
Dans l'écosystème Gravity, trois notions sont strictement séparées :
- **Metrics (`gravity-metrics`) :** mesure factuelle chiffrée des sessions (coûts, tokens, cache, appels).
- **Audits Agents (`audits/agents/`) :** diagnostics qualitatifs du comportement des agents, lus en lecture seule par `gravity-metrics`.
- **Audits Code & Architecture (`audits/code/`) :** audits techniques du code et des dépôts gérés par `gravity-architect`, qui ne doivent **jamais** apparaître dans `gravity-metrics`.

Aujourd'hui (`v0.4.0`), `plugin/metrics/audits_reader.py` scanne n'importe quel `<workspace>/audits/` et l'onglet UI s'intitule simplement `Audits`. Ce patch `v0.4.1` restreint strictement le lecteur aux **Audits Agents** (`audits/agents/`) et clarifie le libellé UI.

---

## Décisions figées
1. **Scoping strict `audits/agents/` dans `plugin/metrics/audits_reader.py` :**
   - Dans `discover_audit_roots()` :
     - Pour `workspace_dirs`, `cwd` (`include_cwd=True`) et les workspaces issus de `bridge.db`, cibler `<ws>/audits/agents` au lieu de `<ws>/audits`.
     - Pour `audits_dir` explicite ou `$GRAVITY_AUDITS_DIR` : si le chemin pointe un dossier contenant un sous-dossier `agents/` (ex. le parent `audits/`), résoudre vers `<dir>/agents` ; si le chemin désigne un dossier `code` (`path.name.lower() == "code"` et `path.parent.name.lower() == "audits"`), l'ignorer.
     - Dans `root["workspace"]` / `root_id`, utiliser le nom du workspace parent (remonter d'un cran si `path.name.lower() == "agents"` et `path.parent.name.lower() == "audits"` afin que `workspace` reste `"gravity-studio"` et non `"audits"`).
   - Dans `list_audits()` et `read_audit()` :
     - Rejeter / ignorer défensivement tout fichier dont le chemin relatif ou résolu passe par un dossier `code` (`"code"` dans les segments relatifs sous `audits/`, ou `audits/code/`), même en cas d'appel direct avec `audits_dir` ou de lien/chemin explicite.
2. **Libellé UI & rétrocompatibilité (`plugin/mcp/ui/app_js.py`, `plugin/mcp/server.py`) :**
   - Renommer le libellé affiché de l'onglet `Audits` → **`Audits Agents`** (ainsi que les titres/états vides mentionnant désormais `audits/agents/`).
   - **Conserver intacts** l'identifiant d'onglet/paramètre `view="audits"` dans `open_metrics_dashboard` et les noms d'outils MCP (`metrics_list_audits`, `metrics_read_audit`) pour préserver 100 % de rétrocompatibilité.
3. **Version & documentation synchronisées (`0.4.1`) :**
   - Mettre à jour `"0.4.1"` dans `plugin/plugin.json` (strictement 9 champs officiels, UTF-8 sans BOM), `plugin/mcp/server.py` (`SERVER_VERSION`), `plugin/mcp/widget_html.py` (si version affichée), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [0.4.1] - 2026-11-22`).
   - Vérifier que `plugin/rules/AGENTS.md` reste `<= 2 048` octets.
4. **Tests unitaires isolés (`tests/test_audits_reader.py`, `tests/test_mcp_server.py`) :**
   - Tester qu'avec un workspace contenant à la fois `audits/agents/2026-11-22-audit-01.md` et `audits/code/2026-11-22-audit-code-01.md` :
     - `discover_audit_roots()` / `list_audits()` ne découvre et ne liste **que** `audits/agents/*.md` (`audits/code/*.md` totalement absent),
     - `read_audit()` refuse tout `audit_id` pointant sous `audits/code/`,
     - passer `$GRAVITY_AUDITS_DIR=<ws>/audits` bascule automatiquement sur `<ws>/audits/agents` et exclut `code/`.
   - Adapter / vérifier les tests MCP App (`Audits Agents` + `view="audits"` inchangé).

---

## Périmètre
- **Inclus :** `plugin/metrics/audits_reader.py`, `plugin/mcp/ui/app_js.py`, `plugin/mcp/server.py`, `plugin/mcp/widget_html.py`, `plugin/plugin.json`, `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/test_audits_reader.py`, `tests/test_mcp_server.py`.
- **Exclu :** aucune modification dans `gravity`, `gravity-architect`, `gravity-bridge`, `gravity-workflow` ou `gravity-studio` ; aucune écriture dans `audits/` ou `bridge.db` ; aucun `.html` sur disque ; aucun merge `main`, tag ou `git push`.

## Invariants & Vérifications obligatoires (`../gravity-metrics/AGENTS.md`)
- Branche **`dev`**, *Conventional Commits*, **100 % stdlib Python 3.10+** (UTF-8 sans BOM, LF), stockage centralisé `~/.gemini/gravity/metrics/`, `"python3"` conservé dans `hooks.json`/`mcp_config.json`, aucune commande `/metrics`, `plugin/rules/AGENTS.md <= 2 048` o.
- Exécuter avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Consigne d'exécution :** appliquer via `/gravity-workflow` sur `dev` et committer sur `dev` (aucun merge `main`, tag ni `git push`), puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-metrics", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` avec : `file_refs` complets, hash commit `dev`, sortie exacte des 3 vérifications et entrée `CHANGELOG.md` `0.4.1`.
