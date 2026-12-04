# Task — `gravity-ui` : Noyau domaine pur & persistance eager

- **Task ID :** `TASK-UI-02`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `2`
- **Nom de vague :** `Noyau domaine pur & persistance eager`
- **Dépôt cible :** `gravity-ui` (`../gravity-ui`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-ui-foundation-and-validator`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Implémenter le noyau métier pur (`plugin/core/`) de `gravity-ui` : modèles de session et formateur `[UX-PIN]` v2 hybride progressif (`models.py`), politique fail-closed anti-SSRF / anti-DNS-rebinding loopback strict (`url_policy.py`), et persistance atomique verrouillée sous `$GRAVITY_HOME/ui/` (`session_store.py`) protégeant contre toute perte lors d'une fermeture brutale (`EC-UI-4`) et toute traversée de chemin (`EC-UI-5`).

## Décisions figées
- Décision 1 : `models.py` définit `UiSession`, `UxPin`, `ViewportPreset` et `format_ux_pins` (1 ligne compacte par épingle par défaut ; sous-ligne `Styles:` ajoutée uniquement si `include_styles=True`, `DEC-UI-04`).
- Décision 2 : `url_policy.py` n'autorise que `http://` résolvant exclusivement sur des adresses `ipaddress.ip_address(ip).is_loopback` (`127.0.0.1`, `::1`, `localhost`), bloque `169.254.169.254`, IP LAN, `localhost.evil.tld`, redirections sortantes et en-tête `Host` invalide (`EC-UI-1`).
- Décision 3 : `session_store.py` stocke chaque session sous `$GRAVITY_HOME/ui/sessions/<id>.json` (`$GRAVITY_UI_HOME` prioritaire si défini) via `_shared.atomic_io`, `_shared.file_lock` et `_shared.path_safety`, avec rejet des HTML `> 2 MiB` et symlinks/jonctions (`EC-UI-4`, `EC-UI-5`).

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `plugin/core/models.py` *(code — dataclasses & formateur `[UX-PIN]` v2)*
  - `plugin/core/url_policy.py` *(code — politique anti-SSRF loopback)*
  - `plugin/core/session_store.py` *(code — persistance atomique `$GRAVITY_HOME/ui/`)*
  - `plugin/core/__init__.py` *(plomberie, hors quota)*
  - `tests/test_models_and_ux_pin.py` *(test, non-code)*
  - `tests/test_url_policy.py` *(test, non-code)*
  - `tests/test_session_store.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout export JS, interface Studio, serveur MCP ou proxy réservé aux vagues suivantes

## Ancres exactes
- *(Création de nouveaux fichiers sous `plugin/core` — aucune ancre préexistante requise.)*

## Invariants à respecter
- Branche `dev` (`../gravity-ui`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, 0 I/O réseau dans `core/`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `[UX-PIN]` v2 solo/lot et opt-in `Styles:` validés sans régression.
- [ ] `url_policy.py` rejette toute URL non-loopback avant ouverture de socket (`EC-UI-1`).
- [ ] `session_store.py` persiste atomiquement sous `$GRAVITY_HOME/ui/` et rejette symlinks et HTML `> 2 MiB`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers créés, résumé des cas SSRF/store testés et confirmation de l'entrée `CHANGELOG.md`.
