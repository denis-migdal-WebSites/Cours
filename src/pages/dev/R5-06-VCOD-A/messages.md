=> séparer les fonctionnalités
    => core module et "supports".
    => en gros deps entre les composants (pas trop intégrés entre eux).
    => "bounded context" (DDD) [en gros des ss-systèmes qui communiquent entre eux].

=> process - le faire gérer par un pipeline qui centralise au lieu d'avoir des messages dans tous les sens diffus.

=> msg avant interfaces ? (interactions avant contrats)
    => des classes (ball of mud / msg chaotique) => les grouper pour y voir clair + les communications ?

=> message (déjà le cas en REST):
    => id (idéalement)
        => peut contenir un transaction ID (groupe de msg)
    => message-type
        => + message-type-version => si vers différente, requiert conversions.
    => header
    => body

=> msg strat : retry + idempotent + dead letter queue
    => (plus CR ou WebScrapping ?)
        => retry : alea time + increase time + max retry + push at the back of queue

=> msg issues :
    -> cancel/transactions
    -> desync/sync
    -> concurrenyc / temporary invalid state.
        + atomics
    -> loss paquet [ack]/timeout
    -> destinataire pas accessible => queue + retry (limit+alea)
    -> cache (cache miss and invalidation)

=> CQRS : séparer requêtes et commandes
    => besoins différents (cache vs atomic)
    => peut opti les modèles pour les requêtes (mais modèle partagé préférable)