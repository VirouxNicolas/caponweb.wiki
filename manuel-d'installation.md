En ce qui concerne l'installation, nous avons utilisé un VPS.
Sur le VPS, nous avons créé des containers Docker via nos Dockerfile.

Avant de commencer, nous avons hésité entre Apache et Nginx, nous avons fini par choisir Nginx comme serveur web pour gérer notre site.

Nous possédons 2 containers sur le VPS: 
- Nginx ( serveur web)
- BDD ( serveur base de données

**Installation du serveur Web**

commande pour lancer l'image docker:

  ` docker run --name nginx -p 80:80 -p 443:443 -v /home/nicolas/siteWeb:/usr/share/nginx/html:rw -d nginx `



les pages html de notre sites on été créé dans les sous dossier /www  Pour configurer, il faut d'abord se rendre dans le docker à l'aide de la commande:

  `  sudo docker exec -ti ngnix bash `

Ensuite, ouvrir la configuration avec nano ou vim  > sudo nano /etc/nginx/conf.d/default/conf

Et pour terminer, remplacer l'ancienne config par celle-ci dessous :

`server {`
        `listen [::]:80 default_server;`
        `listen 80 default_server;`
        `root /usr/share/nginx/html/www;`
        `index index.html index.htm index.php;`
           `location ~ \.php$ {`

                `try_files $uri =404;`
                `fastcgi_index index.php;`
                `fastcgi_pass unix:/var/run/php/php7.3-fpm.sock;`
                `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
                `include /etc/nginx/fastcgi_params;`
        `}`
`}`

Ensuite, pour le certificat HTTPS il suffit d'éxécuter les commandes suivantes : 
`-add-apt-repository ppa:certbot/certbot`
`- apt-get update`
`- apt-get install python-certbot-nginx`
`- nginx -t && nginx -s reload`
`- certbot --nginx -d test.caponweb.be `

Pour rendre le certificat de manière automatique 
`- crontab -e`
`- 0 12 * * * /usr/bin/certbot renew --quiet`


**Installation de la base de données**

On créée le container à l'aide de cette commande:

   ` sudo docker run --name=mysql -e MYSQL_ROOT_PASSWORD=XXX -d -p 3306:3306 mysql:latest`

Et pour lancer le container:

   ` sudo docker exec -ti mysql bash`


