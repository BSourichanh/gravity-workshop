# Optimisation ROI du validateur de vagues (`waves.py`)

- **Spec ID :** `SPEC-ARCH-03`
- **Date :** `2026-12-04`
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`
- **Projets impactés :** `gravity-architect` | `gravity-workshop`
- **Tasks :** `tasks/2026-12-04-w1-gravity-architect-waves-boilerplate-and-strict-export.md`

---

## 1. Problème & Critères de succès

Sur les nouveaux dépôts (comme `gravity-ui`), [`waves.py`](../../gravity-architect/plugin/core/waves.py) provoque un sur-découpage coûteux en vagues séquentielles car :
1. `is_non_code_file` compte les fichiers de plomberie et assets sans logique (`__init__.py`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.shared_manifest.json`, `.svg`/`.png`/`.ico`/`.webp`) dans le plafond `<= 5` fichiers code.
2. `validate_waves` impose des ancres artificielles (`~L1`) sur des fichiers qui n'existent pas encore sur disque.
3. `export_wave` et `main()` ignorent `--strict-blast-radius` lors de `--export-wave` (constat audit `CODE-04-18`).

### Critères d'acceptation mesurables
- **`AC-1` (Exclusion plomberie dans `is_non_code_file`) :**
  - Exclut du quota `<= 5` fichiers code les fichiers purement structurels ou assets sans logique métier (`__init__.py`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.shared_manifest.json`, extensions `.svg`, `.png`, `.ico`, `.webp`), tout en conservant tous les `.py` métier et manifests structurants (`plugin.json`, `module.json`, `mcp_config.json`, `hooks.json`) dans le quota.
- **`AC-2` (Ancres optionnelles uniquement pour créations de fichiers vérifiables) :**
  - Dans `validate_waves`, rend l'ancre hybride (`::` ou `~L`) optionnelle uniquement lorsque le dépôt cible dispose d'un `repo_root` résolu dans `projects.json` **et** que soit `not repo_root.is_dir()` (dépôt à initialiser), soit le fichier cible relatif sûr (sans `..`, sans symlink) n'existe pas encore dans `repo_root`.
  - Conserve strictement l'exigence fail-closed sur les fichiers existants et sur les appels de test sans `repo_root`.
- **`AC-3` (Propagation `--strict-blast-radius` dans `--export-wave`) :**
  - `export_wave` accepte `strict_blast_radius: bool = False` et le transmet à `validate_waves` ; `main()` propage `args.strict_blast_radius` lors de `--export-wave` (`CODE-04-18`).

---

## 2. Capacités existantes vérifiées
- `waves.py` (`642 L`) dispose déjà de `is_non_code_file`, `project_specs` (`repo_root` résolu avec garde symlink/junction) dans `validate_waves`, et `evaluate_waves_blast_radius(..., strict=strict_blast_radius)`.
- `tests/test_waves.py` (`835 L`) couvre déjà le quota `5` fichiers code, les ancres manquantes (sans `projects.json` -> comportement inchangé), et `--strict-blast-radius` sur `--check-waves`.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Filtrer la plomberie + assouplir les ancres sur créations vérifiées + propager `strict_blast_radius`** | Conserve le garde-fou `<= 5` vrais fichiers de code, supprime le sur-découpage sur projets neufs, solde `CODE-04-18` dans `waves.py` | Nécessite tests dédiés anti-régression et anti-traversée | **Retenue** |
| **B — Supprimer ou relever globalement le plafond `5` fichiers** | Moins de vagues mais dégrade la qualité de relecture à froid sur les gros changements | Risque accru de régressions | Rejetée |

---

## 4. Architecture retenue
- Modification ciblée unique dans `../gravity-architect/plugin/core/waves.py` (~`665 L < 800 L`) :
  - Constantes dédiées pour les noms/extensions plomberie dans `is_non_code_file`.
  - Helper pur `_is_new_target_file(norm_path, repo_root)` vérifiant absence de traversée `..` et de symlink avant de conclure que le fichier n'existe pas encore.
  - Paramètre mot-clé `strict_blast_radius: bool = False` sur `export_wave` propagé depuis `main()`.

---

## 5. Impacts & Invariants vérifiés
- **Impacts :** `../gravity-architect` uniquement (`1` fichier code + `tests/test_waves.py` + `CHANGELOG.md`). Permet ensuite de compacter `gravity-ui` de 8 vagues à 5 vagues propres.
- **Invariants :** 100 % stdlib Python 3.10+, `< 800 L`, UTF-8 sans BOM, LF, aucune régression sur les tests existants de `tests/test_waves.py`.

---

## 6. Découpage en tasks

| Lot | Vague | Dépôt cible | Périmètre | Statut |
|---|---|---|---|---|
| `TASK-ARCH-04` | `1` | `gravity-architect` | `plugin/core/waves.py` (`is_non_code_file`, `validate_waves`, `export_wave`, `main`) + `tests/test_waves.py` + `CHANGELOG.md` | `ready` |
