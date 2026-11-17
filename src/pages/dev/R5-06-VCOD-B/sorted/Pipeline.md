## Versions

- release candidate
	-> quand release, gardé legacy available (si problème sert de fallback)
		-> certains ont LTS (support = sécurité).

- versions (names) [-20260101@hash]
	+ incremental update.

## Pipeline dev (Cycle Dev puis Itératif => CI/CD)

- release (artefacts) + bots automatisations de trucs.
- fork/PR management.

- deploy strat need :
	- rollback
	- save and restore data
	- upgrade sans perte de uptime ou de données

- blue-green deployement
	-> 2 vers en //
	-> prépare la nouvelle version puis switch dessus.
	-> duplique les rq vers blue et green + compare DB pour voir les diff.
		=> sert de dernière phase de test.

- canary releasing, idem, mais switch progressif, small set of users first, puis de + en + grand
	-> peut servir pour du A/B testing.
	-> permet aussi de tester la montée en charge

- bug fix en prod
	-> do not panic and trust the process
	-> rollback possible
	-> si pas grave, pas urgent.

-> db
	-> version : 2 scripts
		-> roll-forward
		-> roll-back
	-> éviter le messaging via database
	-> 1 database par service (potentiellement partagé)
		-> quid clefs primaires/refs ?
	-> faire en sorte que l'app puisse fonctionner avec plusieurs version de la db (dé-coupler l'app et la DB).
		-> quid features dependant ? => disable ?
	=> mirror db
	=> procédures & views comme interface/couche d'abstraction.
	=> ~= gestion des deps.
	=> test with DB => use transactions and rollback
	=> test-specific data (requis par le test) vs Reference data (need to be here)
		=> we can share ref data => construire un dataset de test pas trop gros.
		=> acceptance test : pas forcément nécessaire d'annuler la transaction...


- git
    -> 1 branch per dev pipeline steps (merge = promote)
		-> hotfix => test first branch then apply to next branch
	-> 1 branch per devs (for commit that doesn't work.)
		-> release incomplete work mais les désactiver (comme cela tout le monde travail sur le même code).
				=> désactiver, e.g. exclure du build distribué.
			-> 1 branch per feature => merge dans le main => comme ça peut rollback ???
				=> ou tag le commit ???