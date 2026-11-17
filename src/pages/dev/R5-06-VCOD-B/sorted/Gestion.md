## Début du projet

### Décrire le système ??

Cycle de vie logiciel + CdC ?    

- part d'un besoin / répondre à un besoin.
    -> mais entre ce qui est demandé, spécifié, réalisés, et après test, différence.

Système + frontière du système (ses interactions avec l'extérieur).
- une composition de sous-systèmes/composants.

Différence quoi/comment:
- desc. fonctionnelle.
- desc. technique

-> exigences fonctionnelles et techniques.
    -> enfermer dans un écosysteme.

Système : solution répondant à un problème.
    - logique: resp. client (ce dont il a besoin)
    - technique: resp. du developpeur (comment il va faire)

Logiciel: produit spécifiques
Progiciel: produit généraliste
            - ERP (Entreprise Ressource Planning)
            - CRM (Customer Relationship Management)
            - SCM (Supply Chain Management)
            - gestion RH.
-> interaction de ces systèmes ?

Comment s'intègre au SI (dont inter logiciels...) / processes + capacités/limités du SI.

## Contexte

(en gros client/prestataire)

MOA : maîtrise d'ouvrage
    - client: formalise/spécifie le besoin
    - défini objectifs plannings et budget
    - accompagne l'utilisateur dans le déploiement.
MOE : Maîtrise d'oeuvre
    - prestataire: conception et construction de la solution technique.
    - identification et planificaiton des tâches

=> Notion de CdC : contrat entre MOA/MOE.
    -> appel d'offre.

- ~= internal (actionnaires) vs external stakeholder (users)

### CdC / start projet ?

Objectif projet
- planning
- coût
- périmètres.

Besoin vs solution
- client peut avoir tendance à exprimer une solution au lieu de son besoin.
    - comprendre ses motivations, pourquoi il veut. quelle utilisation.
- ne comprend pas nécessairement la réalisabilité (ou non) de ce qu'il demande.

- répondre à la demande != faire ce qu'il demande.
- Recueillir le besoin sans préjuger des solutions techniques.
- prendre en compte les utilisateurs finaux (dont ergonomie...)

- Périmètre fonctionnel du projet
    - lister et organiser les grandes fonctionnalités.
        - + les évaluer.
    - processus métiers dans lequel il s'intègre ?
    - flux + acteurs.

=> Agilité n'empêche pas Analyse et Conception au début (moins poussé, mais existant).

### Gestion des ressources/versions

-> livrable, conditionner payements au livrable / échellonner

- burn up graph => target line + progression line en fonction du tps.


### Go-nogo

Avant projet / kick-off (go-no go) - première gestion de risque (probabilité d'échecs, coûts, etc).
- transformer idées en enjeux quantifiable/qualifiable
    -> que signifie la "réussite" du projet ?
    -> objectifs/budget/délais.

- investissement expliquer la rentabilité + ne pas perdre de l'argent.

- pas hésiter à faire des PoC/maquettes avant de se lancer (go/nogo)

## Calendrier (à la fin cycle dev ?)

-> Gantt is "plan-based" (ou restrospective => besoin de logger [dont démarche qualité]).
    => Sur une semaine boff.

- [+PERT]
-> éviter grosse période d'un coup => pause le productif.
-> time is money : salaires + opportunité (vente)
-> planning : release date => marketing à prévoir, battre ses concurrents (sortir avant lui)
=> planifier = facile. Respecter le plan = difficile.

[S#52]
Management ressource
    - idle work cost more than idle worker.
        -> si réparti dans trop de projets/équipe : coût de passer de l'un à l'autre, retard impacte plein de projets.
        -> tenter abs de les faire bosser à 100% = wasteful
            -> 110% => 90% la semaine suivante
            -> burn out / fatigue.
            => humain pas machine / opti = mauvaise idée.
                => besoin flexibilité / adapter le planning au fur des aléas.
                => tenter d'aller + vite à un coût : moins de recul, conception bâclée, bug pas corrigés,(cut corners -> dette technique) etc.
        -> du temps pour s'organiser/trier ses fichiers
        -> prendre du recul
        -> marge pour imprévus (technique ou humain - e.g. maladie)
        -> etc.

### Fin du projet

- sunk cost fallacy
    => pas hésiter à abandonner.