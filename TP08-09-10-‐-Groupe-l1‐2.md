# TP8

Nous allons renforcer l'infrastructure en utilisant Docker Swarm. Il permettra de simplifier la gestion et la mise à l'échelle des services présent sur le VPS.
Docker swarm permet d'utiliser plusieurs VPS, machines pour former une seule entité. Cela permet à la charge d'être réparti entre ces machines et ainsi d'offrir une haute dipsonibilité des services.

## Docker Hub

### Dockerfile
On a créé un compte sur la plateforme Docker Hub afin d'avoir un dépôt pour gérer et stocker les images Docker. On push nos images sur la plateforme Docker Hub afin de pull les images depuis nimporte quel noeud dans le Swarm.

D'abord on a construit une image docker sur le VPS:

    FROM nginx:1.25.4

    COPY ./index.html /yasw/share/nginx/html/


build l'image:

    docker build -t yasw/mon-swarm:1.0.0 .

### Publier l'image
Pour publier l'image sur son Docker Hub, il faut d'abord se connecter à son compte via le VPS:

    docker login

Ensuite on peut push l'image:

    docker push yasw/mon-swarm:1.0.0

## Docker Swarm

### initialiser
Initialiser Swarm sur le vps:

    docker swarm init

Remarque importante: On a noté le token renvoyé par la commande car elle servira sur un autre vps pour rejoindre le cluster.

Sur un autre VPS, on a tapé la commande suivante pour rejoindre le cluster. Le token correspond à celui renvoyé par la commande "docker swarm init".

    docker swarm join <token>

Infos docker:

En tapant la commande "docker info", on peut constater que le Swarm est actif et que le VPS est manager. Il a 1 manager et 3 nodes qui sont les VPS qui ont rejoint le cluster.

![image](https://github.com/4lex42/Admin2/assets/147057159/42f8c1c4-ab4c-4d60-8078-d07283ffd787)

### Gestion des nodes

On a ajouté 3 nodes dans notre cluster. Ces 3 nodes sont les suivants:

![image](https://github.com/4lex42/Admin2/assets/147057159/570cb210-e182-48f5-888d-cdf58e90340e)

Commande qui pourrait être intéressante pour promouvoir ou rétrograder:

    docker node promote <node_id>
    docker node demote <node_id>

Les machines peuvent être worker ou manager. Seul la machine hôte est assignée en tant que manager, les deux autres VPS, sont assignées en tant que worker.

Une autre commande intéressante pour voir les taches en cours:

    docker node ps <node_id>

Elle liste toutes les services en cours sur un VPS du cluster

### Docker Service
Les services dans Docker Swarm vont permettre de gérer le déploiement, la scalabilité des conteneurs.

Pour créer un service, il faut taper la commande suivante:

    docker service create --name web -p 8080:80 --replicas 3 votre_user/votre_image:version

On a créé un service web avec 3 réplicas afin que chaque nœud puisse héberger le service. Cette configuration permet d'avoir une scalabilité horizontale et une haute disponibilité, car on répartit la charge de travail sur plusieurs répliques.

![image](https://github.com/4lex42/Admin2/assets/147057159/1370d35e-d468-4954-8a04-5fefff813912)

Quand on arrête un VPS dans le cluster, ses services sont redéployés sur d'autres nœuds du cluster afin de maintenir une haute disponibilité. 
Si un service n'a qu'un seul réplicas et qu'on arrête le VPS sur lequel il est exécuté, le service sera interrompu. 

### DNS ROUND ROBIN
On a configuré le DNS Round Robin afin de distribuer la charge entre les différents VPS du cluster. On a ajouté des enregistrements de type A pour le FQDN en associant l'IP de chaque VPS du cluster.
Voici notre configuration:

    swarm        150     IN      A       54.37.10.172
    swarm        150     IN      A       54.37.10.111
    swarm        150     IN      A       54.37.12.14

Chaque requête DNS pour le FQDN "swarm" renverra l'une des adresses IP afin de répartir les connexions de manière égale entre les VPS.

# TP9

### Adaptation docker-compose.yml
On a enlevé les "build" dans le docker-compose.yml car la partie "build" dans un fichier docker-compose.yml spécifie les instructions pour construire une image Docker à partir des fichiers sources présents localement. De base, Docker accède aux fichiers locaux et les utilisent pour construire l'image. Mais dans notre cas, avec Swarm, les fichiers nécessaires pour construire l'image ne sont pas présents sur tous les nœuds du cluster. Aussi, chaque nœuds du cluster exécute plusieurs conteneurs et ils doivent être isolés les uns des autres, ce qui rend difficile l'accès aux fichiers utilisés pour construire l'image. De plus, construire une image sur chaque nœuds n'est pas nécessaire.
Voici un extrait de configuration dans le ficher docker-compose.yml:

![image](https://github.com/4lex42/Admin2/assets/147057159/1cbb3179-06b4-46d0-bf28-d2a700f34a2d)


## Mise en place d'une cache
On a utilisé Redis qui est une base de données clé-valeur en mémoire, rapide et efficace pour la mise en cache. Cela permet d'alléger la charge et les requêtes vers la base de données. En utilisant Redis avec le modèle cache aside, lorsqu'une requête est envoyée, le système vérifie d'abord si la donnée se trouve dans la cache. Si c'est la cas, la donnée est retournée à l'application sans devoir passer par la base de données.

### Ajout du service Redis dans docker-compose.yml :

Dans le fichier docker-compose.yml, on a ajouté la configuration suivante:

    redis:
    image: redis:alpine

L'image "redis:alpine" est l'image standard de redis disponible sur Docker Hub.

Voici une capture qui montre le temps de réponse d'une requête:
![image](https://github.com/4lex42/Admin2/assets/147057159/3735450d-2d5c-40cb-9cb8-de12153b2705)

On peut voir que le temps de réponse de la première requête est de 15 secondes, ce qui est plutôt long. La deuxième requête affiche un temps de réponse beaucoup plus court.
On peut en déduire que la première requête a directement interagi avec la base de données au vu du temps de réponse. Ensuite, on peut constater que le temps de réponse plus court correspond à l'interaction avec le cache. En conservant en cache les données, les données fréquentes sont à portée de l'application et évite de solliciter la base de données.


## CDN
Un CDN (Content Delivery Network) améliore les performances en distribuant le contenu sur une infrastructure de serveurs répartis géographiquement. Pour optimiser les performances, on a procédé à la configuration d'un CDN en utilisant Gcore. Gcore est une plateforme qui permet d'avoir une interface pour gérer cette configuration.

L'image qui suit montre une vue d'ensemble de la configuration. On voit que le CDN est actif avec le CNAME cdn.swarm.l1-2.ephec-ti.be

![image](https://github.com/4lex42/Admin2/assets/147057159/cd209312-1c16-46e0-a317-444a994db6b7)



![image](https://github.com/4lex42/Admin2/assets/147057159/e8e19f8a-2497-49cb-8cd6-9b38894181a7)

Ci-dessous, on peut voir la configuration du CDN qui utilise 3 serveurs pour fournir du contenu. Tous les serveurs sont actifs et peuvent donc être utilisés pour distribuer le contenu.

![image](https://github.com/4lex42/Admin2/assets/147057159/125b91fc-feaf-4f4e-8e4b-462997408021)

Voici une capture de l'analyse des performances:

![image](https://github.com/4lex42/Admin2/assets/147057159/522f305b-0a4b-44b8-86bb-a9dd645213d4)

On peut constater avec le temps de chargement que les ressources du site sont optimisées puisqu'elles se chargent très rapidement. Le CDN affecte positivement le chargement des ressources en réduisant la latence et le temps de réponse. Le chargement de la ressource qui est une image est de seulement 38.57 ms.

# TP10

## Microservices
Une architecture microservices permet d'améliorer la scalabilité et la résilience de notre application. En décomposant l'application en services indépendants, nous pouvons évoluer et nous adapter facilement aux variations de la demande. Nous pouvons également isoler les pannes pour ne pas interrompre la disponibilité.

Nous avons configuré notre serveur pour diriger les requêtes vers différents microservices basés sur les emplacements des API. Voici le fichier de configuration utilisé pour cette implémentation:

    limit_req_zone $binary_remote_addr zone=client_ip_10rs:1m rate=1r/s;
    limit_req_zone $http_apikey        zone=apikey_200rs:1m   rate=200r/s;

    server {
      listen 8080;

      location ^~ /api/products/ {
        proxy_pass http://api-2:5000;

        limit_req zone=client_ip_10rs;
        limit_req_status 429;
      }

      location /api {
        proxy_pass http://api-1:5000;
      }

      location / {
        proxy_pass http://front:80;

        # This limit has to stay because it's used to simulate a high traffic situation
        limit_rate 300k;
      }
    }

Nous avons défini des zones de limitation de requêtes pour contrôler le taux de requêtes acceptées par les services, réduisant ainsi les risques de surcharge.

client_ip_10rs: limite à 1 requête par seconde par adresse IP, stockée dans une zone de 1 Mo.

apikey_200rs: limite à 200 requêtes par secondes pour les clés API, stockées dans une zone de 1 Mo.

Les avantages de cette architecture sont qu'elle permet d'avoir une scalabilité horizontale et une haute disponibilité.
D'une par, en ajoutant plus de répliques de services, nous pouvons facilement évoluer pour gérer des charges de travail plus grandes.
d'autre part, la redondance des services assure que même en cas de panne d'une réplique, les autres peuvent continuer à traiter les requêtes.

## Message Broker

### RabbitMQ