# Liste des outils

 - docker info : Affiche les informations détaillées sur le docker utilisé. Utile pour diagnostiquer et analyser l’environnement docker facilement.
 - sudo iptables -L : Affiche la liste des règles du firewall actives sur le réseaux.
 - netstat -tuln : Affiche les connections actives TCP (-t) et UDP (-u) en mode liste (-l) avec les numéros de port et les adresses IP numérisées (-n).
 - tshark : Une alternative à 
Wireshark, permettant de capturer le traffic, les transmissions de paquets sur le réseau.

# Observation

Nous ne parvenions pas à accéder au swarm du vps que nous utilisons pour les TP, qui est notre vps principal. Il était écrit que le swarm n'était pas joignable et mettait trop de temps pour le joindre avec docker swarm join. 

![Capture d'écran 2024-05-12 124844](https://github.com/4lex42/Admin2/assets/147047219/3624583a-a4ea-432e-8e86-8f7c8a026074)

Comme vous pouvez le voir, il me dit qu'il met trop de temps pour joindre le réseau. Nous avons vérifié si le token était bon et il était correctement écrit

Nous avons donc fait un ```docker info``` afin de connaitre le status du swarm sur mon vps.

![Capture d'écran 2024-05-12 124905](https://github.com/4lex42/Admin2/assets/147047219/3bd3dbde-062d-4f51-87c7-37724067c0ef)

Il dit ici qu'il n'a pas réussi à joindre le vps principal.

# Identification

Nous avons vérifié si la machine sur laquelle était le cluster était bien en Swarm Manager, sans quoi nous ne pouvons pas rejoindre le cluster.

En effet, le vps que nous voulions rejoindre était bien Swarm Manager. Le problème ne résidait pas ici.

Nous avons donc voulu vérifier les connections réseau actives grâce à la commande:

```netstat -tuln```

![Capture d'écran 2024-05-12 131742](https://github.com/4lex42/Admin2/assets/147047219/d8fdfe9c-fcf9-43c2-963d-b7e9a98e3136)

Nous avons remarqué que il y avait une connexion tcp en ipv6 sur le port 2377/tcp qui correspond au port de base de docker swarm mais il n'y a pas de connexion en ipv4 sur ce port.

Nous avons également effectué une capture tshark pour vérifier les paquets échangés:


![image](https://github.com/4lex42/Admin2/assets/147057159/100179bf-0bc2-48cd-83f2-f1c302d57177)

Ces transmissions indiquent qu'il n'y a pas eu de réponse SYN/ACK en retour des tentatives de connexion, ce qui suggère que soit le port 2377 sur l'hôte de destination est fermé ou que le trafic est bloqué par un pare-feu sur cet hôte.

Nous avons voulu vérifier les ports ouverts grâce à la commande:

```sudo iptables -L```

![Capture d'écran 2024-05-12 124606](https://github.com/4lex42/Admin2/assets/147047219/be0224d9-5bf9-4519-a0ac-2a6fd00519c8)

# Résolution / Correction

Après avoir trouvé le problème, nous avons utilisé cette commande: 

```sudo ufw allow 2377/tcp```

Elle permet d'ajouter une règle qui ouvre le port 2377/tcp du firewall afin de laisser le docker swarm se connecter.
Maintenant, le port s'affiche au bon endroit avec la commande:

```sudo iptables -L```

![Capture d'écran 2024-05-12 124432](https://github.com/4lex42/Admin2/assets/147047219/496efb37-b97e-4119-b646-6d285017a77c)

De plus, il se connecte désormais au swarm et nous avons pu le confirmer grâce à la commande:

```docker info```

![Capture d'écran 2024-05-12 132100](https://github.com/4lex42/Admin2/assets/147047219/e2d0235d-586d-4b71-9f29-3e9378d2ba22)
