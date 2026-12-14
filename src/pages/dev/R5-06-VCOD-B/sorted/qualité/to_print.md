# Misc

- pair programming (plutôt pour intégration/formation nouveau)
- pair review
- bug: son propre backlog (ou un label pour filtrer)
Qualité
- refactor / expérimentation (une fois que ça marche, peaufiner, nettoyer)

- declarative programming (?)

# MSG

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

# Continuous archi

- STRIDE (sécurité)

- stress test
- DDD : database per "domain".

- utiliser un reverse proxy
    - le laisser gérer TLS
    - le laisser gérer des caches
    - rediriger des flux (load-balancing/A-B testing/etc ?)

- autres tests : taille du livrable (en plus de perfs temps/CPU/Mem/GPU/disk IO/reseau IO/DB IO)

- MTTR : mean time to recovery
- RPO/RTO : recovery point/time objective

- health check
    - rq pour get status
    - fausses rq pour voir si les process fonctionnent encore (~ unit test en prod)
- watchdog
    - envoi alerte qd condition atteinte (e.g. mail/SMS)

- metrics
- traces (events d'un process donné)
- logs (timestamp)

# SRE

- réagir aux incidents.
- postmortem => que s'est-il passé, comment éviter que cela ne se reproduise ?

- métriques de performances/consumptions
- traces
- logs

- qualité logicielle (tests, CI/CD, etc)
- protéger les données (sauvegardes, restoration)
- 

- alertes
- dashboards


- temps de détection
- temps de réaction
- temps de remise en état.

- résilience :
    - découper en plusieurs services/serveurs = plus de proba d'erreurs, mais scopes erreurs plus limitées.
        -> erreur dans une feature peu importante n'empêche pas exécution du reste.
        -> load balancing.
        -> zone géographique (pas accessible dans un pays, mais si dans les autres)

- devopts
    - avant frontière entre devs et opérateurs (gèrent les serveurs/les tickets support = sysadmins)
        => chacun ses intérêts (features vs stabilité/sécurité)
    - supprimer cette frontière : pas le coût de la frontière, + prévoir stabilité à la conception.
    - e.g. s'assurer d'avoir un env de test qui produit prod, modification de l'env de prod direct, etc. [réduit des latences + si ops en retard, retarde tout].
        - + de liberté, - de latence, + de balances (feature/stabilité), + de considérations tôt dans le dev.

- but : fournir un service.
    - il faut donc que le service existe (impl).
    - et qu'il soit accessible (stabilité)

- SLI : Service Level Indicator (une métrique qui a du sens e.g. % dispo)
- SLO : Service Level Objective.
    => un objectif pour SLI
    => pas la peine d'engager des ressources pour avoir 99.999% reliability pour un truc absolument pas sensible
- SLA : Service Level agreement.
    => que faire quand SLO pas atteint ?

- alerte : seuil ou vitesse (besoin window) ou outliers (anomalies detection)
    -> dépasse 50% disk space
    -> incr 10% en 10min disk usage => si ça continue, problème, réagir vite.
    => si proba/noise ~> stats (proba pour éviter faux positif).
        => plusieurs services pas forcément indépendant entre eux.
        => idem pour stabilité : redondance/retry => calc proba error globale.
    => changement (global) vs seuil vs anomalies/outliers
        => global vs groupe vs individu

- problème : un ss-ensemble d'users a un blackout.
    => users dont le SLO personnel dépasse un seuil
    => catégoriser (i.e. quelles propriétés en commun pour ces users ?)

- https://sre.google/workbook/table-of-contents/
- https://sre.google/sre-book/table-of-contents/

- latency / error / trafic / saturation

- real-time vs time serie (état)
- log vs trace (ce qu'il se passe)

- TTD/TTR/TTM (time to : detect, resolve, mitigate)

- dashboard : pour quel objectif ?
    - état actuel ?
    - en réponse à une alerte (donc spécifique)

- self healing : peut résoudre automatiquement certains problèmes.

- futur TP : Open Telemetry + ePBF ?

- logs/traces
    - durée de conservation.
    - agrégats peuvent être conservés + longtemps.
    - sinon réduire
        - les entrées (i.e. faire un sample / pas forcément aléatoire)
        - les "colonnes" (retirer les - importantes)
    -> des données peuvent manquer
    - /!\ peut contenir des données sensibles !
        e.g. mpd dans une en-tête HTTP
    - certains peuvent être stocké sur le client (et e.g. envoyé manuellement par l'user lors d'un report) + ne pas faire confiance au client.

- detection
- triage : quoi ? qui resp ? importance ?s
- investigation
- mitigation
- resolution
- learning

- tester les procédures 
    - s'assurer qu'elles marchent
    - s'entraîner

- postmortem :
    - timeline : quoi ? actions, causes, et conséquences/impacts
    - comment éviter que cela ne se reproduise ?
    - accountability vs blame (les erreurs vont arriver de toute façon)
    - trigger + contributing factors

- proactive => qu'est-ce qui pourrait mal se passer (erreurs humaines ou matérielles) ?
    => empêcher/prévenir(prevent)
    => mitiger
    => plan

- STPA/CAST
    ~> pas juste causes "bas niveau" mais aussi systémiques qui ont permis ces causes

- static code analysis / méthodes formelles.
- empêcher les états invalides.

- load shedding : couper des services pour certains pour assurer les services critiques.
- graceful degradation (réduire les fonctionnalités)

- RWO/RPO/RTO : Recovery Objective (window - how far back we can recover, point, time)
    => dépend du type de données
    => pas forcément besoin de sauv les données temporaires/calculées (dérivées) ou déjà sav autrement (git, bdd, etc) ou déjà redondant
    => données sensibles e.g. sav + freq.

- PITR : point in time recovery
    => backup + ensemble des modifications.
        => peut restorer un fichier dans n'importe laquelle de ses versions.
- snapshot vs backup => backup = copie, snapshot généralement copy-on-write
- pas désactiver les services, mais les écritures/terminer les transactions.
    => ou un flag (identifie les éléments en cours d'écriture à ignorer lors d'un restore) ou un mv (écrit dans un fichier différent, puis remplace)

- complete vs partial restore.
    => e.g. récupérer un fichier unique dans son ancienne version (erreur manip)

=> resilience:  worth it ?
    => investissement vs impact [* proba].
        => pas tout à fait exact car multiplication de petits impacts < gros impact

=> ne pas déployer quand ressources pas là (e.g. WE/jours fériés/fêtes)
    + quand déploi truc critique, mettre en pause le reste (éviter les cascades/conjonctions de problèmes).

=> features flags/emergency stop/btn

=> sharding : un instance pour chaque sous ensemble (au lieu de sync all data)

=> redondance : coût + coût sync.

=> random exponential backoff : en cas de surcharge, retenter mais de + en + tard = randomness pour éviter que tout ne revienne pas en même temps

=> delete data => archiver avec période de grace (corbeille)
