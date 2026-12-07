- Event Sourcing
    => Etat enregistré sous la forme d'un ensemble de changements.
    => (en gros un historique) ~> audit, cancel une partie, etc.
    => pas obligé de tout rejouer => stocker des instantanés.

- computer says no
    => cas exceptionnels, corriger erreurs

- crash recovery (pas seulement audit)
    -> perte de données, données dans un état inconsistant (au milieu d'une op).

- analytics : pas seulement pages, mais aussi API REST
    => + compter les codes d'erreurs + temps de réponse.
    => collecter pour collecter ne sert à rien, pour un objectif.
        => audit (après)
        => alertes/tdb (pendant)
            ~> sélectionner le plus important et mettre en avant.
            ~> exemple de crash d'avion car tout sonne en même temps, impossible d'identifier la cause, confusion.
- rate limits : éviter qu'un client prenne toutes les ressouces (DOS de facto)
    => sandbox (pour les clients tester leur code)
        => reset régulièrement (e.g. every night).

- access ctrl (PHR/IDN?)
    - RBAC/ABAC

- delete
    => plutôt "archiver"
    => "deleted" field with a date
    => en général: boolean pour un état (e.g. décès) => date.

- enregistrer l'auteur d'une op (pas un rôle) + timestamp

- erreur (client)
    => code (pour communiquer)
    => description (pour l'user)
        => + conseil
        ==> transmettre version structuré, laisser le client générer le message (localisation)
    => id (pour communiquer)

- metadata :
    - content : (about content)
    - auth : (authentification query ?)
    - ...

- stabilité
- retro/forward compatibility (même chose dans 2 sens différent)
    -> deprecate : warning, do not remove immediately
        -> prévoir une date de fin (pour ne pas oublier).
    -> legacy/vX => attention si on conserve (maintenance / sécurité)
        -> qqs versions peuvent être LTS
        -> stable / (RC) / testing / experimental > beta / alpha (préférer ce qui a du sens)
    -> version whole API ou per endpoint/URL.
    => version dans l'URL ou dans le meta de la rq.

API (Web?)
----------

- graphQL

- minimiser quantité transféré
    => indiquer ce dont on a besoin (fields).
    => pagination.
    => compression
- minimiser transferts
    => plusieurs rq en 1 message
    => re-use connexion.
    => cache (HTTP If-Modified-Since)