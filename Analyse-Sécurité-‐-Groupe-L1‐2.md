# Étudiants (Auteurs)
- Laroy Alex (4lex42)
- Wasiq Yassa (ywsq)
- Lefevre Pierre-Louis (Kirato77)

# Schéma réseau
![Diagramme de sécurité de réseau (2)](https://github.com/4lex42/Admin2/assets/147057159/c399ff2b-39c8-41e5-967b-11136141ddf1)

Sur le schéma, l'accès au VPS via SSH nécessite l'utilisation du port 52667. La structure du réseau est conçue pour faciliter une communication sécurisée. L'accès a été limité aux seuls ports nécessaires, comme le port 52667 pour SSH, le 80 pour http et 443 pour https du serveur web. Cela renforce la sécurité en réduisant les points d'entrée pour les attaquants.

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

## VPS
### Force brute
Une attaque par force brute consiste à tester chaque combinaison de mot de passe possible afin de se connecter au service ciblé. Il s'agit d'une tactique de piratage très répandue pour avoir accès à un compte ou un système. Une attaque par force brute peut prendre quelques secondes voir plusieurs années selon la complexité du mot de passe. Il est fortement recommandé d'avoir un mot de passe robuste et unique pour différentes plateforme afin d'éviter l'accès non autorisé par force brute.
les différents types d'attaques par force brute:

- Attaque simple par force brute

L'attaquant tente de deviner manuellement le mot de passe.

- Attaque par dictionnaire

L'attaquant utilise une liste de dictionnaires de mots, phrases et de mot de passe courants.

- Attaque hybride

L'attaquant tente de deviner le mot de passe en combinant des mots populaires avec des caractères spéciaux ou des chiffres. (exemple: Bruxelles2024)

- Attaque par force brute inverse

L'attaquant choisit un mot de passe parmi une liste de mots de passes connus et tente de trouver un identifiant qui puisse avoir ce mot de passe comme accès.

- Attaque par identifiants piratés

Les utilisateurs utilisent souvent le même mot de passe sur différentes plateformes. Si les informations de connexion d'un utilisateur sont piratées, l'attaquant qui obtient ces informations va tenter d'utiliser ces informations afin de se connecter à d'autres plateformes.

### Compromission de compte
La "compromission de compte", dans le cas où un des utilisateurs ayant un accès au VPS voit son compte compromis et qu'un attaquant utilise son compte pour manipuler le VPS, l'impact est très important. C'est pour cette raison qu'est appliqué le principe de "moindre privilège"; Chaque utilisateur doit être limité à ce dont il a besoin pour exercer ses responsabilités.

### Ingénieurie sociale
L'ingénieurie sociale est une méthode d'attaque où des stratégies de manipulation sont mises en oeuvre afin de tromper la confiance d'un individu. Les attaques ne sont pas basés sur des concepts techniques mais ciblent directement une personne ou un groupe de personnes afin d'obtenir des informations confidentielles.

## La base de données 
La base de données peut subir des menaces de l'extérieur. Une de ses principales menaces est l'injection SQL. Cela consiste à exploiter les failles de sécurité des applications web pour injecter du code SQL malveillant, ce qui peut permettre aux attaquants d'accéder, de modifier ou de supprimer des données. Il y a également une menace d'accès lorsque l'attaquant cherche à obtenir les accès à la base de données. C'est pour cette raison qu'il faut accorder les accès les plus restreints possibles aux utilisateurs. Enfin, il y a une possibilité d'attaque par déni de service en submergeant les ressources du serveur avec un trafic illégitime.

## DNS
### Empoisonnement du cache
Le DNS a une vulnérabilité appelée "empoisonnement du cache" (cache poisoning) et également appelé "usurpation de DNS" (DNS spoofing). Cela consiste à altérer les enregistrements de cache d'un serveur DNS avec de fausses informations, entraînant le détournement du trafic web vers des sites malveillants.
Il n'existe généralement aucun moyen pour les résolveurs DNS de vérifier les données contenues dans leur cache, les informations erronées restent dans le cache jusqu'à l'expiration du TTL (Time to Live) ou jusqu'à ce qu'elles soient supprimées manuellement.

### DDOS
Le DNS est également sensible aux attaques par déni de service distribué (DDOS), rendant ainsi les services DNS inaccessibles pour les utilisateurs.
Dans un type d'attaque DDOS, un volume élevé de requêtes DNS est envoyé au serveur. L'attaquant envoie des requêtes à partir de sa propre adresse IP mais demande que les réponses soient transmises à la victime. A cela une technique appelée amplification peut être utilisée, dans laquelle, la demande usurpée demande une réponse très longue. La victime recevra un flot de réponses DNS longues et indésirables qui peuvent mettre hors service le serveur.

## WEB
### Injection SQL
La base de données peut subir des menaces de l'extérieur. Une de ses principales menaces est l'injection SQL. Cela consiste à exploiter les failles de sécurité des applications web pour injecter du code SQL malveillant, ce qui peut permettre aux attaquants d'accéder, de modifier ou de supprimer des données. Il y a également une menace d'accès lorsque l'attaquant cherche à obtenir les accès à la base de données. C'est pour cette raison qu'il faut accorder les accès les plus restreints possibles aux utilisateurs. Enfin, il y a une possibilité d'attaque par déni de service en submergeant les ressources du serveur avec un trafic illégitime.

### Confidentialité des données
Le protocole HTTP permet de transmettre les données des pages web pour qu'elles soient livrées au navigateur. Par contre, les données envoyées ne sont pas chiffrées et peuvent être interceptées et lues par un attaquant.
Si des données sensibles sont échangées, tel que des coordonnées bancaires, cela peut avoir un impact très néfaste.
Le serveur web peut être sujet à des attaques s'il n'est pas protégé, c'est pourquoi nous devons le chiffrer en HTTPS grâce à un chiffrement TLS qui permet de garantir la sécurité des informations lors du passage par le site.

### PHP
Le service PHP peut être sensible aux failles de sécurité des sessions. En effet, si le service PHP n'est pas suffisamment sécurisé, l'attaquant pourrait voler des identifiants de session.

## Mail
### Man In The Middle
Cette attaque se produit lorsqu'un attaquant intercepte et manipule les communications entre deux parties qui pensent qu'elles communiquent directement entre elles. L'attaquant peut ainsi écouter, modifier ou ajouter des données dans le mail, tout en restant invisible.

### Spam
Il existe le spam qui cible la messagerie en envoyant des e-mails frauduleux depuis des serveurs compromis. De ce fait, les risques sont doublés car il y a des spams entrants, qui peuvent par exemple contenir des programmes dangereux, ainsi que les spams sortants, qui peuvent être détectés par les fournisseurs de services Internet et bloquer notre adresse IP afin d'empêcher la diffusion de spam.

### Spoofing
Il existe également les attaques de spoofing qui consistent à falsifier les en-têtes d'e-mails pour faire croire qu'ils proviennent d'une source sûre, ce qui est utilisé pour contourner les mesures de sécurité contre et le spam. C'est pourquoi il est important de chiffrer les données des e-mails et de mettre en place des anti-spams.

### Ingénieurie sociale
L'ingénieurie sociale est une méthode d'attaque où des stratégies de manipulation sont mises en oeuvre afin de tromper la confiance d'un individu. Les attaques ne sont pas basés sur des concepts techniques mais ciblent directement une personne ou un groupe de personnes afin d'obtenir des informations confidentielles.

# Évaluation des risques
## Hôte docker
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Force brute | Fort | Fort | Fort | Clés RSA, Fail2Ban |
| 2 | Compromission de compte | Faible | Fort | Moyen | Moindre privilège |
| 3 | Ingénieurie sociale | Faible | Fort | Moyen | Formation, sensibilisation |

## DNS
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Empoisonnement du cache | Faible | Moyen | Moyen | DNSSEC, Désactiver DNS récursif |
| 2 | DDOS | Faible | Fort | Moyen | Désactiver DNS récursif |

## Web
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Man In The Middle | Moyen | Fort | Fort | HTTPS |
| 2 | Injection SQL | Faible | Fort | Moyen | Sécuriser les champs de requêtes, Pare-feu |
| 3 | DDOS | Faible | Fort | Moyen | Backup des sites |


## Mail
| # | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|--------|-------------|--------|--------|--------------|
| 1 | Man in the Middle | Moyen | Moyen | Moyen | TLS/SSL et S/MIME |
| 2 | Spam | Fort | Faible | Moyen | SPF |
| 3 | Ingénieurie sociale | Faible | Fort | Moyen | Formation, sensibilisation |
| 4 | Spoofing | Moyen | Fort | Fort | DMARC |

# Contre-mesures
## hôte Docker

### Sensibilisation des utilisateurs
Le maillon le plus faible d'un système sécurisé est l'humain.
Les utilisateurs peuvent être victime d’ingénierie sociale par les attaquants.
Les attaquants se basent sur des stratégies de manipulation sur des personnes afin d'obtenir des accès ou obtenir des informations confidentielles.
Apprendre aux personnes à repérer les tentatives de phishing et de signaler les courriers dangereux. Mettre en place des simulations qui imitent des scénarios réels pour évaluer les niveaux de sensibilisation des personnes. Mettre à jour la formation des personnes selon les tendances, nouveautés.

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

### Sécuriser les champs de requêtes
Utiliser les méthodes de requêtes appropriées en fonction des données à traiter, à envoyer à la base de données. Pour envoyer des données sensibles à la base de données, utilier des requêtes POST.
Les requêtes GET ne sont pas sécurisées car elle affiche les paramètres dans la barre d'adresse. Contrairement aux requêtes POST qui envoient les données via le corps de la requête HTTP.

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
En fonction des instructions de politique DMARC, les courriels sont soit marqués indésirables, rejetés, ou autorisés.

exemple:

    v=DMARC1; p=reject; pct= 100; rua=mailto:email@example.com

- v=DMARC1 

indique que l'enregistrement est DMARC.

- p=reject 

indique que les requêtes non authentifiées doivent être rejetées.

- pct=100 

indique que 100% des courriels non authentifiés doivent être rejetés.

- rua=mailto:[mail] 

indique l'adresse mail où les rapports doivent être envoyées.

Différentes valeurs de politique:

    p = none
Les courriels non authentifiés qui arrivent sur le serveur sont traités normalement, c'est à dire, ils ne sont pas rejeté mais au contraire, ils sont traités comme des courriels authentifiés.

    p = quarantine
Les courriels non authentifiés sont placés comme indésirables et considérés comme spam.

    p = reject
Les courriels non authentifiés sont rejetés.


DMARC permet aux administrateurs de domaines de recevoir des rapport sur leur activité concernant les courriels qui les aident à adapter leur politique. En fonction des rapports qu'ils reçoivent, ils peuvent décider de renforcer la politique de filtrage des courriels indésirables ou il peut alléger la politique si, par exemple, il voit que des courriels acceptables ont été rejetés.


### Sensibilisation des utilisateurs
Le maillon le plus faible d'un système sécurisé est l'humain.
Les utilisateurs peuvent être victime d’ingénierie sociale par les attaquants.
Les attaquants se basent sur des stratégies de manipulation sur des personnes afin d'obtenir des accès ou obtenir des informations confidentielles.
Apprendre aux personnes à repérer les tentatives de phishing et de signaler les courriers dangereux. Mettre en place des simulations qui imitent des scénarios réels pour évaluer les niveaux de sensibilisation des personnes. Mettre à jour la formation des personnes selon les tendances, nouveautés. 

### Audits
Vérifier périodiquement les points suivants:
- les contrôles d'accès aux données sensibles du courriel en examinant les autorisations des utilisateurs
- les configurations sont dans les dernières versions
- les logs afin de détecter les modifications ou suppressions non autorisées.

# Gestion des risques résiduels et procédures de Détection / Réaction / Récupération

L'infrastructure actuelle de notre réseau présente encore quelques menaces parmi celles citées plus haut dont leurs contre-mesures ne sont pas encore mises en place, ce qui la rend vulnérable aux attaques.

Pour gérer ce genre d’événements, il est important d'organiser et de prévoir un plan détaillé des procédures à appliquer en cas de problème pour assurer une continuité des services efficace. Le mécanisme de Détection / Réaction / Récupération est alors conseillé.

## Attaque DDoS (Distributed Denial of Service)

### Détection
Une attaque DDoS peut être repérée lorsque les services cessent de fonctionner.
Pour réduire le risque, on peut mettre en place un firewall tel que Fail2Ban pour limiter certaines connexions suspectes vers l'hôte (VPS).
Malheureusement, cette mesure ne permet pas d’empêcher complétement une attaque DDoS.

### Réaction
Il faut déterminer l'origine de l'attaque et agir en fonction.
Une attaque DDoS indique soit une compromission des données de l'hôte (VPS), soit une atteinte aux données du fournisseur d'hébergement. En conséquence, il est crucial de contacter le fournisseur pour signaler toute vulnérabilité potentielle et demander un renforcement de son infrastructure anti-DDoS.

### Récupération
Pour rétablir les services, il est recommandé de changer d'hôte serveur et/ou de fournisseur d'hébergement. Cela nécessitera de récupérer les configurations à partir d'une sauvegarde et de les adapter au nouvel hôte. Il sera intéressant aussi de passer en revue les règles du firewall pour s'assurer qu'elles sont bien à jour. 

# Maintenance à long terme

Pour garantir une qualité optimale et une une continuité efficace des services sur le long terme, il est primordial de mettre en place des techniques de surveillance ou même des processus automatisés pour assurer la stabilité de toute l'infrastructure réseau.

Voici quelques idées.

## Moindre Privilège
- Utilisation de scripts automatisés pour gérer les privilèges des utilisateurs.
- Configuration de systèmes de journalisation avancés pour détecter les changements suspects.

## Clés RSA
- Stockage sécurisé des clés RSA avec des politiques d'accès strictes.
- Surveillance automatisée de l'intégrité des clés RSA.

## Fail2Ban
- Surveillance des activités de blocage de Fail2Ban.
- Analyse automatisée des journaux pour ajuster les paramètres de blocage.

## DNSSEC
- Surveillance régulière de la validité des signatures DNSSEC.
- Sauvegardes régulières des clés DNSSEC pour restaurer l'intégrité.

## DNS récursif
- Surveillance automatisée des requêtes DNS entrantes.
- Alertes automatisées en cas de charge anormale sur le serveur DNS.

## HTTPS
- Renouvellement automatique des certificats SSL/TLS.
- Surveillance de la configuration TLS pour détecter les faiblesses potentielles.

## Backup
- Plan de sauvegarde complet avec automatisation.
- Tests réguliers de restauration pour garantir l'efficacité du plan.

## Sécuriser les champs de requêtes
- Validation rigoureuse des données côté serveur.
- Chiffrement des données sensibles lors de leur transmission.

## Pare-feu
- Configuration avancée du pare-feu pour limiter l'exposition aux attaques.
- Surveillance des journaux du pare-feu pour détecter les tentatives d'intrusion.

## Mises à jour
- Gestion centralisée des mises à jour avec des outils d'automatisation.
- Tests de compatibilité avant le déploiement en production.

## Man in the Middle
- Détection des attaques MITM avec des outils spécialisés.
- Utilisation de chiffrement de bout en bout pour les communications sensibles.

## SPF
- Automatisation de la configuration SPF pour prévenir le phishing.
- Surveillance des enregistrements SPF pour détecter les changements non autorisés.

## DMARC
- Configuration des rapports DMARC pour surveiller l'activité des courriels.
- Adoption progressive d'une politique DMARC pour renforcer la sécurité des courriels.

## Sensibilisation des utilisateurs
- Programme de sensibilisation continue à la sécurité.
- Simulations d'attaques pour évaluer la résilience des utilisateurs.

## Audits
- Audits réguliers de conformité pour garantir le respect des normes.
- Analyse régulière des journaux pour détecter les activités suspectes.

Ces approches combinées de surveillance automatisée, de sauvegardes régulières et de réponses rapides aux menaces contribueront à assurer la stabilité et la sécurité à long terme des systèmes mis en place.
