# Automatisation de la clôture architecte sur `dev` (`commit`, `push dev`, install, archive, métriques)

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity-architect`
- **Handoffs :** [`2026-11-24-gravity-architect-auto-closure-dev-push.md`](../../handoffs/archive/2026-11-24-gravity-architect-auto-closure-dev-push.md)

---

## 1. Problème & Critères de succès
### Problème constaté
Après validation d'un plan/spec et réception des retours Gravity Bridge verts, l'architecte demande encore une seconde validation manuelle avant d'exécuter `git commit` sur `dev`, `git push origin dev`, la réinstallation locale, l'archivage atelier et la clôture `gravity-metrics`. Ce double verrou crée une friction inutile sur les itérations courantes sur `dev`.

### Critères de succès
1. Dès qu'un plan/spec est validé par l'utilisateur, que les retours Bridge sont clos (`0` job actif) et que toutes les vérifications obligatoires sont vertes, l'architecte enchaîne **sans seconde confirmation** la séquence complète sur `dev` :
   - revue + `git add`/`commit` sur `dev` + `git push origin dev` *(jamais `--force`)* ;
   - réinstallation coordonnée (`ecosystem_install.py --update --modules <...> --strict`) ;
   - archivage atelier (`specs/archive/`, `handoffs/archive/` en `done`, pistes actives + `sync_tracking.py --offline --ack-editorial --print-delta`) ;
   - clôture finale `gravity-metrics` (`cli.py archive <conversation_id> -l "<slug>" --workspace .`, ou `--update-sealed` si release ultérieure, jamais `--force`).
2. **Fail-closed global :** si une vérification échoue, qu'un dépôt cible n'est pas sur `dev` ou remonte un point bloquant, l'architecte s'arrête **avant tout `commit`/`push`** sur l'ensemble du lot et demande l'arbitrage humain.
3. **Garde-fous maintenus :** `merge dev -> main`, tag SemVer et `git push` de release (`main`/tags) restent strictement soumis à un accord humain explicite ; un simple `/gravity-architect sync` ne déclenche jamais de `commit`/`push` ; le code source des dépôts suivis reste en lecture seule stricte.

## 2. Capacités existantes vérifiées
- `gravity-architect` (`workflows-and-hygiene.md` §3) formalise déjà l'ordre des 4 étapes de clôture (`archive <slug>` + `ecosystem_install.py --update` + `gravity-metrics` final).
- Il suffit d'ajuster la posture documentaire et les assertions de tests correspondantes dans `gravity-architect` (zéro nouveau hook ni script supplémentaire).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Auto sur `dev` seul (`fail-closed` global) ; `main`/tag/release sur accord** | Zéro double confirmation sur les lots `dev`, garde la publication (`main`/tag) protégée, réversible sans `--force` | Demande compactage minutieux pour garder `rules/AGENTS.md <= 513 o` et `SKILL.md <= 6 000 o` | **Retenue** |
| **B. Auto complet incluant `merge main`, tag et push `main`** | Zéro étape manuelle jusqu'à la release | Risque élevé de publier une release sans décision SemVer explicite | Rejetée |
| **C. Édition de `gravity-studio/AGENTS.md` seul sans `gravity-architect`** | Rapide localement | Laisse la règle globale et les nouveaux ateliers en contradiction | Rejetée |

## 4. Architecture retenue
### Ordre exact de clôture sur `dev` (après plan validé)
1. **Contrôle *fail-closed* global :** vérifier `0` job Bridge actif, branche courante `dev` sur chaque dépôt cible, revue de diff conforme et `100 %` des vérifications obligatoires au vert. À la moindre anomalie ou échec sur un dépôt, **stop immédiat avant tout `commit`/`push`** sur tout le lot.
2. **Clôture Git `dev` & réinstallation :** dans chaque dépôt du lot, exécuter `git add` + `git commit` sur `dev` + `git push origin dev` *(sans `--force`)*, puis `ecosystem_install.py --update --modules <...> --strict` (`python3` POSIX / `python` Windows).
3. **Archivage atelier & synchro éditoriale :** passer la spec et les handoffs en `done`, déplacer vers `specs/archive/` et `handoffs/archive/`, mettre à jour les pistes actives et sceller avec `sync_tracking.py --offline --ack-editorial --print-delta` (WIP suivi propre).
4. **Clôture `gravity-metrics` finale :** exécuter `cli.py archive <conversation_id> -l "<slug>" --workspace .` en no-op silencieux si absent (ou `--update-sealed` si release ultérieure ; jamais `--force`, tolérance `PendingBridgeJobsError`).
5. **Release (`main`/tag) & `sync` :** `merge dev -> main`, tag SemVer et push `main`/tags exigent toujours un accord humain explicite ; un simple `/gravity-architect sync` (même `--commit`) ne fait ni `commit` suivi ni `git push`.

### Contraintes de budgets & fichiers ciblés (`gravity-architect`)
- `plugin/rules/AGENTS.md` : **strictement `<= 513` octets** (assertion explicite dans `tests/test_init_and_install.py`).
- `plugin/templates/AGENTS.md` : **strictement `<= 2 500` octets**.
- `plugin/skills/gravity-architect/SKILL.md` : **strictement `<= 6 000` octets** (`5 922 o` actuels, compacter si besoin sans perdre de règle).
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` (§3), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`, sans bumper `plugin/plugin.json`), `tests/test_init_and_install.py`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md) : branche `dev`, UTF-8 sans BOM, LF, zéro chemin personnel/projet frère dans `plugin/`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, suite `unittest` complète.
- Alignement simultané du fichier local `AGENTS.md` de l'atelier `gravity-studio` (`<= 2 500 o`).

## 6. Découpage en handoffs
1. [`2026-11-24-gravity-architect-auto-closure-dev-push.md`](../handoffs/2026-11-24-gravity-architect-auto-closure-dev-push.md) — *Automatisation de la clôture sur `dev` (`commit`/`push dev`, install, archive, métriques) dans `gravity-architect`.*
