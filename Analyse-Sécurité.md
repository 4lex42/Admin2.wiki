# Biens à protéger

Voici les infrastructures à protégés dans le réseaux:

- La Base de donnée (MariaDB) : La base de données est souvent le plus important dans une entreprise. En effet, elle contient toutes les données privées de l'entreprise comme les informations clients, les transactions financières, les données de produits, etc. C'est un point essentiel à protégé car le  moindre problème tel que un vol ou une perte de données peut avoir de graves répercutions sur l'entreprise et sur les clients.

- Le serveur Web (Nginx) : Le serveur web est très important car il est utiliser pour héberger des sites et applications. Il permet ainsi une liaison entre l'entreprise et le client, garantissant la disponibilité des services. (Nginx est réputé pour sa fiabilité à gérer des charges élevées de manière efficace.)

- Le Service PHP : PHP prend en charge le contenu dynamique des pages web et est essentiel dans l'utilisation du site par les clients.  Un service PHP doit être stable et sécurisé pour exécuter des applications web complexes.

- Le Serveur Mail (Postfix) : Le serveur mail gère la communication électronique, ce qui est un des point principaux d'une entreprise. Il faut donc le sécurisé suffisamment pour ne pas mener à des pertes d'informations essentielles.

- Le DNS (Bind9) : Le DNS est important pour la résolution des nom de domaines en adresses IP mais a moins de conséquence sur les données importantes en cas de défaillance.

# Vulnérabitilités et Menaces

Voici les menaces possibles pour chaque biens du réseau. 

- La Base de données : La base de données peut subir des menaces venant de l'extérieur. Une de ses principales menaces est l'injection SQL. Ca consiste à exploiter les failles de sécurité des applications web pour injecter du code SQL malveillant. Cela peut leur permettre d'accéder, modifier ou supprimer des données.
Il y a également une menace des accès, c'est à dire lorsque l'attaquant cherche à obtenir les accès à la base de données. C'est pour cette raison qu'il faut donner les accès minimum possible aux utilisateurs. Enfin, il y a une possibilité d'attaque par déni de service en submergeant les ressources du serveur avec un trafic illégitime.

- Le serveur web : Le serveur web peut être sujet à des attaques si il n'est pas protégé, c'est pour cela qu'on doit le chiffrer en HTTPS grâce à un chiffrement TLS qui permet de garantir la sécurité des information lors du passage par le site.

- Le service PHP : Le service PHP peut être sensible aux failles de sécurité des sessions. En effet, si le service PHP n'est pas assez sécurisé, l'attaquant aura la possibilité de voler des identifiants de session.

- Le serveur mail : Les serveurs web ont beaucoup de vulnérabilitées utilisables par les personnes malveillantes. Ils existe le spam et le pishing qui ciblent la messagerie en envoyant des e-mails frauduleux depuis des serveurs compromis. Il existe également les attaques spoofing qui consistent à falsifier les en-têtes d'e-mails pour faire croire qu'ils viennent d'une source sans danger. Cela est utiliser pour contourner les sécurités contre le pishing et le spam. C'est pour ces raisons qu'il faut chiffrer les données des mail et mettre des anti-spams.

- Le DNS : Le DNS à une vulnérabilité appelée cache poisoning. Ca consiste à altérer les enregistrements de cache d'un serveur DNS avec de fausses information, entrainant le détournement de trafic web vers des sites malveillants. Le DNS est également sensible au DDOS, rendant ainsi les service DNS inaccessibles pour les utilisateurs.

# Évaluation des risques

# Contre-mesures

# Prévention et Réaction

# Évaluation et maintenance des Contre-mesures