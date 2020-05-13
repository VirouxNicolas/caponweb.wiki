# Liste des user stories

## Backlog
https://docs.google.com/document/d/1y1IdTNeMnzpW_mg0m6PwGJ-6Mem_aDzjl8z15hxGU8c/edit?usp=sharing

## 3 users story détaillées

### US_01: En tant que membre, j'aimerais pouvoir créer un article sur le site.

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/1.JPG)

Description:
* TS: Ajouter un bouton dropdown “News” dans la navbar contenant un bouton Créer une news.
* TS : Quand on clique sur “créer une news” une page s’ouvre avec le formulaire de création d’un article

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/2.png)

* TS: Ajouter un formulaire de création avec les champs nom de l’auteur, email, titre de l’article, message et la possibilité d’ajouter une image.
* TS: Dans le champs “nom de l’auteur”, “titre de l’article” vérifier que l’utilisateur entre bien une chaîne de caractère (string) vérification à la fois back-end et front-end 
* TS: Dans le champs “email”, utiliser la fonction (FILTER_VALIDATE_EMAIL)pour s’assurer que le membre entre bien une adresse email valable.vérification à la fois back-end et front-end 
* TS: Si champs image, obligez le membre à uploader que les images de type JPG, PNG.
* TS: en cas d’erreur, afficher un popup avec un message
* TS: insérer les données dans la base de données à l’aide d’une api rest
`/caponweb/api/apiHandler.php?action=addNew`

Si le formulaire est validé et la news insérée dans la DB, vide le formulaire et affiche un message “Votre news est bien crée, en attente de validation par l’administrateur”

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/3.JPG)

--------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------

## US_02: En tant que visiteur, j'aimerais pouvoir m’inscrire à une compétition afin de pouvoir y participer, organisée par le club caponweb
* TS: Avoir un onglet "Inscription compétition" dans la barre de navigation.

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/5.JPG)

* TS : quand le visiteur clique sur “inscription compétition”, il est dirigé vers un formulaire à remplir
* TS: Création du formulaire avec les champs suivants: Nom, prénom, nationalité, Senior/Junior, FAI Licence, Category, adresse mail, Banquet réservation et message

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/4.JPG)

* TS: Champs Nationalité: Afficher toutes les nationalités
* TS: Champs Senior/Junior: Afficher Senior/Junior
* TS: Dans les champs: nom, prénom s’assurer que l’utilisateur ne rentre que des chaînes de caractères (string)
* TS : Ajouter un bouton pour soumettre les données du formulaire.
* TS : Vérification des données introduites dans le champ mail
* TS: Mise en place d'un captcha pour vérifier la véracité de l'utilisateur
* TS: Si toutes les données sont valides,envoi du mail à l'administrateur du site
* TS: Mise en place de msmtp (Service de client SMTP) pour l'envoi et la réception des courriers électroniques
* TS: Création d'une adresse mail (contact.caponweb@gmail.com)
* TS: Configuration des paramètres SMTP (gmail) (port, username, serveur,password)
* TS: envoie des données du formulaire dans la table inscription_contest via l'API Rest (`http://51.75.126.61/api/apiHandler.php?action=addInscriptionContest`)
Validation de la US: Test de l’envoi d’un mail et de la réception de celui-ci à l’adresse mail suivante (contact.caponweb@gmail.com) 


![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/6.JPG)


----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# US_03: En tant que visiteur , j'aimerais pouvoir contacter l’administrateur du site en cas de question
* TS: Avoir un onglet "Contact" dans la barre de navigation.

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/7.JPG)

* TS : Redirection du client vers le formulaire de contact
* TS: Formulaire de contact contenant les champs: Nom, Prénom, adresse mail et message. 

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/8.JPG)

* TS : Ajouter un bouton pour soumettre les données du formulaire.
* TS : Envoi du mail à l'administrateur du site




