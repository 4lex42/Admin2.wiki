![Diagramme de sécurité de réseau (1)](https://github.com/4lex42/Admin2/assets/147057159/e79d26ac-eaf7-4931-b543-959c245883db)


# Biens à protéger

Voici les infrastructures à protégés dans le réseaux:

- La Base de donnée (MariaDB) : La base de données est souvent le plus important dans une entreprise. En effet, elle contient toutes les données privées de l'entreprise comme les informations clients, les transactions financières, les données de produits, etc. C'est un point essentiel à protégé car le  moindre problème tel que un vol ou une perte de données peut avoir de graves répercutions sur l'entreprise et sur les clients.

- Le serveur Web (Nginx) : Le serveur web est très important car il est utiliser pour héberger des sites et applications. Il permet ainsi une liaison entre l'entreprise et le client, garantissant la disponibilité des services. (Nginx est réputé pour sa fiabilité à gérer des charges élevées de manière efficace.)

- Le Service PHP : PHP prend en charge le contenu dynamique des pages web et est essentiel dans l'utilisation du site par les clients.  Un service PHP doit être stable et sécurisé pour exécuter des applications web complexes.

- Le Serveur Mail (Postfix) : Le serveur mail gère la communication électronique, ce qui est un des point principaux d'une entreprise. Il faut donc le sécurisé suffisamment pour ne pas mener à des pertes d'informations essentielles.

- Le DNS (Bind9) : Le DNS est important pour la résolution des nom de domaines en adresses IP mais a moins de conséquence sur les données importantes en cas de défaillance.

# Vulnérabitilités et Menaces

Voici les menaces possibles pour chaque biens du réseau. 

- Le VPS : Le VPS peut être sujet à des attaques venant de personnes malveillantes. C'est pour cette raison que notre VPS contient des clés RSA à la place d'un mot de passe car on a désactivé le mot de passe pour la  connexion ssh. Cela réduit les risques d'un attaque par brute force car seul les utilisateurs en possession d'une clé privée peux y entrer. Malgré tout, il y a toujours des risque que l'on perde la clé privée.

- La Base de données : La base de données peut subir des menaces venant de l'extérieur. Une de ses principales menaces est l'injection SQL. Ça consiste à exploiter les failles de sécurité des applications web pour injecter du code SQL malveillant. Cela peut leur permettre d'accéder, modifier ou supprimer des données.
Il y a également une menace des accès, c'est à dire lorsque l'attaquant cherche à obtenir les accès à la base de données. C'est pour cette raison qu'il faut donner les accès minimum possible aux utilisateurs. Enfin, il y a une possibilité d'attaque par déni de service en submergeant les ressources du serveur avec un trafic illégitime.

- Le serveur web : Le serveur web peut être sujet à des attaques si il n'est pas protégé, c'est pour cela qu'on doit le chiffrer en HTTPS grâce à un chiffrement TLS qui permet de garantir la sécurité des information lors du passage par le site.

- Le service PHP : Le service PHP peut être sensible aux failles de sécurité des sessions. En effet, si le service PHP n'est pas assez sécurisé, l'attaquant aura la possibilité de voler des identifiants de session.

- Le serveur mail : Les serveurs web ont beaucoup de vulnérabilitées utilisables par les personnes malveillantes. Ils existe le spam et le pishing qui ciblent la messagerie en envoyant des e-mails frauduleux depuis des serveurs compromis. Il existe également les attaques spoofing qui consistent à falsifier les en-têtes d'e-mails pour faire croire qu'ils viennent d'une source sans danger. Cela est utiliser pour contourner les sécurités contre le pishing et le spam. C'est pour ces raisons qu'il faut chiffrer les données des mail et mettre des anti-spams.

- Le DNS : Le DNS à une vulnérabilité appelée cache poisoning. Ca consiste à altérer les enregistrements de cache d'un serveur DNS avec de fausses information, entrainant le détournement de trafic web vers des sites malveillants. Le DNS est également sensible au DDOS, rendant ainsi les service DNS inaccessibles pour les utilisateurs.

# Évaluation des risques
## DNS
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Empoisonnement du cache | Faible | Moyen | Moyen | DNSSEC |
| 2 | Usurpation du DNS | Faible | Moyen | Moyen | DNSSEC |
| 3 | DDOS | Faible | Fort | Moyen | Désactiver DNS récursif |

## Web
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Injection SQL | Faible | Fort | Moyen | Sécuriser les champs de requêtes |
| 2 | DDOS | Faible | Fort | Moyen | Backup des sites |

## Mail
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Man in the Middle | Moyen | Moyen | Moyen | TLS/SSL et S/MIME |
| 2 | Phishing | Moyen | Fort | Fort | DKIM et DMARC |
| 3 | Spam | Fort | Faible | Moyen | SPF |


# Contre-mesures
## hôte Docker

## DNS
### DNSSEC
Il ajoute une couche de sécurité supplémentaire en validant les réponses DNS à l'aide de signatures numériques. Pour ce faire, signer la zone avec des clés cryptographiques. Les résolveurs vérifieront ensuite ces signatures.


## WEB
### HTTPS
Le navigateur et le serveur web échangent des données cryptées à l'aide du protocole TLS. TLS est un certificat numérique qui permet de crypter les données. De plus si HTTPS n'est pas configuré, cela affichera un avertissement de sécurité aux visiteurs ce qui réduira le traffic et pénalisera le site au niveau des résultats de recherche.

### Moindre Privilège
Réduire le privilège d'un service afin que ce service puisse fonctionner avec seulement les privilèges nécessaires. Cela permet d'éviter qu'un service compromis permette d'exploiter le serveur. 

### Backup
Sauvegarder régulièrement l'état du site permet de rétablir l'état du site en cas d'attaques ou de perte des données.

### Pare-feu
Contrôle du traffic du serveur, les connexions non autorisées seront bloquées ce qui réduira l'exposition aux attaques.

### Mises à jour
Mettre à jour les services liés au serveur web afin d'avoir les dernières versions.


## Mail
### Man in the Middle
Utiliser les versions récentes de SSL/TLS. Sécuriser le serveur avec un certificat SSL et obtenir un certificat S/MIME afin de fournir un cryptage et des signatures numériques pour garantir la confidentialité, l'intégrité et l'authenticité des courriers.

### DKIM
Ajout d'une signature cryptée dans l'en tête des courriels qui va permettre aux destinataires de vérifier que le courriel provient de notre domaine et qu'il n'a pas été altéré pendant la transmission.

### Phishing
Mettre en place des contrôles afin de confirmer qui envoie quoi.
Configurer DKIM pour avoir une signature cryptée dans l'en tête des courriels qui va permettre aux destinataires de vérifier que le courriel provient de notre domaine et qu'il n'a pas été altéré pendant la transmission.

Configurer DMARC pour vérifier que le domaine de l'expéditeur est le sien et n'a pas été usurpée. DMARC utilise SPF et DKIM pour valider l'authenticité des courriels et DMARC permet aussi de mettre en place une politique de validation. La politique peut être: none,
quarantine ou reject.

### Spam
Filtrage de contenu pour bloquer les courriels et les expéditeurs considérés comme spam. Mettre à jour les filtres de spam.
Configurer SPF pour authentifier les courriels et empêcher les spammeurs d'envoyer des courriels au nom de domaine.

### Les personnes
Apprendre aux personnes à repérer les tentatives de phishing et de signaler les courriers dangereux. Mettre en place des simulations qui imitent des scénarios réels pour évaluer les niveaux de sensibilisation des personnes. Mettre à jour la formation des personnes selon les tendances, nouveautés. 

### Audits
Vérifier périodiquement les points suivants:
- les contrôles d'accès aux données sensibles du courriel en examinant les autorisations des utilisateurs
- les configurations sont dans les dernières versions
- les logs afin de détecter les modifications ou suppressions non autorisées.

# Prévention et Réaction

# Évaluation et maintenance des Contre-mesures