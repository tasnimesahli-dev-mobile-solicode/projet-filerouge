# 6. Architecture et données

Une architecture web monolithique est proposée afin de limiter la complexité du MVP. La proposition de stack (Laravel, PHP, MySQL et Blade) est une hypothèse et doit être validée par l'équipe avant l'implémentation.

Le modèle initial comprend `Utilisateur`, `Article`, `Categorie` et `Demande`. Le besoin initial décrit explicitement les trois premières tables tout en annonçant quatre tables principales; `Demande` est déduite du suivi fonctionnel demandé.

Une annonce est liée à son propriétaire et à une catégorie. Une demande relie l'étudiant demandeur à un article et porte un statut. Les mots de passe doivent être hachés; les autorisations doivent empêcher la modification d'une annonce par un autre utilisateur. Le modèle détaillé est décrit dans [l'architecture du projet](../../docs/architecture/README.md).
