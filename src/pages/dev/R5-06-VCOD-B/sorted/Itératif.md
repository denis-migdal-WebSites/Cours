## Motivation

Projet sur plan:
- Origine : déployer très coûteux (e.g. card puis exécuté / serveur 1 semaine avec d'avoir son tour / ou on n'a pas encore le matériel).
- Approprié pour des projets donc les besoins ne changent pas, et domaines très sensibles : e.g. aéronotique.
=> mais aujourd'hui moins le problème.

=> estimations du temps requis souvent mauvaises
	=> imprévus (chose plus difficile qu'il n'y paraît, bug bizarre, etc)
	=> on peut pas penser à tout (à zut y'a d'autres cas à gérer, ça implique de faire ça).

=> ressources / GANTT.
            -> plannings pas tenus logiciels -> sous-estime temps.

## Cycles itératifs.

Cycles itératifs :
- Réalisation pour itérations successives (~= mini-cycles en V + étape de transition), fonctionnalités centrales puis on ajoute.
-> permet de s'assurer que les fonctionnalités de bases fonctionnent + permet d'avoir retours users rapidement. Peut impliquer l'utilisateur dans la conception.
- plus compliqué à planifier... mais vu que les plannings sont généralement peu tenus, la flexibilité est bien.

-> timeboxed vs non
    => timeboxed = réunions régulières (e.g. lundi à 10h).
    -> à l'intérieur : modèle.
    -> par tâche vs global.

## Agilité

Introduire, mais développer par la suite.
=> principe global : moins de formalisme, plus adaptatif/flexible.
=> cycles cours.

==> Plusieurs méthodes Agiles
    => voir les outils/conseils et piocher ce qui va/est pertinenant.
    => pas dogmatique : comprendre les outils/les conseils et choisir.
        => dogmatique = contre-sens par rapport aux valeurs.

Méthode agile (ensembles de valeurs): cycles itératifs, passé un temps très "tendance".

-> réduit les documents techniques (death by UML fever)
-> réduits les réunions à rallonge.
-> feedback continu.
-> pas conception entière au début.
-> itération = 1 sprint.

https://manifesteagile.fr/
https://agilemanifesto.org/

-> scrum (méthodes)
-> xtreme Programming
-> lean
-> et plein d'autres.

Avec des puristes -> mais si trop doctrine pas agile.
Honnêtement on s'en fou : choisir l'outil qui convient, faire un mix ou autre.

## Agile Scrum

[S#1-2]
- agile :
    - backlog : liste de features à implémenté priorisée
    - itération incrémentale :
        - timeboxed : 1 semaine à 1 mois
            - taille fixe (sauf e.g. due jours fériés).
        - au début : choix des features à implémenter
            -> de la conception à l'intégration, en passant par les tests
        - à la fin : démonstration auprès des clients => collecte le feedback et adapte les plans en conséquence.
            => s'assure demande = ce qu'ils voulaient.
            => coût modif moindre (car tôt)
                => flexible = agile :)
        => produit utilisable (ship) à la fin de chaque itération.
            => important car on est tj en retard
                => garantie d'avoir une version (récente) qui marche.
        => fast result.
        => tester des choses/tester des pistes. On se plante => converger vers un truc bien par itérations successives (d'où le real life feedback)
            => qu'est-ce qui marche/marche pas ?
        => évite le rush de fin de projet (plus beaucoup de tps pour tout finir)
    => approprié quand on navigue à vue : idée vague de ce qu'on veut.

## Iteratif Scrum

[S#14] structure de scrum (people)
- product owner = représente le client.
- scrum master (rôle) => organise Scrum, pas de pouvoir hiérarchique.
    -> beaucoup de bullcrap des coach pro pour se vendre.
- devs (équipes 5-9 pers)
    -> profils divers/complémentaire.
        -> spécialisations individuelles (e.g. UX/Tests/C++/etc.)
        -> i.e. chacun ses propres compétences.
        => pas "team de UX".
    -> en scrum, discutent entre eux, en autonomie du meilleur moyen de faire ce qui est demandé par le product owner.

[S#17] structure de scrum (process)
- product backlog
    -> hiérarchie de backlog possible (e.g. par (sous-)produit/par équipe/par components)
    - items : features / changes / defect / technical / technical debts (rendre visible / elles ont un coût financier -retarde le dev- #157)
    - features
        -> feature -> user stories
            -> pour qui, quoi, pourquoi
            -> discussion
            -> ATTD : condition de validation (acceptance)
        - estimer coût/complexité/etc.
            -> value/importance client.
            -> nombre (difficile) vs label (relatif gp).
                -> relative size + facile
                -> nombre forcément faux variance.
                -> mais moyenne quand nombre important "se compense".
                -> estimé par les devs
                    -> besoin mécanisme de consensus
                        -> e.g. planning poker.
                        -> au autre.
                        => pas débattre 2h.
                + pas un engagement (sinon inflation du coût pour "marge")
                -> pas besoin d'être précis => variance.
        - prioriser
        - refine = grosse feature en sous features + précises.
        - delete (archiver)
- sprint planning
    - établir le sprint goal pour le sprint qui arrive.
        -> pas y passer trop de temps => chef pratique.
    - casse features en tâche à accomplir
        -> sprint backlog
    - associe une durée à chaque tâche
        -> permet de voir la charge des personnes responsables
        -> pas passer trop de temps à estimer, et estimation toujours arbitraire/fausse.
    - ne peut changer une fois le sprint débuté.
- sprint execution : bosse en autonomie.
    - daily scrum/daily stand in : timeboxed 15min.
        -> lourd (surtout quand sous pression).
            -> chacun à son tour :
            (ce que j'ai fait, ce que je vais faire, obstacle).
        -> pause(s) café(s) = mieux.
- sprint review : présentation de ce qui a été fait auprès du client/users
    -> collecte des feedbacks et adaptations.
    -> démonstration plus que présentation (slides).
    -> peut faire plusieurs projets à la fois (l'un après l'autre ofc).
        -> un peu comme réunion de département / réunion de stakeholders.
- sprint retrospective (démarche qualité)
    -> retour sur le process. 
    -> lourd, surtout si sprint = 1 semaine.
    => mieux vaut une réunion d'équipe 1/mois ou des réunions ad hoc si difficultés.
    => ou fusionner avec le sprint planning, sans prendre 10 ans.
    => avoir un focus pré-déterminé sur des problèmes constatés :
        => e.g. améliorer les tests unitaires, etc.
        => pas une collecte de retours donc.
            => collecte de data objectives avant réunion.

### Dans backlog décide

Dot voting :
- brainstorm avec post-it
    => async brainstorming.
    => think before meeting.
    => ou pendant meeting.
- vote en plaçant un "point" de couleur sur le post-it.

### Dans un sprint:
=> dev pipeline != planning.
    => dev pipeline = feature progression.
    => planning = toute la conception puis tout xxx (sur l'ensemble des tâches choisies dans l'itération)
        => 100% features à 90%
        => vs 90% features à 100% => put back in backlog

### Itératif et X
=> on garde de la conception au tout début, mais sans trop prédire.
=> on peut mixer approches :
    => calendrier global itératif (e.g. 1 mois ui, 1 mois bdd, etc).
        ~> les grandes étapes (estimations + qu'engagement).
        ~> on peut faire aussi une conception générale au début + installation de l'env de dev.
    => à l'intérieur itératif incrémental.

## Priorisation tâches

- Kanban ?

- classer demandes par priorités
- indispensable.
- HS

-> coût de dev vs ce que la feature va rapporter/bug va coûter.
    -> décisions go/no go (coût, bénéfices, risques, etc)
    -> coût si on annule/repousse.

- bugs : its own backlog (ou un label pour filtrer).

- rappels Git : labels ? tags ?
    - outils : Board View (Kanban)

### Grandes étapes

[Pas empêché par l'Agilité].

- Pas tant fixer dates dans le marbre, mais avoir une vision des grandes étapes.
- Grandes étapes : ne pas se submerger derrière une myriade de petites tâches où on ne sait plus où donner de la tête.
- accepter qu'on aura parfois pas le temps.
	-> ne sert à rien de replannifier pour chercher à tout faire tenir.
	-> décaller date = laisser moins de temps pour le reste
	-> il faut se laisser du temps pour réfléchir, à ne rien faire, prendre du recul, pas le nez dans le guidon (cf règle des pas 100%).

Partir de l'usage mais pas de la fin
------------------------------------

- top-down / bottom-up = bad.
	=> bottom-up : anticipe les besoins.
	=> top-down : interface quand il n'y a rien / système global interdépendant.

- modules/composants/widgets indépendants.
	- placeholders.
	- version brute/minimale.
		=> fonctionnel le plus tôt possible.
		=> version peaufinée + tard.
			=> incrémentale si le temps/temps restant.
			=> peut-être pas nécessaire ou le plus urgent/important.

- release train : release à des dates spécifiques.
    -> un sprint réservé à du hardening, intégration, etc ?

    - front up plan vs replanning/adapting
- plus il est précis, plus il sera faux.
    -> cf variance vs moyenne.

- high level backlog (ce qu'on veut faire dans les grandes lignes)
    - roadmaps (ordonner chronologiquement / par étapes)
        - milestone
    - release planning
        - une date aux grandes étapes du roadmap

### Refactor

=> dette technique : emprunter c'est pas mauvais en soit, mais il faut pouvoir rembourser.
    => e.g. proto/PoC/etc.

- il faut avancer, pas constamment réécrire.
	- pas plus 30% du temps.
		- en même temps qu'on modifie le code (boy scout rule)
		- ou si modifie API et on va utiliser (évite d'écrire du code avec l'ancienne API qui devra donc être réécrit)
	- early, often, but small (step by step)
	- éviter les "major rewrite".
		-> et si le cas
			-> tester de manière indépendant (ne pas casser)
			-> quand enfin intègre (donc casse), le faire quand on a le temps de finir.

#### Petites tâches

- comme refactoring, laisser du temps pour les petites tâches/détails afin de les éjecter du backlog.
/!\ on a dû temps pour quelques petites tâche de 10min, mais pas pour 100 tâches de 1h => plusieurs jours.
/!\ au "c'est un investissement, une fois que c'est fait on en sera débarassé".
	- retarde le reste
	- pas de garantie qu'on en sera débarassé ou que qq chose ne prendra pas sa place
	- le temps passé n'est pas garanti (peu prendre du retard)
		-> problématique si casse le système pendant son dev...
	=> est-ce réellement utile MAINTENANT (repousser) ?
		-> le laisser si dans son coin, que le reste marche.
		-> comme refactor, pas plus 30%


## Répartition des tâches

[S#56]
- Fast but do not hurry.
    => substanable pace (sur le long terme)

=> multi-task = bad (cost of switch context/se mettre dedans - encore plus si plan [multiples deadlines peu de marges car variance / moyenne => moins de variance, on peut se rattraper])

## Suivi des tâches ?

- stories ~= git issue ?

- issues
	- labels
	- milestones
	- views (~= filtres des issues ~backlog) [=boff]
- projects
	=> views (many possible)
		-> table (~= views)
		-> board (kanban)
		-> roadmap (gantt)

