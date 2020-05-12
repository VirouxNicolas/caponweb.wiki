# Justification des technologies utilisées en Backend

## 1. PHP

Nous avons choisi de travailler avec PHP car c’est un logiciel open source très réputé. C’est un des langages web le plus utilisé, ce qui veut dire qu’il y a également beaucoup de documentation à son propos sur le web. De plus, durant nos études nous avons eu un cours qui traitait ce langage, ce qui nous permit d'acquérir des bases.
Ce type de langage est facile à héberger, il est supporté par plusieurs types d’hébergement. Par exemple, nous avons décidé d’héberger notre site sur un VPS que nous avons configuré au préalable, cette technique était totalement en accord avec le fait de travailler avec ce langage.

## 2. MySQL 

En ce qui concerne notre base de données, nous avons pris la décision de travailler avec MySQL qui est un système de gestion de base de données relationnel (SGBDR). C’est un des SGBD le plus connu et le plus utilisé. Etant donnée qu’il est fort connu et fort utilisé, cela nous assure une certaine fiabilité et sécurité pour les données que nous stockerons dans son système.

## 3. API Rest

Afin de communiquer avec notre base de données dans le but de stocker, récupérer, modifier et supprimer les données qui se trouvent dans notre base de données MySQL, nous avons fait le choix de mettre en place une API Rest.
Les API Rest sont basées en HTTP et envoie des requêtes entre le client et le serveur ces requêtes sont :
* GET  
* POST
* PUT
* DELETE
* UPDATE

Nous avons choisi de travailler avec ce type d’API car nous sommes familier avec les requêtes HTTP ainsi que les réponses envoyées par le serveur en JSON. Nous aurions pu opter pour l’API SOAP qui n’est pas structurée et qui ressemble plus à un protocole. Nous n’avons pas opté pour cette technique car contrairement à Rest, les données sont envoyées sous-forme de XML, nous préférons travailler avec du JSON.

## 4. Curl 

Afin de communiquer et de traiter les données récupérées via nos APIs, nous avons utilisé la bibliothèque Curl qui signifie Client URL. Cette bibliothèque est la plus efficace et la plus utilisée pour la communication avec une API, c’est un outil multiplateforme et facile à utiliser. Grâce à elle nous avons pu récupérer les données renvoyées par nos APIs afin de les traiter pour ensuite les afficher en HTML.

## 5. Nginx

Nous avons dû choisir un serveur web, alors que nous aurions pu opter pour Apache, nous avons pris la décision de travailler avec Nginx. C’est un logiciel libre qui demande moins de ressources car, il est conçu pour utiliser le moins de mémoire possible. Il gère les requêtes web de manière asynchrone et événementielle, ce qui réduit l’utilisation de la mémoire. 