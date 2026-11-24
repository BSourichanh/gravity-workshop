# Standard inter-projets, archivage Hot / Cold & budgets tokens

- **Date :** 2026-11-22
- **Statut :** `validated`
- **Projets impactés :** `gravity-architect`, `gravity`, `gravity-metrics`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-repo-standard-alignment.md`](../../handoffs/archive/2026-11-22-gravity-repo-standard-alignment.md) · [`2026-11-22-gravity-metrics-repo-standard-alignment.md`](../../handoffs/archive/2026-11-22-gravity-metrics-repo-standard-alignment.md)

---

## 1. Problème & Critères de succès
1. **Asymétries inter-projets :** `gravity` et `gravity-metrics` partagent un socle commun mais divergent sur les sections de `AGENTS.md` et la grille structurelle ; il manque un template canonique commun.
2. **Inflation continue des tokens :** `AGENTS.md` (6,8 Ko) dupliquait les invariants des dépôts frères, `tracking/projects/*.md` (5,5 Ko / 4,9 Ko) accumulait l'historique des versions, et les extraits bruts Antigravity (99 Ko) n'étaient pas isolés en couche froide.
3. **Frontière de périmètre :** séparer strictement l'atelier **Gravity Architect** du futur projet dédié à la communication inter-projets (sans utiliser ce terme ici).

**Critères de succès :** `AGENTS.md` ≤ 2 500 o, fiches projet ≤ 3 500 o, `ECOSYSTEM.md` / `IMPACT.md` ≤ 6 000 o, couche Cold séparée, contrôles automatiques de conformité et de budgets dans `sync_tracking.py` v3, zéro régression d'idempotence.

## 2. Capacités natives Antigravity vérifiées
- Le chargement progressif natif (`progressive disclosure` des skills et règles) réduit le coût hors appel, mais `AGENTS.md` est chargé systématiquement à chaque tour : son allègement et la séparation Hot/Cold restent donc essentiels.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Double niveau (Refonte Hot/Cold + standard léger avec modules optionnels + handoffs d'alignement)** | Réduit ~65 % des tokens récurrents, évite de dupliquer `docs/`/`uninstall.py` sur petits plugins, garde `plugin.json` compatible strict | Nécessite de maintenir les budgets Hot et archiver specs/handoffs clôturés | **Retenue** |
| B — Symétrie totale imposant `docs/` et `uninstall.py` partout | Arborescence 100 % identique | Bruit documentaire sur plugins légers | Rejetée |
| C — Tout en JSON sans fiches Markdown | Compression maximale | Lisibilité humaine réduite lors des brainstorms | Rejetée |

## 4. Architecture retenue
1. **Standard de dépôt ([`templates/repo-standard.md`](../../templates/repo-standard.md)) :** socle obligatoire universel (`plugin.json` 9 champs officiels, `AGENTS.md` 3 sections ≤ 2 500 o, `CHANGELOG.md`, `README.md`, `install.py`, `validate.py --strict`, `tests/`, `.gitattributes` LF, `.gitignore`, branche `dev`, 100 % stdlib, `"python3"` portable) + modules optionnels (`docs/`, `uninstall.py`, `workspace-template/`).
2. **Modèle Hot / Cold :**
   - **Hot :** `AGENTS.md` (≤ 2 500 o), `ECOSYSTEM.md` (≤ 6 000 o), `tracking/projects/<id>.md` basé sur [`tracking/projects/_TEMPLATE.md`](../../tracking/projects/_TEMPLATE.md) (≤ 3 500 o, état courant + dernière release + invariants source unique), `IMPACT.md` (≤ 6 000 o), `specs/` & `handoffs/` actifs.
   - **Cold :** `archives/BLUEPRINT-v0.1.md`, `archives/changelogs/`, `specs/archive/`, `handoffs/archive/`, `tracking/antigravity/releases/`.
3. **Automatisation `sync_tracking.py` v3 (`projects.json` `schema_version: 3`) :**
   - `evaluate_project_compliance()` contrôle les 9 champs `plugin.json`, `AGENTS.md` (≤ 2 500 o + 3 sections), `CHANGELOG.md`, `README.md`, `install.py`, `.gitattributes`, `.gitignore`, `tests/`, `validate.py`.
   - `evaluate_hot_budgets()` mesure la taille UTF-8 des fichiers Hot après mise à jour `AUTO` et remonte toute dérive dans `delta.md`.
   - `extract_relevant_antigravity_bullets()` filtre par mots-clés Gravity les nouveautés Antigravity dans `delta.md` (< 1,5 Ko).

## 5. Impacts & Invariants vérifiés
- `gravity` & `gravity-metrics` : lecture seule depuis cet atelier ; alignement transmis via 2 handoffs autonomes respectant leurs invariants propres (`plugin.json` officiel sans clés extra sur `gravity-metrics`).

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-repo-standard-alignment.md`](../../handoffs/archive/2026-11-22-gravity-repo-standard-alignment.md) — *Alignement `AGENTS.md` (3 sections ≤ 2 500 o) dans `gravity`.*
2. [`2026-11-22-gravity-metrics-repo-standard-alignment.md`](../../handoffs/archive/2026-11-22-gravity-metrics-repo-standard-alignment.md) — *Alignement `AGENTS.md` (3 sections ≤ 2 500 o + règle Git chef d'orchestre) dans `gravity-metrics`.*
