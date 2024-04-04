# WEB
Ce wiki contient des instructions pour la configuration et l'implémentation des services Web

# Configuration Dockerfile

    FROM nginx:latest
    COPY ./nginx.conf /etc/nginx/nginx.conf
    RUN update



# Configuration nginx.conf
Voici le fichier de configuration nginx pour notre premier site web :
```
events {
}
http {
        log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status "$request" $body_bytes_sent';
        access_log /dev/stdout log_per_virtualhost;

        server {
            listen          80;
            server_name     www.l1-2.ephec-ti.be;
            index           index.html;
            root            /var/www/html/www/;

            location ~* \.php$ {
                fastcgi_pass php:9000;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            }
        }
        server {
            listen          80;
            server_name     blog.l1-2.ephec-ti.be;
            index           index.html;
            root            /var/www/html/blog/;
        }
        server {
            listen          80;
            server_name     www.l1-2.ephec-ti.be.;
            return 301 https://$host$request_uri;
        }
        server {
            listen          443 ssl;
            server_name     www.l1-2.ephec-ti.be.;
            # emplacement de la clé privée et du certificat
}
```

# Installation de la base de données (DB)

Créez une base de données pour WoodyToys :
```
USE woodytoys;

CREATE TABLE products(
        id mediumint(8) unsigned NOT NULL auto_increment,
        name varchar(255) default NULL,
        price varchar(255) default NULL,
        PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products(name, price) VALUES
        ("Set de 100 cubes multicolores","50"),
        ("Yoyo","10"),
        ("Circuit de billes","75"),
        ("Arc à flèches","20"),
        ("Maison de poupées","150");
```

Exécutez ces commandes SQL sur votre serveur MariaDB :

    mysql -h mariadb -u root -pmypass < woodytoys.sql

# Configuration PHP
configurer notre serveur nginx pour exécuter un script PHP pour récupérer et afficher des données de notre db.

fichier Dockerfile :

    FROM php:8.3-fpm 
    RUN docker-php-ext-install mysqli

Créer l’image correspondante au Dockerfile.
Dans le répertoire contenant les fichiers HTML du virtualhost www, ajout de products.php :

```
<html>
<style>
        table,
        th,
        td {
                padding: 10px;
                border: 1px solid black;
                border-collapse: collapse;
        }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = getenv('MYSQL_DATABASE');
$dbuser = getenv('MYSQL_USER');
$dbpass = getenv('MYSQL_PASSWORD');
$dbhost = getenv('MYSQL_HOST');
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, name, price FROM products");
?>

<table>
<tr>
        <th>Numéro de produit</th>
        <th>Descriptif</th>
        <th>Prix</th>
</tr>

<?
while ($row = mysqli_fetch_array($result)) {
        printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>",$row[0],$row[1],$row[2]);
}
?>

</table>
</body>
</html>
```


Lancer le conteneur nginx et accéder à la page:

www.l1-2.ephec-ti.be/products.php pour afficher une liste des produits de votre catalogue.
Si il y a des problèmes, utiliser docker logs

fichier docker-compose.yaml :
```
version: '3'

services:
  web:
    image : nginx:latest
    container_name: web
    hostname : web
    depends_on:
      - php
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./html/:/var/www/html
    networks:
      - api
  db:
    image: mariadb
    container_name: db
    hostname: db
    environment:
      MYSQL_ROOT_PASSWORD: ${ROOT_PASS}
      MYSQL_DATABASE: ${DATABASE}
      MYSQL_USER: ${USER_DB}
      MYSQL_PASSWORD: ${USER_PASS}
    volumes:
      - ./db/sql:/docker-entrypoint-initdb.d
      - ./db/conf/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    networks:
      - db
  php:
    build: ./php
    image: php
    container_name: php
    hostname: php
    depends_on:
      - db
    environment:
      MYSQL_DATABASE: ${DATABASE}
      MYSQL_USER: ${PHP_USER}
      MYSQL_PASSWORD: ${PHP_PASS}
      MYSQL_HOST: ${PHP_HOST}
    volumes:
      - ./html:/var/www/html
    networks:
      - api
      - db
networks:
  api:
  db:
```
Explications :

Trois services sont définis : mariadb, php et web.
Le service mariadb utilise l'image MariaDB et définit un mot de passe
Le service php utilise un Dockerfile pour construire une image personnalisée avec PHP et le module MySQLi.
Le service web utilise l'image Nginx et monte les répertoires contenant les fichiers HTML et de configuration Nginx.
Un volume nommé backupdb est utilisé pour stocker les données de la base de données MariaDB de manière persistante.
En utilisant Docker Compose, démarrer tous les conteneurs avec une seule commande (docker-compose up).