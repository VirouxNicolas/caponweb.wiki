# Présentation architecture, fonctionnelent du site et techniques de déploiement (_Nicolas_)

## Architecture du site:

![creationArticle](https://github.com/VirouxNicolas/caponweb/blob/master/PicturesWiki/9.JPG)


## Fonctionnement du site:

En ce qui concerne le fonctionnement, nous disposons de plusieurs branches sur notre Github. 
Pour utiliser notre site en local il suffit de télécharger le fichier .zip dans la branche "nouvelle-api"


## Techniques de déploiement:


Notre site fonctionne grâce à un container appelé Nginx ( pour le serveur web) sur notre VPS.
Afin de s'y rendre plus facilement sur notre site grâce à nom de domaine, nous avons décidé de réutiliser le DNS de notre client. Notre base de données est également sur notre VPS grâce à un container appelé BDD.