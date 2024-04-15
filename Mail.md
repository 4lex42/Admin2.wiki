# Configuration DNS
## Record MX et Record A
            IN    MX    10    mail.l1-2.ephec-ti.be.
    mail    IN    A     [IP]

# Vérification de la config DNS
Commande: dig mail.l1-2.ephec-ti.be

![Capture d'écran 2024-04-14 232757](https://github.com/4lex42/Admin2/assets/147057159/84bb3787-c5f4-4602-908f-efa0b208c654)

Conclusion: 1 Answer, la configuration DNS du serveur mail est fonctionnelle

# Configuration adresse mail
## Creation d'une adresse mail
    docker exec -it setup email add user@l1-2.ephec-ti.be
## Ajout d'un alias à une adresse mail
    docker exec -it mail setup alias add postmaster@l1-2.ephec-ti.be user@l1-2.ephec-ti.be
## Validation SPF
Ajouter dans le fichier de zone DNS la commande suivante

    example.com. IN TXT "v=spf1 mx -all"
## Génerer une signature DKIM
    docker exec -it mail setup config dkim
les clés seront disponibles dans le répertoire config/dkim

Le RR TXT se trouve dans le fichier de zone DNS.

## Filtrage de spam
dans le fichier mailserver configurer la variable suivante à 1

    ENABLE_SPAMASSASSIN = 1