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
  - Standardiser la méthode de serialisation des données (actuellement utilisés : JMS Serializer, interface \JsonSerializable, systèmes specifiques, etc.)
3. Refactoriser la gestion des traductions
4. Nettoyer les dépendances back-end
5. Stockage des logs : Permettre de stocker les logo dans une bd (NoSQL) spécifique à la place de la table de log (option)
6. Généraliser l'usage de UUIDs dans la plateforme (https://github.com/claroline/Distribution/issues/343)
7. Gestion envoie de mail : avec template voir https://mjml.io/

Faire des tickets : 
* Safari sur Ipad => problème de connection.
* Menu utilisateur calendrier nécessite d'être verouillé pour être visible.

# Fonctionnel

**Ressources:** 

*Supression de la ressource activité*

* quid de référentiel de compétence ? possibilité de le lier à tout type de ressource ? (voir avec steph)

*Généralités*

* Réorganisation du menu ressources + choix par admin des ressources créables ds les EA -> Possibiliter de créer des templates de listes de ressources (avec séparateurs). Chaque WS pourrait donc se voir attribuer une liste spécifique (organisation et contenu des ressources disponibles) différencier import et création de ressource
* Revoir la cohérence de l'affichage des ressources (cf les proporisiont de Philippe -> https://github.com/claroline/Distribution/issues?utf8=%E2%9C%93&q=Harmonisation)
* Remplacer le point rouge (NDLR ressource déjà accèdée ou non) par une mise en gras ou un icône plus clair. => Revoir l'ergonomie des ressources.

*Ressources particulières*

* Dans l'éditeur de texte l'import d'une ressource ne permet pas de stocker à la racine d'un WS. Normal ? (faire ticket)
* Fusionner collecticiel et évaluation (+ ! dossier cacher)
* Dans une chat room pouvoir déterminer début et fin de l'ouverture (disponibilité)
* Quid de la fonction inscrire des utilisateurs dans l'administation du chat ? Cf discussion avec Nico -> Avec le script d'inscription, la seule utilité de ce menu est d'associer une couleur à un utilisateur. Cette fonction devrait être accessible par l'utilisateur ( profil ? dans le chat ?)
* Implémenter les nouveaux types de question => outil de gestion dans l'administration pour limiter le nombre de type de question qui sont proposés au concepteurs d'exercices)

**Réorganisation de l'administration**

*Menu d'amnistration*
* Découpage du menu en 2 parties : Administration plateforme : technique et personnalisation  et gestion plateforme : organisationnelle et outils (pédagogique)+ gestion des droits d'accès par outil (déjà le cas) mais aussi par sous-menu.
* /Paramètres/Général bouton radio url portfolio (ticket TODO) -> problème d'affichage

*Gestion des users*
* Gestion des users ajouter colonne rôle + colonne orga + supprimer l'action "i"
* Modification des intitulés dans le menu gestion des users (exemple : importation/supression par lots , facettes ?)
* Dans importation par lot ajouter dans le cadre d'information que le fichier doit être codé en utf8 + préciser que toutes doivent être existante même si elles sont vides. 
* Import CSV d'utilisateurs simplifier le choix des méthodes ( création vs création et mise à jour) + mise à jour sur le code admin -> Choix du champ de référence ?
* Gestion des utilisateurs quid du menu déroulant avec la liste à cocher des rôles ? (ne fonctionne pas + difficile à comprendre) -> Ajout de rôle depuis le tableau mais suppression depuis le menu déroulant ?
* Gestion des "passages de classe" -> Peut-être une fonction changement dans l'import CSV qui supprime l'ancien groupe et ajoute le nouveau. Possibilité de changer également depuis la liste des users ?

*Gestion des widgets*
* Pouvoir choisir la visibilité du widget bureau et/ou WS -> widget actuellement uniquement accessibles dans les WS, il faudra pouvoir choisir quel profil peut les créer.
* Quid des widgets qui agrégent des infos persos (mes notes, mes formations) quand visible en anonyme -> Afficher un message du genre "pas d'affichage de données pour vous"

*Gestion des tags*
* Pouvoir éditer le nom du tag.

*Gestion des WS*

* Possibilités de classer les WS dans des catégories ou alors de pouvoir filtrer sur les tags lors d'une recherche.
* Gestion des utilisateurs / Gestion des ressources de l'espace personnel ??? -> possibilité de limiter les ressources à créer par les utilisateurs ? -> Pour le moment uniquement possible d'autoriser l'édition des droits.
http://claroline-master.travis-build.claroline.net/workspaces/tool/properties/25/tool/3/config

*Création d'un menu gestion des archives*
* Tag "archives" sur WS ou user-> retire des listes (donc non visible mais accessibles). Possibilité de cocher une case au niveau des listes/recherches pour inclure les archives + dans widget mes workspaces possibilité d'ajouter un onglets "archives"
* Gestion des rôles qui peuvent visualiser les archives.

*Layout Mail*
* Compléter /paramètres/layout/mail avec par exemple le mail de réinitialisation de mot de passe. 

*Gestion de l'apparence*
* Quid du thème d'une plateforme. Pourquoi avoir retiré le formulaire ? Ne pourrions-nous pas le remettre avec un formulaire. + réflexion sur le thème enfant (cf https://github.com/claroline/Distribution/issues/1336)


**Dashboard**

*Fonctionnalités*

* Traquer le temps : Prévoir de pouvoir traquer le temps passer par les utilisateurs dans les différentes ressources/outils de la plateforme

**Outils**

*Contacts*

* Intégration du chat : Intégrer le chat one to one avec visibilité de qui est présent et où

*Gestion des réservations*
* Changer le terme ressources.
* Calendrier des réservations -> affichage par defaut de la semaine plutôt que le mois. Ajouter la possibilité de définir heure de début et de fin du calendrier (limitation de la période des réservations)

*Banque de questions*
* Quand un utilisateur est supprimé,ses questions restent dans la plateforme mais n'ont plus de propriétaire et ne peuvent plus être éditées ni partagées. 


**TinyMCE**

* Quid de la gestion des médias (image, vidéo) utilisé dans les tinymce n'ayant pas d'apport pédagogique, pourrait-on simplifier ? -> Dans l'import (cf icône feuille) case à cocher ne pas importer dans les ressources (par défaut) qui cache le menu "import" et stock dans un dossier par défaut innaccessible aux users.
* Redondance entre icône "dossier" et "feuille" et le menu "insérer"
* Tableaux uniquement accessible en plein écran ! Possibilité de changer ça. 

**Charte graphique**
* Charte graphique : Essayer d'avoir un seul fonctionnement dans toute la plateforme (je dois enregistrer en fin de modification/enregistrement automatique après modif ; pour modifier/configurer un élément je clique dessus ou je clique sur le bouton modifier : exple http://claroline-master.travis-build.claroline.net/competencies/frameworks#)

**Espace personnel**
* Refonte de l'espace perso -> mise en évidence des outils. Supprimer le WS perso et ne garder que les outils et les ressources ?

# En réflexion

* Echelle d'évaluation (homogénéisation au sein de la plateforme (exo + eval, résultat, bulletin, tableau bord ...) ) => Même principe que la banque de questions ???
* Notifications : personnalisaton -> Déjà commencé.
