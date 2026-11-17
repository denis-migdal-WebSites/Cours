## Evolutions ou Gestion ?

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

## On veut conformité

[C#96]
- fonctionnelle
- règlementaires
- disponibilité
- interface
- performance
- sécurité
- ergonomie
- maintenabilité

[acceptation utilisateur ?]


Démarche qualité ?
=> e.g. bugs / retards / acceptance / etc.
- https://fr.wikipedia.org/wiki/Six_Sigma
- DMAIC » en anglais : Define, Measure, Analyse, Improve, Control
- les matrices de KANO ?
    -> tests dont tests de perf, de charge, etc.
        -> des tests qui ne sont pas dans ATP. (<= avant)
        -> mais aussi des indicateurs d'alerte/incident (<= pendant)
            -> logs doivent permettre de comprendre la situation.
    -> reproductibilité => déployé 1 fois ou 100x = identique.
    -> réduire la variance des résultats obs (e.g. latence)
    
## Observabilité

/!\ Monitoring
	-> ressource usages
	-> warning/errors (io/db/API failures)
	-> crash reports (+ relaunch -always alive-)
	-> "télémétrie" ? <= quelle pages consultées quand ??
	-> monitor abnormal events.
	~> construire les logs de sorte à faciliter les investigations
		-> formatted (e.g. JSON)
		-> Level
		-> Quand ? timestamp
		-> Quoi ?
		-> Contexte (e.g. session ID)
		=> envoyer à service externe pour enregistrer sur disque.
	~> avoir des outils pour visualiser efficacement les logs.

## Maintenance

[S#9]
Kanban : interrupt driven work (e.g. support)
    => agile pas idéal, car planifier impossible
    => mais pour communiquer sur l'état = bien (vs pour se répartir les tâches)
        => i.e. colonne en cours vs colonne responsabilité de dev 1 (todolist dev1).

=> inclure bugs ici ?

## Refactor

-> dette technique réserver un % du temps => paye petit à petit.
    -> technical debt backlog
