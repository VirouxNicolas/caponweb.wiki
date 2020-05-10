# Présentation aspect sécurité (_Nicolas_)

Nous avons mis en place un logiciel qui se nomme Fail2Ban. Celui-ci est utile pour la prévention des intrusions. Nous l’avons utilisé afin qu’il nous envoie un mail à chaque fois qu’il bannit une IP qui a tenté plusieurs fois d’accéder à notre VPS.

Pour ce projet, nous avons utilisé des containers Docker afin de déployer les services dont nous nous sommes servis. Même si cette technique permet d’isoler les processus et ressources, tout ce qui tourne en root dans un container tournera également en root sur l’hôte. Les services que nous avons utilisés sont : Nginx ( utilisés sur le port 80 et aussi 443 afin de rendre le site en HTTPS) et Mysql (sur le port 3306). C’est pour cela que nous avons vérifié les vulnérabilités des images que nous avons installées, en les écrivant nous-même. Avec l’utilisation de containers Docker, nous avons veillé à séparer chacun de nos services en fonction de la sensibilité des données qu’il contient. 


Pour ce qui est de la sécurité de notre DNS, nous avons mis en place le protocole DNSSEC qui permet de gérer la protection de données et les enregistrement DNS. A propos de la sécurisation du web, nous avons configuré le certificat SSL pour le serveur Web, notre site est accessible en HTTPS.
