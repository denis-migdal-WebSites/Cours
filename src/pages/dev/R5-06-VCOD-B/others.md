## P1 ?

Logiciel stable:
- technologiquement
- métier (besoins évoluent)
- nouveaux besoins

Logiciel = cher.
- rentable sur temps long.
- dette technique.
- notion de version.
    - maintenance évolutive (new version) ou correctives (bug fix).
    - garantir stabilité logiciel entre 2 versions.
    - suivi/traçabilité des modifications.

## IDN

- access ctrl
    - RBAC/ABAC/ACL

- STRIDE (sécurité)

## Opti

- graphQL

- minimiser quantité transféré
    => indiquer ce dont on a besoin (fields).
    => pagination.
    => compression
- minimiser transferts
    => plusieurs rq en 1 message
    => re-use connexion.
    => cache (HTTP If-Modified-Since)

## ?

- metadata (pour ?) :
    - content : (about content)
    - auth : (authentification query ?)
    - ...

## ?

LLM pour :
- fuzzy testing
- searching/aggregator
- verifying/suggestions
- find names/etc.
    => besoin de primitives déterministes/fiables.