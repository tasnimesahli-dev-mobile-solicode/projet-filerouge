# 8. Réalisation et tests

## État à l'issue du Sprint 0

Les éléments réalisés pendant le Sprint 0 sont :

- Documentation de cadrage, vision produit, empathie, personas, user flow, UI kit, architecture de données et Product Backlog.
- Maquette HTML responsive de la page d'accueil dans `docs/conception/maquettes/index.html` (catalogue, recherche, filtrage par catégorie, détails, demande, publication et connexion).
- Socle applicatif Laravel 13 dans `src/` avec configuration des deux environnements MySQL (`.env` et `.env.testing`).
- Route `/hello` (`HelloWorldController` + `resources/views/hello.blade.php`) et test fonctionnel PHPUnit `tests/Feature/HelloWorldTest.php`.

Les fonctionnalités métier (authentification complète, CRUD articles, demandes, administration) seront implémentées et testées à partir du Sprint 1.

## À renseigner pendant les sprints suivants

Pour chaque incrément, documenter les fonctionnalités livrées, les captures d'écran, les commandes de test exécutées, leurs résultats réels et les retours de la Sprint Review.
