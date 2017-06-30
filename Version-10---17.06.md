# Support professionnel

La version 17.06 sera la première à bénéficier d'une offre de [support professionnel](https://www.claroline.com/offre_support.html) pour les institutions devant pouvoir garantir l'accessibilité et le bon fonctionnement de leur plateforme Claroline Connect avec des délais de réponses contractuels et des garanties de résolution de bug. Le [forum de support](http://forum.claroline.net/forum/11/category) communautaire est bien entendu toujours accessible.

* Simplification de l'outil de gestion d'incidents intégré à la plateforme
* Amélioration des messages d'erreur avec possibilité de création d'incidents 
* Possibilité de paramétrer un contrat de support professionnel permettant de remonter directement les incidents vers les équipes de claroline.com

# Amélioration de l'interface graphique

* Un nouveau système de gestion des thèmes plus souple à été mis en place
* Nous avons améliorez le responsive design du thème par défaut
* Le thème par défaut est plus moderne (pour le parcours et pour les exercices)
* Un système de pack d’icône permet de modifier les icônes par défaut des ressources
* TODO modification gestion des thèmes

# Barre d'action sur toutes les Ressources

[[release-notes/screenshots/barre-action.png]]

* Permet d'éditer directement au sein d'une ressources ses droits, status de publication et propriétés
* Permet de voir le statut de publication
* Permet de voir le type de droits de la ressource

# Gestion des organisations

* Possibilité de lier des espaces d'activités à des organisations
* Possibilité de lier des formations à des organisations
* Possibilité de fournir des coordonées gps pour localiser une organisation

# Support LTI

Le support de la norme LTI fait son apparition via une interface administration permettant d'ajouter des applications compatible avec la norme LTI et une ressource permettant d'utiliser ces applications aux seins des espaces d'activités.

# Authentification

* Ajout du support du mode d'authentification CAS
* Refonte de la gestion de l'authentification LDAP qui fonctionne désormais comme tous les types d'authentification externe.
* Possibilité de remplacer complètement l'authentification de la plateforme par une authentification externe (le bouton de login de la plateforme redirige directement vers l'authentification externe)

# Refonte de la gestion des modèles et des espaces d'activités

* Ajout de la gestion des modèles dans l'interface d'administration des espaces d'activité
* Possibilité d'éditer le modèle par défaut utilisé lors de la création d'un espace d'activité
* Possibilité d'éditer le modèle par défaut utilisé lors de la création des espaces personnel
* Modification du mode de création et de partage des modèles 
* Amélioration de l'interface de l'outil d'administration des espaces d'activités

[[release-notes/screenshots/ws-manager.png]]

# Traduction

* Finalisation de la traduction en néerlandais
* Début de la traduction en allemand et en italien
* Amélioration de la traduction espagnole

# Ressource questionnaire

* 4 nouveaux types de question : 
  * Ordonnancement : Déplacer des éléments (texte, image, son, vidéo, etc.) pour les mettre en ordre.
  * Vrai/faux : Choisir entre deux réponses : vrai / faux, oui / non ou toute autre paire personnalisée.
  * Tableau : Combler des lacunes dans un tableau. Il est possible de les compléter soit en rédigeant une zone de texte soit en choisissant l'élément dans une liste prédéfinie.
  * Sélection : Rechercher, choisir ou surligner des zones de texte.

* La possibilité d'ajouter du contenu texte/image/audio/vidéo au sein d'une étape
* La possibilité de préciser un objet de question, texte, image, vidéo ou son sur lequel porte la question
* Possibilité de rendre la page d’accueil optionnelle et d'avoir une page de fin de test : 

[[release-notes/screenshots/fin_de_questionnaire.png]]
* Gestion complète des écrans tactiles (tablette,...) pour tous les types de questions
* Possibilité d'avoir un score de questionnaire converti sur un score défini : 10, 20, 50, 100, etc.
* Export des résultats au format CSV.
* Docimologie
* Correction de bug : [liste](https://github.com/claroline/Distribution/issues?q=is%3Aissue+is%3Aclosed+label%3AExoBundle+milestone%3A17.06)

# Ressource parcours

* Refonte du thème par défaut du parcours
* Amélioration de la jauge permettant de suivre la progression dans le parcours
* Modification de l'apparence des ressources secondaires (affichage de l’icône de la ressource et du nom en liste en haut à droite)
* Nouveau Widget permettant de voir la liste des parcours d'un espace d'activité sous forme de slideshow
* Nouveau Widget permettant d'afficher la progression global sur l'ensemble des parcours de l'espace d'activité

# Ressource base de données
* Possibilité de créer des listes en cascade à trois niveaux. 
* Possibilité de télécharger les fiches au format pdf et donc de les imprimer.
* Ajout d'un système de notification pour suivre fiche par fiche les modifications ou les commentaires.
* Possibilité d'exporter la base de donnée au format Excel.
* Possibilité de partager une fiche pour donner le droit à d'autres utilisateurs de l'éditer.
* Possibilité de verrouiller des champs pour qu'ils ne soient plus modifiables lors de l'édition d'une fiche. 
* Implémentation de la fonction pour copier la ressource.
* Ajout d'un bouton pour vider la base de données.

# Nouvelle ressource Bibliographie
* La ressource permet de mettre une référence bibliographique permettant de stocker des informations sur un ouvrage (titre, auteur, ISBN, résumé, année de publication, éditeur, nombre de pages, imprimeur, langue, image de couverture). 
* Ces informations peuvent être automatiquement récupérées depuis l'API du service ISBNDB.com au moment de la création de la ressource.
* Les références bibliographiques d'un espace de travail (importables et exportables) sont affichables au sein d'un widget pour en dresser la liste.

# Divers
* Possibilité d'exporter et importer les sondages
* Possibilité d'exporter les logs pour un groupe
* Possibilité d'importer des groupes depuis une DB externe
* Dans le formulaire de création d'un utilisateur possibilité de l'inscrire directement à un groupe
* Gestion de l'ISO-8859-1, Windows-1252 et du ASCII en plus de l'UTF8 dans l'import csv
* Bouton pour copier les bons liens dans les pdf, image et vidéo
* L'export du suivi des espaces d'activités et des ressources en csv est possible
* La page de statistique de la plateforme ajoute des informations sur l'utilisation des widgets
* Possibilité de réaliser des actions différées (Cron)