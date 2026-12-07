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