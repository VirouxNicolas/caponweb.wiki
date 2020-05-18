# Présentation aspect sécurité 

**Niveau Serveur**

Nous avons mis en place un logiciel qui se nomme Fail2Ban. Celui-ci est utile pour la prévention des intrusions. Nous l’avons utilisé afin qu’il nous envoie un mail à chaque fois qu’il bannit une IP qui a tenté plusieurs fois d’accéder à notre VPS.

Pour ce projet, nous avons utilisé des containers Docker afin de déployer les services dont nous nous sommes servis. Même si cette technique permet d’isoler les processus et ressources, tout ce qui tourne en root dans un container tournera également en root sur l’hôte. Les services que nous avons utilisés sont : Nginx ( utilisés sur le port 80 et aussi 443 afin de rendre le site en HTTPS) et Mysql (sur le port 3306). C’est pour cela que nous avons vérifié les vulnérabilités des images que nous avons installées, en les écrivant nous-même. Avec l’utilisation de containers Docker, nous avons veillé à séparer chacun de nos services en fonction de la sensibilité des données qu’il contient.


Pour ce qui est de la sécurité de notre DNS, nous avons mis en place le protocole DNSSEC qui permet de gérer la protection de données et les enregistrement DNS. A propos de la sécurisation du web, nous avons configuré le certificat SSL pour le serveur Web, notre site est accessible en HTTPS.

**Niveau Base de données**

En ce qui concerne la sécurité de la base de données, d’une part nous avons refusé l’accès en root afin de réduire les tentatives d’accès à la base de données. D’une autre part, nous avons crypté nos mots de passe en « MD5 ». Notre base de données est utilisée via un container Docker.

**Niveau Logiciel**

Pour notre api, nous comptons utiliser la technique HTTP Basic Authentication pour la sécuriser. Cela consiste à envoyer le login et le mot de passe dans l’entête de chaque requête. Nous allons utiliser le protocole HTTP en mode chiffré pour ne pas que le mot de passe soit en claire.

Pour les formulaires, nous ne faisons pas confiance à ce que l’utilisateur va introduire, c’est pour cela que nous utilisons “ htmlspecialchars “ pour chaque donnée récupéré via $_POST qui est une des fonctions globales de PHP.
Concernant PHP, nous utilisons la version 7 de PHP avec le module PHP-FPM-7.3 qui se trouve sur le VPS dans un container Nginx.
