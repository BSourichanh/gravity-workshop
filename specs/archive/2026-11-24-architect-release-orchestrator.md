# Gravity Architect — Posture Architecte (Code RO + clôture Git/Release/Install sur feu vert)

- **Date :** 2026-11-24
- **Statut :** `done` *(archivé — livré sur `dev` `b58f555` & installé localement)*
- **Projets impactés :** `gravity-architect`
- **Handoffs :** [`2026-11-24-gravity-architect-release-orchestrator.md`](../../handoffs/archive/2026-11-24-gravity-architect-release-orchestrator.md)

---

## 1. Problème & Critères de succès
Une contradiction blocante existe entre les règles des dépôts cibles et celles de l'atelier `gravity-architect` :
- Les handoffs interdisent aux sessions cibles d'exécuter `git commit`, `git push`, `merge` ou `tag` (`zéro commit/push/merge/tag` réservés au chef d'orchestre).
- En parallèle, `plugin/templates/AGENTS.md`, `plugin/rules/AGENTS.md` et `plugin/skills/gravity-architect/SKILL.md` imposent une *« lecture seule absolue hors atelier : aucune commande Git mutante dans les dépôts suivis »*.

Résultat : aucun agent ne peut valider, committer sur `dev`, merger/tagger ni installer localement les lots une fois l'implémentation terminée.

**Critères de succès :**
1. Le code source des dépôts suivis reste strictement en lecture seule côté Architecte (zéro création, édition ou suppression de code source hors atelier).
2. Les opérations de clôture Git, release et installation locale (`git add`/`commit` sur `dev`, `merge` `dev -> main`, tag SemVer, `install.py` / `ecosystem_install.py`) sont autorisées pour l'Architecte uniquement après revue et **feu vert humain explicite** (jamais de `git push` sans demande explicite).
3. Tous les budgets stricts restent respectés : `plugin/rules/AGENTS.md <= 513 o`, `plugin/skills/gravity-architect/SKILL.md <= 6 000 o`, `plugin/templates/AGENTS.md <= 2 500 o`.

---

## 2. Capacités existantes vérifiées
- **Budgets & contraintes mesurées dans `gravity-architect` :**
  - `plugin/rules/AGENTS.md` : `513 o` (plafond exact vérifié par `tests/test_core_structure.py:109`).
  - `plugin/skills/gravity-architect/SKILL.md` : `5 628 o` (plafond `<= 6 000 o` dans `plugin/scripts/validate.py:310`).
  - `plugin/templates/AGENTS.md` : `1 622 o` (plafond `<= 2 500 o` dans `plugin/scripts/validate.py:371`).
- Aucune assertion dans `tests/` ou `validate.py` ne fige l'ancien libellé interdisant toute commande Git mutante.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Autoriser les agents cibles (Bridge) à committer & installer** | Zéro action Git depuis l'atelier | Perd la revue centralisée par l'Architecte et multiplie les commits fragmentés entre dépôts | Rejetée |
| **B — Séparer *Code en lecture seule* et *Clôture Git/Release/Install sur feu vert humain* dans `gravity-architect`** | Préserve la séparation stricte conception/implémentation tout en débloquant commit, release et `install.py` côté Architecte | Nécessite l'alignement de `rules/AGENTS.md`, `SKILL.md`, `templates/AGENTS.md` + note compatibilité `PreToolUse` | **Retenue** |
| **C — Conserver l'interdiction absolue et tout exécuter manuellement** | Zéro évolution plugin | Friction systématique sur chaque lot multi-dépôts | Rejetée |

---

## 4. Architecture retenue
1. **`plugin/rules/AGENTS.md` (`<= 513 o` dur) :**
   - Remplacer la ligne 4 (`- Posture stricte lecture seule uniquement si atelier initialisé, jamais sur projet de code ordinaire.`) par :
     `- Code suivi RO (atelier initialisé seul) ; commit/release/install permis sur feu vert humain.`
   - Maintient la taille en dessous de `513 o` tout en préservant l'invariant « atelier initialisé seul, jamais sur projet de code ordinaire ».
2. **`plugin/skills/gravity-architect/SKILL.md` (`<= 6 000 o`) :**
   - Mettre à jour la règle n° 2 (`Code en lecture seule hors atelier`) pour distinguer clairement :
     - **Interdiction maintenue :** ne jamais créer, éditer ou supprimer de fichiers source dans les dépôts suivis (`projects.json`) ; déléguer toute implémentation aux sessions cibles.
     - **Opérations de clôture autorisées sur feu vert humain :** après revue et vérifications vertes, `git add`/`commit` sur `dev`, `merge`/`tag` SemVer et `install.py` / `ecosystem_install.py` dans les dépôts suivis sont permis — jamais de `git push` sans demande explicite.
3. **`plugin/templates/AGENTS.md` (`<= 2 500 o`) :**
   - Aligner `## Périmètre & Posture` sur la même distinction *Code en lecture seule hors atelier* vs *Chef d'orchestre Git & installation (sur feu vert humain)* avec mention de `/gravity-bridge` en option de transmission.
4. **Documentation, tests & compatibilité terrain :**
   - Synchroniser `README.md`, `plugin/README.md` et `CHANGELOG.md` (`## [Unreleased]`).
   - Ajouter dans `tests/test_init_and_install.py` un test vérifiant que `templates/AGENTS.md` et `rules/AGENTS.md` distinguent bien le code RO de la clôture Git/install sur feu vert humain tout en maintenant l'interdiction de `git push` automatique.
   - **Note terrain (sans couplage Inter-plugins) :** vérifier en conditions réelles la compatibilité avec les garde-fous `PreToolUse` de `gravity-workflow` lors d'un `git commit` ou `install.py` exécuté depuis l'atelier vers un dépôt frère (zéro import ou référence croisée vers `gravity-workflow` dans `plugin/`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md).
- Invariants respectés : `100 %` stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro `shell=True`, zéro fuite `PRIVATE_LEAK_RES` dans `plugin/`, `plugin/plugin.json` (`0.5.1`) inchangé.
- Attention WIP en cours sur `gravity-architect` (`dev`, lot `atelier-discovery` non committé) : ce lot s'applique sur `dev` après ou en cumul de `atelier-discovery` sans altérer le registre `ateliers.json`.

---

## 6. Découpage en handoffs
1. [`2026-11-24-gravity-architect-release-orchestrator.md`](../../handoffs/archive/2026-11-24-gravity-architect-release-orchestrator.md) — *Alignement `rules/AGENTS.md`, `SKILL.md`, `templates/AGENTS.md`, docs et test de non-régression dans `gravity-architect`.*
