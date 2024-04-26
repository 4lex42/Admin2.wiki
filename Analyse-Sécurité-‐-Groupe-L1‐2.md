# Schéma réseau
![Diagramme de sécurité de réseau (1)](https://github.com/4lex42/Admin2/assets/147057159/e79d26ac-eaf7-4931-b543-959c245883db)





# Évaluation des risques
## Hôte docker
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Force brute | Fort | Fort | Fort | Clés RSA, Fail2Ban |
| 2 | Compromission de compte | Faible | Fort | Moyen | Moindre privilège |

## DNS
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Empoisonnement du cache | Faible | Moyen | Moyen | DNSSEC, Désactiver DNS récursif |
| 2 | DDOS | Faible | Fort | Moyen | Désactiver DNS récursif |

## Web
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Man In The Middle | Moyen | Fort | Fort | HTTPS |
| 2 | Injection SQL | Faible | Fort | Moyen | Sécuriser les champs de requêtes |
| 3 | DDOS | Faible | Fort | Moyen | Backup des sites |


## Mail
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Man in the Middle | Moyen | Moyen | Moyen | TLS/SSL et S/MIME |
| 2 | Spam | Fort | Faible | Moyen | SPF |


# Contre-mesures
## hôte Docker
### Moindre Privilège
Réduire le privilège des utilisateurs aux services nécessaires afin que les services puisse fonctionner avec seulement les privilèges nécessaires. Cela permet d'éviter qu'un utilisateur compromis permette d'exploiter tout le serveur.

Exemple:

Si un utilisateur a pour rôle de vérifier les mails, il n'a aucun intérêt à avoir accès à la base de données du serveur. De ce fait, son compte sera limité à l'accès au service mail et n'aura pas le droit d'interagir avec la base de données. Cela permet de ne pas exposer la base de données à des attaques si son compte est compromis.

### Clés RSA
L'authentification par mot de passe peut être sujet à une attaque "force brute". C'est pourquoi l'authentification SSH par clés est optée.
Notre VPS contient des clés RSA à la place d'un mot de passe car nous avons désactivé le mot de passe pour la connexion SSH. Cela réduit les risques d'une attaque par force brute car cela fonctionne à l'aide d'une paire de clés. Pour ce faire, il faut générer une paire de clé, une publique et une privée. L'utilisateur doit garder la clé privée pour lui-même et envoyer la clé publique au serveur SSH qui la stockera.
Lors de la connexion au serveur distant, l'appareil de l'utilisateur fournit la clé privée que le serveur compare à la clé publique associée pour établir la connexion. Malgré tout, il y a toujours un risque de perte de la clé privée.

### Fail2Ban
Combiné à une authentification forte, Fail2Ban permet de limiter les attaques à répétition, ce qui est pertinent pour contrer les attaques par force brute. Il bloque automatiquement l'IP de l'attaquant si celui-ci échoue plusieurs tentatives de connexions. 
Il est possible de contrôler les paramètres de blocage en cas d'erreurs répétées.
Pour ce faire, aller dans le fichier de configuration /etc/fail2ban/ et y créer le fichier ssh.conf en y ajoutant les lignes suivantes:
    
    ignoreip = [IP]
    findtime = 3600
    bantime = 86400
    maxretry = 3

ignoreip: ignore le blocage de cette IP en cas d'erreurs répétées.

findtime: limite les logs à 3600 secondes (1 heure).

bantime: la durée du banissement à 86400 secondes (1 jour).

maxretry: le nombre d'essai avant le blocage de l'IP.

## DNS
### DNSSEC (DNS Security Extensions)
L'application de protocoles de sécurité tel que DNSSEC permet de protéger l'infrastructure DNS face aux attaques.
Le DNS a été conçu en 1980 lorsque Internet était beaucoup plus petit et la sécurité n'était pas une priorité dans sa conception.
DNSSEC ajoute une couche de sécurité supplémentaire en validant les réponses DNS à l'aide de signatures numériques. 
Le DNSSEC met en oeuvre une politique de signature numérique hiérarchique sur toutes les couches DNS, il crée une chaine de confiance qui va jusqu'à la racine. 
DNSSEC a un enregistrement nommé "Delegation Signer" (DS) pour permettre la chaine de confiance dans une zone parent à une zone enfant. Un opérateur de la zone hache la DNSKEY contenant la KSK publique et le donne à la zone parent pour qu'elle le publie en tant que DS.
Lorsqu'un résolveur se dirige vers une zone enfant, la zone parent fournit un enregistrement DS. A partir du DS, les résolveurs savent que la zone enfant est compatible DNSSEC. Pour vérifier la validité de la KSK publique de la zone enfant, le résolveur la vérifie en la hachant et en la comparant au DS du parent. Si le DS parent correspond au KSK publique de l'enfant, le résolveur peut faire confiance à tous les enregistrements de la zone enfant. C'est ainsi que se construit la chaine de confiance DNSSEC.  

### DNS récursif
Pour éviter une attaque de type DDOS, aller dans le fichier de configuration DNS named.conf et ajouter la ligne suivante dans les options de configuration globale du serveur:

    recursion no;

Cela permet d'éviter d'être vulnérable aux fausses requêtes et de submerger l’adresse IP avec un volume de trafic trop important pour être traité.

## WEB
### HTTPS
HTTPS permet de garantir la confidentialité des données. Les données transmises entre le navigateur et le serveur n'étant pas cryptées, elles peuvent être interceptées par une attaque du type Man In the Middle. Sans le protocole HTTPS, les mots de passe, coordonnées bancaire et informations personnelles sont exposées et vulnérables.
Les sites web HTTPS doivent obtenir un certificat auprès d'une autorité de certification (CA) indépendante.
Le navigateur et le serveur web échangent des données cryptées à l'aide du protocole TLS. TLS est un certificat numérique qui permet de crypter les données. De plus si HTTPS n'est pas configuré, cela affichera un avertissement de sécurité aux visiteurs ce qui réduira le trafic et pénalisera le site au niveau des résultats de recherche. 

### Backup
Sauvegarder régulièrement l'état du système permet de rétablir l'état en cas d'attaques ou de perte des données.
Une copie de l'état peut se faire sur une plateforme tel que github ou une alternative tel qu'un stockage externe. L'avantage du github est sa disponibilité et sa facilité d'accès puisqu'elle est gratuite et accessible n'importe où.

### Pare-feu
Contrôle du trafic du serveur, les connexions non autorisées seront bloquées ce qui réduira l'exposition aux attaques.
La mise en place d'un pare-feu UFW (Uncomplicated Firewall) est une solution simple pour sécuriser le réseau. Le pare-feu doit être configuré de tel sorte à autoriser les connexion SSH afin de le gérer à distance:

    sudo ufw allow ssh

Activer UFW:

    sudo ufw enable

Autoriser les connexions HTTP et HTTPS

    sudo ufw allow http

    sudo ufw allow https

Il existe de nombreux autres commandes afin de gérer UFW mais nous nous limitons à celles-ci.

### Mises à jour
Mettre à jour les services liés au serveur web afin d'avoir les dernières versions.
Les mises à jour permettent d'avoir les dernières mesures de sécurité permettant de contrer les vulnérabilités actuels.

## Mail
### Man in the Middle
Utiliser les versions récentes de SSL/TLS. Sécuriser le serveur avec un certificat SSL et obtenir un certificat S/MIME afin de fournir un cryptage et des signatures numériques pour garantir la confidentialité, l'intégrité et l'authenticité des courriers.

Configurer DMARC pour vérifier que le domaine de l'expéditeur est le sien et n'a pas été usurpée. DMARC utilise SPF et DKIM pour valider l'authenticité des courriels et DMARC permet aussi de mettre en place une politique de validation. La politique peut être: none,
quarantine ou reject.

### SPF
Filtrage de contenu pour bloquer les courriels et les expéditeurs considérés comme spam. Mettre à jour les filtres de spam.
Configurer SPF (Sender Policy Framework) pour authentifier les serveurs autorisés et empêcher les spammeurs d'envoyer des courriels au nom de domaine.
Cela est possible sur base d'un champ DNS de type TXT. Cela permet de vérifier si un serveur SMTP est autorisé à envoyer un mail pour ce domaine.

L'enregistement SPF doit comporter les éléments suivants:
- "v=spf1"

indique au serveur qu'il contient un enregistrement SPF. Chaque enregistrement SPF commence par ça.

- ip4:[IP]

Les adresses autorisées à envoyer des courriels.

- "include"

Domaine considéré comme autorisé.

- "-all"

Indique au serveur que les adresses qui ne figurent pas dans l'enregistrement SPF doivent être refusés.



exemple:

    example.com    3600    TXT    v=spf1 ip4:[IP] ip4:[IP] include: examplesender.email -all

### DMARC (Domain-based Message Authentification Reporting and Conformance)
DMARC permet d'indiquer aux serveurs de messagerie ce qu'ils doivent faire en cas d'échec de DKIM ou de SPF.
En fonction des instructions, les courriels sont soit marqués indésirables, rejetés, ou autorisés.
Les administrateurs de domaines reçoivent des rapport sur leur activité concernant les courriels qui les aident à adapter leur politique.


### Les personnes
Apprendre aux personnes à repérer les tentatives de phishing et de signaler les courriers dangereux. Mettre en place des simulations qui imitent des scénarios réels pour évaluer les niveaux de sensibilisation des personnes. Mettre à jour la formation des personnes selon les tendances, nouveautés. 

### Audits
Vérifier périodiquement les points suivants:
- les contrôles d'accès aux données sensibles du courriel en examinant les autorisations des utilisateurs
- les configurations sont dans les dernières versions
- les logs afin de détecter les modifications ou suppressions non autorisées.

# Gestion des risques résiduels et procédures de Détection / Réaction / Récupération

La cybersécurité est un domaine en constante évolution, confronté à des menaces de plus en plus sophistiquées. Pour assurer la protection des systèmes informatiques et le bon déroulement des activités, il est important de mettre en place des procédures rigoureuses de détection, réaction et récupération face aux incidents de sécurité.

## Détection

**Tests de sécurité réguliers :** 
Effectuer régulièrement des tests de pénétration et des audits de sécurité pour identifier et corriger les vulnérabilités potentielles dans les systèmes informatiques.

**Surveillance proactive :** 
Utiliser des outils de surveillance du réseau afin de repérer instantanément les activités suspectes et les comportements inhabituels.

## Réaction

**Plan de gestion des incidents :**
Établir un plan complet définissant chaque rôle et chaque infrastructure mise en place en spécifiant les étapes à suivre en cas d'incident de sécurité, permettant aux équipes d'intervention de s'organiser et d’opérer de manière efficace.

**Analyse des causes fondamentales :**
Procéder à une analyse approfondie à la suite de chaque incident, afin d'identifier les racines du problème et de mettre en place des ajustements dans les politiques de sécurité, visant à prévenir de futures failles.

## Récupération

**Sauvegardes régulières et tests :** 
Mettre en place une stratégie de sauvegarde fréquente des données critiques et tester régulièrement les sauvegardes pour garantir la capacité à restaurer rapidement les données en cas de perte ou de corruption.

**Plans de continuité des opérations :** 
Développer des plans détaillés pour assurer une reprise rapide et efficace des activités après un incident, réduisant ainsi les interruptions et les pertes financières.

## Théorie et Métriques Associées

Pour une gestion efficace des incidents de sécurité, deux métriques clés sont souvent utilisées :

- **RPO (Recovery Point Objective) :** Il s'agit de la durée maximale admissible de perte de données lors d'une panne, ce qui oriente la définition des politiques de sauvegarde.
  
- **RTO (Recovery Time Objective) :** C'est la durée maximale acceptable d'indisponibilité d'un système informatique. Elle englobe la détection, l'analyse, la réaction et la mise en œuvre des plans de secours jusqu'à la restauration complète des services.

# Amélioration continue

L'amélioration continue est une démarche essentielle pour une maintenance efficace et durable d'une infrastructure informatique.

## Étapes clés de l'amélioration continue :

- **Identification des domaines à améliorer** : Cette première étape consiste à examiner les processus existants pour identifier les zones de inefficacités ou les opportunités d'amélioration.
- **Collecte de données pertinentes** : Une fois les domaines à améliorer identifiés, il est crucial de recueillir des données pertinentes pour évaluer la situation actuelle de manière objective.
- **Analyse des données** : Les données collectées sont ensuite analysées pour identifier les problèmes sous-jacents, les tendances et les opportunités d'amélioration.
- **Proposition de solutions** : Sur la base de l'analyse des données, des solutions sont proposées pour résoudre les problèmes identifiés ou exploiter les opportunités d'amélioration.
- **Mise en œuvre des solutions** : Une fois les solutions définies, elles sont mises en œuvre de manière progressive et contrôlée dans les processus de l'entreprise.
- **Évaluation des résultats** : Enfin, les résultats de ces changements sont évalués pour mesurer leur efficacité et leur impact sur les performances globales du système.

## Les avantages de l'amélioration continue :

L'intégration de l'amélioration continue dans la culture d'entreprise présente de nombreux avantages :

- **Efficacité accrue** : Les processus optimisés permettent d'atteindre les objectifs plus efficacement.
- **Optimisation des coûts** : L'amélioration des processus peut réduire les coûts opérationnels.
- **Adaptabilité aux changements** : En restant constamment à l'écoute des évolutions dans le domaine informatique, les infrastructures peuvent s'adapter plus facilement aux changements technologiques.

En somme, l'amélioration continue est bien plus qu'une simple méthode : c'est une philosophie d'entreprise qui favorise l'innovation, l'efficacité et la croissance à long terme.

