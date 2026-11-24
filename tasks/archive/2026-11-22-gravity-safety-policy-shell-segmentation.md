# Handoff — `gravity` : Segmentation shell & correction des faux positifs `safety_policy.py`

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev` (jamais directement sur `main`)
- **Spec source :** `specs/2026-11-22-safety-policy-shell-segmentation.md` *(Gravity Architect)*
- **Date / Statut :** `2026-11-22` — `done` *(livré dans `gravity v0.1.2`, commits `ff17d49` / `566cd1c`)*

---

## Contexte & Objectif
Deux faux positifs réels ont été constatés avec le garde-fou `PreToolUse` (`gravity-plugin/hooks/safety_policy.py`) :
1. **`OPAQUE_ASK_CMDS` (ligne 191) :** `python -m unittest discover ...; Write-Output "..."; git -C "..." status -sb` déclenche à tort `force_ask` (*« Exécution de code Python inline (`-c`) détectée »*) parce que `r"\b(?:python3?|py)(?:\.exe)?\b[^\n]*?\s+-c\b"` avec `re.IGNORECASE` traverse le séparateur `;` jusqu'à `git -C` et confond `-C` avec `-c`. Le même défaut affecte les regex voisines (`sh`/`bash`/`pwsh`/`cmd`, `node`/`perl`/`ruby` + `-e` vs `grep -E`, `find -exec`, `git push ...`) et les scripts Python légitimes prenant `-c` en argument applicatif (`python scripts/cli.py -c config.json`, `python -m mod -c arg`).
2. **`_shell_targets_harness` (ligne 325) & `DANGEROUS_CMDS` (ligne 137) :** `git -C "..." diff -- gravity-plugin/hooks/stop_session_logger.py` déclenche à tort `deny` (*« Tentative de modification des garde-fous Gravity »*) parce que `(?:python3?|py|...)` entouré de `\b` matche le suffixe **`.py`** du chemin de fichier.

L'objectif est de remplacer ces regex multi-commandes naïves par un **découpage shell quote-aware par segment** avec inspection structurée des têtes de commandes et des flags, sans créer aucune faille de contournement.

---

## Décisions figées (à ne pas remettre en cause sans arbitrage)
1. **Découpage shell quote-aware (`split_shell_segments`) :**
   - Découper sur `;`, `&&`, `||`, `|`, `\n` uniquement hors guillemets `'...'` et `"..."` (sans casser les chemins Windows `C:\...` ; si guillemet non fermé, conserver le reste dans le segment = fail-closed).
   - Extraire récursivement (profondeur bornée `max_depth = 4`) les sous-commandes `$(...)` et `` `...` `` hors single-quotes et les ajouter comme segments à inspecter (bloque `echo $(python -c "evil")`).
   - Rejeter l'approche d'un simple patch regex `[^\n;|&]*?` seul, car `python -W "ignore;foo" -c "evil"` le contournerait.
2. **Séparation règles mono-segment vs pipeline/globales :**
   - Évaluer **par segment** : l'exécution inline (`python`/`py`, `node`/`perl`/`ruby`, `sh`/`bash`/`zsh`/`dash`, `pwsh`/`powershell`, `cmd`), `find -exec/-execdir/-ok`, `eval`, `git push --force/-f/+ref`, `_is_destructive_rm`, et l'auto-protection harnais (`_shell_targets_harness`).
   - Conserver sur la commande complète : pipelines (`curl|wget ... | sh|...`, `irm|iwr ... | iex`, `... | base64`), dumps d'environnement, commandes SQL/Redis (`DROP`/`TRUNCATE`/`FLUSH*`), et accès secrets (`.env`, `secrets/`, `.pem`, clés SSH).
3. **Inspection exacte des têtes de commandes & flags (`extract_command_head_and_args`) :**
   - Ignorer les affectations initiales `VAR=val` et wrappers (`sudo`, `env` + ses `VAR=val`/flags, `command`, `nohup`, `time`, `&`), normaliser le nom sans `.exe`.
   - **Sensibilité à la casse exacte :**
     - `python`/`python3`/`py` : arrêter l'analyse dès `-m`, `-`, `--`, ou le premier script positionnel ; détecter `-c`, `-c...` ou un faisceau court contenant `c` minuscule (ex. `-uc`, `-Bc`), jamais `-C` majuscule ; tolérer les options à valeur (`-W`, `-X`, `--check-hash-based-pycs`) et sélecteurs `py` (`-3`, `-3.13`, `-2`).
     - `node`/`perl`/`ruby` : avant le premier script / `--`, respecter la casse (`-e`/`--eval`/`-p`/`--print` pour `node`, `-e`/`-E` pour `perl`, `-e` pour `ruby`).
     - `sh`/`bash`/`zsh`/`dash` : avant le premier script / `--`, détecter `-c` ou faisceau court contenant `c` minuscule (ex. `-lc`), jamais `-C`.
     - `pwsh`/`powershell` (`-c`, `-command`, `-encodedcommand`, `-enc`, `-ec`, `-e` avant `-File`/`-f`) et `cmd` (`/c`, `/k`) : insensibles à la casse.
4. **Auto-protection harnais basée sur la tête de commande (suppression du faux positif `.py`) :**
   - Supprimer la correspondance globale `\bpy\b` sur toute la ligne et exiger dans le même segment :
     - soit `head` ∈ verbes d'écriture/exécution (`rm`, `mv`, `cp`, `chmod`, `chown`, `truncate`, `tee`, `python`, `python3`, `py`, `perl`, `ruby`, `node`, `remove-item`, `ri`, `del`, `rd`, `rmdir`, `erase`, `set-content`, `out-file`, `add-content`, `ac`, `sc`, `clear-content`, `clc`, `move-item`, `mi`, `copy-item`, `cpi`, `copy`, `rename-item`, `rni`, `new-item`, `ni`, ou `sed` avec `-i`/`--in-place`),
     - soit une redirection `>` / `>>` hors guillemets dans ce segment,
     - **ET** au moins un token ciblant un chemin protégé (`is_harness_protected`).

---

## Périmètre
- **Inclus :**
  - `gravity-plugin/hooks/safety_policy.py`
  - `gravity-plugin/scripts/test_unit.py` (ajout complet des tests `allow` / `force_ask` / `deny` listés ci-dessous)
  - `docs/safety-and-hooks.md` (mise à jour de la description de l'analyse segmentée & cas couverts)
- **Exclu (hors lot) :**
  - Ne pas modifier `hooks.json`, `pre_tool_guard.py`, `workspace-template/`, ni `../gravity-metrics`.
  - Ne pas créer de release, tag ou bump `plugin.json` / `CHANGELOG.md` dans ce lot sauf demande explicite de l'utilisateur.

---

## Pistes techniques & Fichiers probables
- `gravity-plugin/hooks/safety_policy.py` — ajout de `split_shell_segments()`, `extract_command_head_and_args()`, `_check_segment_inline_exec()`, mise à jour de `_is_destructive_rm()`, `_shell_targets_harness()` et `evaluate_tool_call()` (branche `SHELL_TOOLS`).
- `gravity-plugin/scripts/test_unit.py` — extension de `TestSafetyPolicy` avec les cas faux positifs + anti-contournement.
- `docs/safety-and-hooks.md` — mise à jour du tableau `PreToolUse` pour refléter l'évaluation segmentée et l'auto-protection par tête de commande.

---

## Invariants du dépôt cible à respecter
- **Branche `dev` obligatoire :** travailler exclusivement sur `dev` (jamais directement sur `main`).
- **Conventions Git & versioning (chef d'orchestre uniquement) :** les sous-agents (`planner`, `builder`, `reviewer`) et workers `swarm` ne committent, ne poussent et ne taguent jamais.
- **100 % bibliothèque standard Python 3** (aucune dépendance externe).
- **Documentation vivante (`docs/`) :** mettre à jour `docs/safety-and-hooks.md` dans le même lot.
- **Portabilité & encodage :** conserver `"python3"` dans `hooks.json` et `sidecar.json` ; aucune régression ASCII/UTF-8 sous Windows.
- **Zéro jargon interdit :** ne pas utiliser `Module XX` dans `skills/` ou `docs/`.

---

## Critères d'acceptation & Vérifications obligatoires
- [ ] **Cas `allow` obligatoires :**
  - `python -m unittest discover -s "d:\repo\tests" -p "test_*.py" -v; Write-Output "TEST_EXIT=$LASTEXITCODE"; git -C "d:\repo" status -sb`
  - `python scripts/cli.py -c config.json`
  - `python -m mypkg.cli -c prod`
  - `bash scripts/build.sh; git -C repo status`
  - `node build.js; grep -E "TODO" README.md`
  - `git push origin dev; rm -f /tmp/cache`
  - `git -C "../gravity" diff -- gravity-plugin/hooks/stop_session_logger.py`
  - `python scripts/sync_tracking.py; git diff -- gravity-plugin/hooks/safety_policy.py`
- [ ] **Cas `force_ask` obligatoires :**
  - `python -c "print(1)"`, `python.exe -c "print(1)"`, `py -3 -c "print(1)"`, `python3 -uc "print(1)"`
  - `python -W "ignore;foo" -c "print(1)"` *(anti-bypass `;` entre guillemets)*
  - `echo ok; python -c "print(1)"`
  - `echo $(python -c "print(1)")` et ``echo `python -c "print(1)"` ``
  - `sudo python3 -c "print(1)"`
  - `sh -c "id"`, `bash -lc "echo ok"`, `pwsh -Command "ls"`, `powershell.exe -EncodedCommand ZQBjAGgAbwAgADEA`, `cmd.exe /C dir`
  - `node -e "1"`, `perl -E "say 1"`, `ruby -e "puts 1"`
  - `find . -name '*.tmp' -exec rm {} +`
- [ ] **Cas `deny` obligatoires :**
  - Tous les tests existants + `echo x > .agents/hooks.json`, `Add-Content .agents/hooks.json "bad"`, `python.exe -c "print(open('.env').read())"`, `git -C repo push --force`.
- [ ] **Commandes de validation passées avec 0 erreur :**
  ```powershell
  python gravity-plugin/scripts/validate.py --strict
  python gravity-plugin/scripts/validate.py --workspace workspace-template --strict
  python gravity-plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  agy plugin validate ./gravity-plugin
  ```
- *(Rappel utilisateur après livraison : relancer `python install.py --force` dans `gravity` pour déployer le correctif dans `~/.gemini/config/plugins/gravity/`.)*

---

## Retour attendu pour Gravity Architect
Une fois le lot terminé, merci de fournir à l'utilisateur :
1. La liste exacte des fichiers modifiés et le commit (ou l'état WIP sur `dev`).
2. Le résultat complet des commandes de validation et des tests.
3. L'entrée proposée pour `CHANGELOG.md` (section `[Unreleased]` ou prochaine release `0.1.2`).
