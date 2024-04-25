# Schéma réseau
![Diagramme de sécurité de réseau (1)](https://github.com/4lex42/Admin2/assets/147057159/e79d26ac-eaf7-4931-b543-959c245883db)


# Biens à protéger

Voici les infrastructures à protéger dans le réseau :

- Le VPS : Le VPS est très important et doit être fortement protégé. En effet, il contient les serveurs qui composent l'infrastructure du réseau (cf. Schéma Réseau). Le moindre problème avec le VPS pourrait avoir des répercussions sur tout le réseau ainsi que les serveurs qui le composent, car on peut accéder directement aux serveurs depuis le VPS.

- La base de données (MariaDB) : La base de données est souvent la plus importante dans une entreprise. En effet, elle contient toutes les données privées de l'entreprise comme les informations clients, les transactions financières, les données de produits, etc. C'est un point essentiel à protéger car le moindre problème tel qu'un vol ou une perte de données peut avoir de graves répercussions sur l'entreprise et sur les clients.

- Le serveur Web (Nginx) : Le serveur web est très important car il est utilisé pour héberger des sites et applications. Il permet ainsi une liaison entre l'entreprise et le client, garantissant la disponibilité des services. (Nginx est réputé pour sa fiabilité à gérer des charges élevées de manière efficace.)

- Le service PHP : PHP prend en charge le contenu dynamique des pages web et est essentiel dans l'utilisation du site par les clients. Un service PHP doit être stable et sécurisé pour exécuter des applications web complexes.

- Le serveur Mail (Postfix) : Le serveur mail gère la communication électronique, ce qui est l'un des points principaux d'une entreprise. Il faut donc le sécuriser suffisamment pour ne pas mener à des pertes d'informations essentielles.

- Le DNS (Bind9) : Le DNS est important pour la résolution des noms de domaine en adresses IP mais a moins de conséquences sur les données importantes en cas de défaillance.

# Vulnérabitilités et Menaces

Voici les menaces possibles pour chaque bien du réseau :

- Le VPS : Le VPS peut être sujet à des attaques de personnes malveillantes. C'est pour cette raison que notre VPS contient des clés RSA à la place d'un mot de passe car nous avons désactivé le mot de passe pour la connexion SSH. Cela réduit les risques d'une attaque par force brute car cela fonctionne à l'aide d'une paire de clés. Pour ce faire, il faut générer une paire de clé, une publique et une privée. L'utilisateur doit garder la clé privée pour lui-même et envoyer la clé publique au serveur SSH qui la stockera.
Lors de la connexion au serveur distant, l'appareil de l'utilisateur fournit la clé privée que le serveur compare à la clé publique associée pour établir la connexion. Malgré tout, il y a toujours un risque de perte de la clé privée.
La "compromission de compte", dans le cas où un des utilisateurs ayant un accès au VPS voit son compte compromis et qu'un attaquant utilise son compte pour manipuler le VPS, l'impact est très important. C'est pour cette raison qu'est appliqué le principe de "moindre privilège"; Chaque utilisateur doit être limité à ce dont il a besoin pour exercer ses responsabilités.

- La base de données : La base de données peut subir des menaces de l'extérieur. Une de ses principales menaces est l'injection SQL. Cela consiste à exploiter les failles de sécurité des applications web pour injecter du code SQL malveillant, ce qui peut permettre aux attaquants d'accéder, de modifier ou de supprimer des données. Il y a également une menace d'accès lorsque l'attaquant cherche à obtenir les accès à la base de données. C'est pour cette raison qu'il faut accorder les accès les plus restreints possibles aux utilisateurs. Enfin, il y a une possibilité d'attaque par déni de service en submergeant les ressources du serveur avec un trafic illégitime.

- Le serveur web : Le serveur web peut être sujet à des attaques s'il n'est pas protégé, c'est pourquoi nous devons le chiffrer en HTTPS grâce à un chiffrement TLS qui permet de garantir la sécurité des informations lors du passage par le site.

- Le service PHP : Le service PHP peut être sensible aux failles de sécurité des sessions. En effet, si le service PHP n'est pas suffisamment sécurisé, l'attaquant pourrait voler des identifiants de session.

- Le serveur mail : Les serveurs de messagerie ont de nombreuses vulnérabilités exploitées par des personnes malveillantes. Il existe le spam qui cible la messagerie en envoyant des e-mails frauduleux depuis des serveurs compromis. De ce fait, les risques sont doublés car il y a des spams entrants, qui peuvent par exemple contenir des programmes dangereux, ainsi que les spams sortants, qui peuvent être détectés par les fournisseurs de services Internet et bloquer notre adresse IP afin d'empêcher la diffusion de spam. Il existe également les attaques de spoofing qui consistent à falsifier les en-têtes d'e-mails pour faire croire qu'ils proviennent d'une source sûre, ce qui est utilisé pour contourner les mesures de sécurité contre et le spam. C'est pourquoi il est important de chiffrer les données des e-mails et de mettre en place des anti-spams.

- Le DNS : Le DNS a une vulnérabilité appelée "empoisonnement du cache" (cache poisoning) et également appelé "usurpation de DNS" (DNS spoofing). Cela consiste à altérer les enregistrements de cache d'un serveur DNS avec de fausses informations, entraînant le détournement du trafic web vers des sites malveillants.
Il n'existe généralement aucun moyen pour les résolveurs DNS de vérifier les données contenues dans leur cache, les informations erronées restent dans le cache jusqu'à l'expiration du TTL (Time to Live) ou jusqu'à ce qu'elles soient supprimées manuellement.
Le DNS est également sensible aux attaques par déni de service distribué (DDoS), rendant ainsi les services DNS inaccessibles pour les utilisateurs.
Dans un type d'attaque DDOS, un volume élevé de requêtes DNS est envoyé au serveur. L'attaquant envoie des requêtes à partir de sa propre adresse IP mais demande que les réponses soient transmises à la victime. A cela une technique appelée amplification peut être utilisée, dans laquelle, la demande usurpée demande une réponse très longue. La victime recevra un flot de réponses DNS longues et indésirables qui peuvent mettre hors service le serveur.

# Évaluation des risques
## Hôte docker
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Force brute | Fort | Fort | Fort | Clés RSA |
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

### Clés RSA
L'authentification par mot de passe peut être sujet à une attaque "force brute". C'est pourquoi l'authentification SSH par clés est optée.

## DNS
### DNSSEC
L'application de protocoles de sécurité tel que DNSSEC permet de protéger l'infrastructure DNS face aux attaques.
Il ajoute une couche de sécurité supplémentaire en validant les réponses DNS à l'aide de signatures numériques. Pour ce faire, signer la zone avec des clés cryptographiques. Les résolveurs vérifieront ensuite ces signatures.

### DNS récursif
Pour éviter une attaque de type DDOS, aller dans le fichier de configuration DNS named.conf et ajouter la ligne suivante dans les options de configuration globale du serveur:

    recursion no;

Cela permet d'éviter d'être vulnérable aux fausses requêtes et de submerger l’adresse IP avec un volume de trafic trop important pour être traité.

## WEB
### HTTPS
HTTPS permet de garantir la confidentialité des données. Les données transmises entre le navigateur et le serveur n'étant pas cryptées, elles peuvent être interceptées par une attaque du type Man In the Middle. Sans le protocole HTTPS, les mots de passe, coordonnées bancaire et informations personnelles sont exposées et vulnérables.
Le navigateur et le serveur web échangent des données cryptées à l'aide du protocole TLS. TLS est un certificat numérique qui permet de crypter les données. De plus si HTTPS n'est pas configuré, cela affichera un avertissement de sécurité aux visiteurs ce qui réduira le trafic et pénalisera le site au niveau des résultats de recherche. 

### Backup
Sauvegarder régulièrement l'état du site permet de rétablir l'état du site en cas d'attaques ou de perte des données.

### Pare-feu
Contrôle du trafic du serveur, les connexions non autorisées seront bloquées ce qui réduira l'exposition aux attaques.

### Mises à jour
Mettre à jour les services liés au serveur web afin d'avoir les dernières versions.


## Mail
### Man in the Middle
Utiliser les versions récentes de SSL/TLS. Sécuriser le serveur avec un certificat SSL et obtenir un certificat S/MIME afin de fournir un cryptage et des signatures numériques pour garantir la confidentialité, l'intégrité et l'authenticité des courriers.

### Phishing
Mettre en place des contrôles afin de confirmer qui envoie quoi.
Configurer DKIM pour avoir une signature cryptée dans l'en tête des courriels qui va permettre aux destinataires de vérifier que le courriel provient de notre domaine et qu'il n'a pas été altéré pendant la transmission.

Configurer DMARC pour vérifier que le domaine de l'expéditeur est le sien et n'a pas été usurpée. DMARC utilise SPF et DKIM pour valider l'authenticité des courriels et DMARC permet aussi de mettre en place une politique de validation. La politique peut être: none,
quarantine ou reject.

### Spam
Filtrage de contenu pour bloquer les courriels et les expéditeurs considérés comme spam. Mettre à jour les filtres de spam.
Configurer SPF (Sender Policy Framework) pour authentifier les serveurs autorisés et empêcher les spammeurs d'envoyer des courriels au nom de domaine.
Cela est possible sur base d'un champ DNS de type TXT. Cela permet de vérifier si un serveur SMTP est autorisé à envoyer un mail pour ce domaine.

L'enregistement SPF doit comporter les éléments suivants:
- "v=spf1"
- liste des adresses autorisées
- "include"
- "-all"
- "~all"

exemple:
    example.com    3600    IN    TXT    [serveurs autorisés]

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

