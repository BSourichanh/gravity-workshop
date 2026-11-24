# `gravity-architect` : `audits/code/`, `audit` & fixes hygiène (`v0.4.0`)

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev` *(sur `v0.3.0` `4b8167f` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** [`specs/archive/2026-11-22-audit-separation-agents-vs-code.md`](../../specs/archive/2026-11-22-audit-separation-agents-vs-code.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(commit `dev` `38720c6`, installé localement `v0.4.0`)*

---

## Contexte & Objectif
Trois améliorations complémentaires sont nécessaires pour `gravity-architect v0.4.0` :
1. **Séparation stricte Audits Code vs Audits Agents :** doter l'atelier initialisé d'un dossier `audits/code/` (modèle + index dédiés aux audits techniques code/architecture gérés par `gravity-architect`) et d'un dossier `audits/agents/.gitkeep`, avec la sous-commande `/gravity-architect audit [projet|all]`.
2. **Fix `AUD-01-04` (budget Hot `ECOSYSTEM.md <= 6 000 o`) :** `sync_tracking.py` liste aujourd'hui tous les handoffs archivés ligne par ligne dans `ECOSYSTEM.md` (12+ lignes → > `7 700` o) et dans chaque fiche `tracking/projects/*.md`, faisant exploser le budget Hot.
3. **Fix `AUD-01-05` (comparaison SemVer `agy`) :** `sync_tracking.py` compare les versions CLI par égalité stricte (`!=`), générant un faux positif « `agy local (1.5.14) en retrait par rapport à CLI (v1.5.12)` » dès que la CLI locale est plus récente.

---

## Décisions figées

### 1. Audits Code & Architecture (`audits/code/`) + `/gravity-architect audit`
- **Nouveaux templates génériques (`plugin/templates/` — zéro fuite `PRIVATE_LEAK_RES`) :**
  - `plugin/templates/audit-code-readme.md` : index de `audits/code/` rappelant que ce dossier stocke uniquement les audits Code/Architecture gérés par `gravity-architect` (jamais lu par le lecteur d'audits agents).
  - `plugin/templates/audit-code-template.md` : modèle structuré d'audit Code/Architecture (inventaire dépôts/branches/commits, KISS/YAGNI/DRY/SOLID/CUPID, invariants & contrats `module.json`, sécurité/hygiène/tests, constats `CODE-XX-N` P0/P1/P2, actions priorisées).
- **`plugin/scripts/init_workspace.py` :** déployer de manière idempotente (sans écraser sans `--force`) :
  - `audits/code/README.md`
  - `audits/code/_TEMPLATE.md`
  - `audits/agents/.gitkeep`
- **`plugin/scripts/validate.py` :** ajouter `"audit-code-readme.md"` et `"audit-code-template.md"` à `REQUIRED_TEMPLATES`.
- **`plugin/skills/gravity-architect/SKILL.md` & `plugin/rules/AGENTS.md` (`< 2 048` o sans frontmatter YAML) :**
  - Ajouter la sous-commande `/gravity-architect audit [projet|all]` dans le description/routage : réalise un audit **Code & Architecture** en lecture seule sur le ou les dépôts suivis (jamais d'audit agent ni de collecte métriques), rédige `audits/code/<YYYY-MM-DD>-audit-code-<cible>.md` depuis `audits/code/_TEMPLATE.md` et met à jour le journal dans `audits/code/README.md`.

### 2. Fix `AUD-01-04` — Résumé compact des handoffs archivés (`plugin/scripts/sync_tracking.py`)
- Dans `_build_ecosystem_blocks()` (lignes ~2886–2893) :
  - Remplacer l'énumération ligne par ligne de `artifacts["archived_handoffs"]` par **1 seule ligne** alignée sur `Spécifications archivées` :
    `- **Handoffs archivés (\`handoffs/archive/\`) :** {len(archived)} *(dernier : [\`{filename}\`]({rel_path}))*`
    (ou `aucun pour le moment.` si vide).
- Dans `_format_project_handoffs_block()` (lignes ~2763–2768) :
  - Limiter l'affichage des `archived` sur la fiche projet aux **3** plus récents (`archived[-3:]` en ordre chronologique/trié récent), et si `len(archived) > 3`, ajouter 1 ligne `  - *(+{len(archived) - 3} plus anciens dans \`handoffs/archive/\`)*`.

### 3. Fix `AUD-01-05` — Comparaison SemVer CLI (`plugin/scripts/sync_tracking.py`)
- Ajouter un helper `_parse_semver_tuple(raw: str) -> tuple[int, ...] | None` extrayant la version numérique (`v1.5.12` → `(1, 5, 12)`).
- Dans `compute_delta_with_state()` (`local_cli_check`, lignes ~2503–2513) :
  - Si les 2 versions sont parsables en SemVer : ne déclencher l'alerte `en retrait` **que si `local_tuple < latest_tuple`** (jamais si `local_tuple >= latest_tuple`, ex. `1.5.14` vs `v1.5.12`).
  - En fallback non-SemVer uniquement, comparer les chaînes normalisées.
- Dans `apply_auto_doc_updates()` (`impact_path` tableau `antigravity-meta`, lignes ~3078–3089) :
  - Appliquer la même comparaison `_parse_semver_tuple()` : afficher `**\`{local_agy}\` local** *(écart)*` uniquement si `local_tuple < latest_tuple`, et `\`{local_agy}\` local *(en avance)*` si `local_tuple > latest_tuple` (ou `\`{local_agy}\` local` si égal).

### 4. Version, documentation & tests
- Bump `"0.4.0"` dans `plugin/plugin.json` (9 champs officiels, UTF-8 sans BOM), mise à jour synchronisée de `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [0.4.0] - 2026-11-22`).
- Tests unitaires isolés (`tests/test_init_and_install.py` et `tests/test_sync_tracking.py`) :
  - déploiement idempotent de `audits/code/{README.md,_TEMPLATE.md}` et `audits/agents/.gitkeep`,
  - `_build_ecosystem_blocks` avec > 10 handoffs archivés reste compact (1 ligne dans `ECOSYSTEM.md`) et `_format_project_handoffs_block` plafonne à 3 derniers + mention `(+N plus anciens)`,
  - `local_cli_check` avec `1.5.14` vs `v1.5.12` ne génère aucune alerte `en retrait` (et génère l'alerte pour `1.5.10` vs `v1.5.12`).

---

## Périmètre
- **Inclus :** `plugin/templates/{audit-code-readme.md,audit-code-template.md}`, `plugin/scripts/{init_workspace.py,sync_tracking.py,validate.py}`, `plugin/skills/gravity-architect/SKILL.md`, `plugin/rules/AGENTS.md`, `plugin/plugin.json`, `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/{test_init_and_install.py,test_sync_tracking.py}`.
- **Exclu :** aucune modification dans `gravity`, `gravity-workflow`, `gravity-bridge`, `gravity-metrics` ou `gravity-studio` ; aucune fuite `PRIVATE_LEAK_RES` (attention à ne pas citer de noms de dépôts frères dans `plugin/`) ; aucun merge `main`, tag ou `git push`.

## Invariants & Vérifications obligatoires (`../gravity-architect/AGENTS.md`)
- Branche **`dev`**, *Conventional Commits*, **100 % stdlib Python 3.10+** (`plugin/`, `install.py`, `tests/`), UTF-8 sans BOM, LF, zéro `shell=True`, KISS/YAGNI/DRY/SOLID/CUPID, `plugin/rules/AGENTS.md < 2 048` o sans frontmatter YAML, `plugin/plugin.json` strictement 9 champs.
- Exécuter avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Consigne d'exécution :** appliquer via `/gravity-workflow` sur `dev` et committer sur `dev` (aucun merge `main`, tag ni `git push`), puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-architect", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` avec : `file_refs` complets, hash commit `dev`, sortie exacte des 3 vérifications et entrée `CHANGELOG.md` `0.4.0`.
