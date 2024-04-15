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