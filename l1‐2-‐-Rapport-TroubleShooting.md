Alex : Le docker swarm

# Liste des outils

 - docker info : Affiche les informations détaillées sur le docker utilisé. Utile pour diagnostiquer et analyser l’environnement docker facilement.
 - sudo iptables -L : Affiche la liste des règles du firewall actives sur le réseaux.
 - netstat -tuln : Affiche les connections actives TCP (-t) et UDP (-u) en mode liste (-l) avec les numéros de port et les adresses IP numérisées (-n).

# Observation

Je ne parvenais pas à accéder au swarm du vps que nous utilisons pour les TP, qui est notre vps principal. Il était écrit que le swarm n'était pas joignable et mettait trop de temps pour le joindre avec docker swarm join. 

![Capture d'écran 2024-05-12 124844](https://github.com/4lex42/Admin2/assets/147047219/3624583a-a4ea-432e-8e86-8f7c8a026074)

Comme vous pouvez le voir, il me dit qu'il met trop de temps pour joindre le réseau. J'ai vérifié si le token était bon et je l'avais correctement écrit

J'ai donc fait un ```docker info``` afin de connaitre le status du swarm sur mon vps.

![Capture d'écran 2024-05-12 124905](https://github.com/4lex42/Admin2/assets/147047219/3bd3dbde-062d-4f51-87c7-37724067c0ef)

Il dit ici qu'il n'a pas réussi à joindre le vps principal.

# Identification

J'ai vérifié si la machine sur laquelle était le cluster était bien en Swarm Manager, sans quoi je ne peux pas rejoindre le cluster.

En effet, le vps que je voulais rejoindre était bien Swarm Manager. Le problème ne résidait pas ici.

J'ai voulu vérifier les connections réseau actives grâce à la commande:

```netstat -tuln```

![Capture d'écran 2024-05-12 131742](https://github.com/4lex42/Admin2/assets/147047219/d8fdfe9c-fcf9-43c2-963d-b7e9a98e3136)

J'ai remarqué que il  y avait une connexion tcp en ipv6 sur le  port 2377/tcp qui correspond au port de base de docker swarm mais il n'y a pas de connexion en ipv4 sur ce port alors j'ai voulu vérifier les ports ouverts grâce à la commande:

```sudo iptables -L```

![Capture d'écran 2024-05-12 124606](https://github.com/4lex42/Admin2/assets/147047219/be0224d9-5bf9-4519-a0ac-2a6fd00519c8)

Après avoir trouvé où devrait être affiché la connexion tcp pour le docker swarm, j'ai trouvé qu'il n'était pas actif et que le firewall n'était donc pas ouvert pour ce port 2377/tcp.

# Résolution / Correction

Après avoir trouvé le problème, j'ai utilisé cette commande: 

```sudo ufw allow 2377/tcp```

Elle permet d'ajouter une règle qui ouvre le port 2377/tcp du firewall afin de laisser le docker swarm se connecter.
Maintenant, le port s'affiche au bon endroit avec la commande:

```sudo iptables -L```

![Capture d'écran 2024-05-12 124432](https://github.com/4lex42/Admin2/assets/147047219/496efb37-b97e-4119-b646-6d285017a77c)

De plus, il se connecte désormais au swarm et j'ai pû le confirmer grâce à la commande:

```docker info```

![Capture d'écran 2024-05-12 132100](https://github.com/4lex42/Admin2/assets/147047219/e2d0235d-586d-4b71-9f29-3e9378d2ba22)
