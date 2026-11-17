[C] : support cherier
[S] : essential scrum

## Cycles de dev

[C#49-68] : cycles de dev ?

### Cascade

1. Cycle en cascade :
- étapes successives, comme en bâtiments : on ne construit pas le toit avant les fondations... enfin... pas toujours...
- tests/validation à la fin de chaques phases

- Étapes:
    - Faisabilité : go/no go / doc: avant projet
    - Conception : validation / doc : specs fonctionelles / techniques (2 étapes)
    - Réalisation : tests : composant.
    - Déploiement : vérifications

En pratique réalité boff...

[S#29] : waterfall
    -> (plan based :)
        -> quand : well defined, predictable, no changes in besoins.
        -> défault : décisions précoces sans tout savoir / pas basé sur la pratique + on peut se tromper.
        => exploring : proto / PoC

### Cycle en V

Cycle en V, importance des tests.

Expr. du besoin -> recette utilisateur
Conception générale -> recette fonctionnelle
Conception architecture -> test intégration
Conception détaillée -> tests unitaires
Réalisation.

-> comment évaluer = tests [C#85]
    - test recette utilisateur <= besoin
    - test recette fonctionnelle <= conception générale.
    - test d'intégration (ça rentre dans le SI ?)
    - test unitaires.

-> cascade puis remonte.

- Opérationnel / Conceptuel / Architectural / descriptif / Physique.

### Cycle W

Motivation:
- Utilisateur/MOA/MOE
- Mais... effet tunnel.

Utilisateur voit début et la fin -> donc si un problème coûte cher.
E.g. mauvaise formulation/compréhension des specs.

Si tunnel long (des années), besoin peut avoir évolué.
-> peut de marge de manoeuvre pour modifier, on est déjà à la fin du projet.
Budget consommé, plus de temps.

Cycle en W : 2 cycles en V, pour établir un prototype/PoC.
Coûteux, on peut se contenter de maquettes statiques/description IHM.
