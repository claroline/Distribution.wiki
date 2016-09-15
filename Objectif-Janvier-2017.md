Voici la liste des éléments à prendre en compte pour la stabilisation de la plateforme

# Code

1. Nettoyer les dépendances front-end
  - Achever la transition vers webpack
  - Passer à npm (https://github.com/claroline/Distribution/issues/1009)
  - Éliminer les dépendances superflues
  - Diminuer le poids des pages (chargement dynamique des assets, réduction de la taille des bundles générés par webpack, stratégie efficace pour le cache, etc.)
2. Normaliser l'API
  - Standardiser les patterns d'url et les formats de réponse (https://github.com/claroline/Distribution/issues/824)
  - Envisager une solution unique pour documenter et tester les APIs (https://github.com/claroline/Distribution/issues/824#issuecomment-231314758)
3. Refactoriser la gestion des traductions
4. Nettoyer les dépendances back-end
5. Stockage des logs : Permettre de stocker les logo dans une bd (NoSQL) spécifique à la place de la table de log (option)
6. Généraliser l'usage de UUIDs dans la plateforme (https://github.com/claroline/Distribution/issues/343)
7. Proposition : uniformiser les URLs et supprimer le nom des vendors (ex. innova_path).

# Fonctionnel

1. Supprimer la ressource de type activité
2. Refonte de l'administration
3. Traquer le temps : Prévoir de pouvoir traquer le temps passer par les utilisateurs dans les différentes ressources/outils de la plateforme
4. Intégration du chat : Intégrer le chat one to one avec visibilité de qui est présent et où
5. Quid de la gestion des médias (image, vidéo) utilisé dans les tinymce n'ayant pas d'apport pédagogique, pourrait-on simplifier ?
6. Import CSV d'utilisateurs simplifier le choix des méthodes ( création vs création et mise à jour)
7. Gestion des utilisateurs quid du menu déroulant avec la liste à cocher des rôles ? (ne fonctionne pas + difficile à comprendre)
8. Gestion des utilisateurs Gestion des ressources de l'espace personnel ??? -> possibilité de limiter les ressources à créer par les utilisateurs ?
9. Administration/Paramètres/Général bouton radio url portfolio (ticket TODO)
10. Administration / Inscription à des espaces d'activités : on a tendance à cliquer sur l'espace d'activité pour le sélectionner plutôt que d'utiliser la checkbox à droite + fonctionnalité d'inscription de marche pas (cf. ticket #1137)
11. Gestion des widgets : peu intuitif.
12. Widget résultat et badges : pourquoi pas dans le bureau ?
13. Gestion des Tags : pourquoi si je peux supprimer un tag, ne puis-je pas le remplacer (on peut imaginer que la gestion des tags, sert aussi à éliminer les tags trop proches et donc il faut pouvoir le remplacer) ?
14. Essayer d'avoir un seul fonctionnement dans toute la plateforme (je dois enregistrer en fin de modification/enregistrement automatique après modif ; pour modifier/configurer un élément je clique dessus ou je clique sur le bouton modifier : exple http://claroline-master.travis-build.claroline.net/competencies/frameworks#)
15. Fusionner collecticiel et évaluation (+ ! dossier cacher)
16. échelle d'évaluation (homogénéisation au sein de la plateforme (exo + eval, résultat, bulletin, tableau bord ...) )
17. Quid du cours ?
18. Réorganisation du menu ressources + choix par admin des ressources créables ds les EA.
19. Gestion des layouts de mails plateforme ( cf réinitialisation du mot de passe)
