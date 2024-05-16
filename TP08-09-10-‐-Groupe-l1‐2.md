# TP8

Nous allons renforcer l'infrastructure en utilisant Docker Swarm. Il permettra de simplifier la gestion et la mise à l'échelle des services présent sur le VPS.
Docker swarm permet d'utiliser plusieurs VPS, machines pour former une seule entité. Cela permet à la charge d'être réparti entre ces machines et ainsi d'offrir une haute dipsonibilité des services.

## Docker Hub

### Dockerfile
Créer un compte sur la plateforme Docker Hub.

Construire une image docker sur le vps:

    FROM nginx:1.25.4

    COPY ./index.html /yasw/share/nginx/html/


build l'image:

    docker build -t yasw/mon-swarm:1.0.0 .

### Publier l'image
se connecter via le vps:

    docker login

push l'image:

    docker push yasw/mon-swarm:1.0.0

## Docker Swarm

### initialiser
Initialiser swarm sur le vps:

    docker swarm init

ATTENTION: Noter le token renvoyé par la commande car elle servira sur un autre vps pour rejoindre le cluster.

Commande pour rejoindre le cluster

    docker swarm join <token>

voir les infos docker:

![image](https://github.com/4lex42/Admin2/assets/147057159/b30febac-e2d7-4a22-a09c-9fe59816828d)

### Gestion des nodes

lister les nodes:

    docker node ls

Elle est utile dans notre cas pour lister tous les vps ayant rejoint le cluster.

Promouvoir ou rétrograder:

    docker node promote <node_id>
    docker node demote <node_id>

Les machines peuvent être worker ou manager. Seul la machine hôte est assignée en tant que master, les deux autres vps, machines sont assignées en tant que worker.

Mettre a jour la configuration:

    docker node update [OPTIONS] <node_id>

Elle est utile pour ajuster les paramètres d'un vps dans le cluster sans devoir le redémarrer.

Voir les taches en cours:

    docker node ps <node_id>

Elle liste toutes les services en cours sur un vps du cluster

### Docker Service
Les services dans docker swarm vont permettre de gérer les conteneurs

Créer un service:

    docker service create --name web -p 8080:80 --replicas 2 ywsq/mon-swarm:1.0.0

![image](https://github.com/4lex42/Admin2/assets/147057159/1370d35e-d468-4954-8a04-5fefff813912)


Mise a jour d'un service en cours:

    docker service update --image=<nouvelle_image> <service>

Gestion:

Quand on arrête un vps dans le cluster, les services de ce vps sont déployés sur d'autres vps du cluster pour maintenir une haute disponibilité. 

Si un service a un seul replica et qu'on arrête le vps sur lequel il tourne, le service s'arrêtera. 

### DNS ROUND ROBIN
Il permet de distribuer la charge entre les différents vps qui ont rejoint le cluster via le token.

Ajouter des Record de type A pour pour le FQDN et ce avec l'ip de chaque vps du cluster.
exemple:

    swarm        150     IN      A       54.37.10.172
    swarm        150     IN      A       54.37.10.111
    swarm        150     IN      A       54.37.12.14

# TP9

Nous allons améliorer les performances et la disponibilité de Woodytoys en utilisant Docker Swarm.

## Docker Stack
Il nous permet de déployer les applications distribuées sur le cluster swarm. Nous allons utiliser Docker Stack pour déployer Woodytoys.

### Adaptation docker-compose.yml
Adaptation du fichier docker-compose.yml (supprimer les parties spécifiques à Docker Compose, comme la section "build")
On a enlevé les "build" dans le docker-compose.yml car la partie "build" dans un fichier docker-compose.yml spécifie les instructions pour construire une image Docker à partir des fichiers sources présents localement. Donc, Docker accède aux fichiers locaux et les utilisent pour construire l'image. Mais dans le cas du Swarm, les fichiers nécessaires pour construire l'image ne sont pas présents sur toutes les machines du cluster. Aussi, chaque machine du cluster exécute plusieurs conteneurs et ils doivent être isolés les uns des autres, ce qui rend difficile l'accès aux fichiers utilisés pour construire l'image. De plus, construire une image sur chaque machine n'est pas nécessaire.

## Mise en place d'une cache
Mise en cache "cache aside" en utilisant Redis. Redis est une base de données clé-valeur en mémoire, rapide et efficace pour la mise en cache.

### Ajout du service Redis dans docker-compose.yml :

    redis:
    image: redis
    ports:
      - "6379:6379"
    networks:
      - woodytoys_network

On définit un network par lequel les conteneurs des différents services pourront se parler via ce réseau mais ils seront isolés du reste du réseau de l'hôte.

### Adaptation du fichier de code backend de Woodytoys (main.py) pour utiliser Redis comme cache:

    import redis

    r = redis.Redis(host='redis', port=6379, db=0)

    # Enregistre la value 'value' dans la clé 'key' pour une durée de 60 secondes
    r.setex('key', 60, 'value')

    # Récupère la valeur de 'key' (renvoie None si elle n'existe pas/plus)
    value = r.get('key')

## Deployer la stack

dans le répertoire où se trouve le fichier docker-compose.yml:

    docker stack deploy -c docker-compose.yml <stack>

## CDN
Un CDN (Content Delivery Network) peut améliorer les performances en distribuant le contenu sur des serveurs géographiquement répartis. Nous allons configurer un CDN pour Woodytoys en utilisant "gcore".