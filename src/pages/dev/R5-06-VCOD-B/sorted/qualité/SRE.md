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