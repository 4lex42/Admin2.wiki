# DNS
Ce wiki contient des instructions pour la configuration et l'implémentation des services DNS.
## Configuration de Docker
Pour démarrer un container Bind9 pour un serveur autoritaire, utilisation de la commande :
   `docker run
    -d
    --name=dns
    -p 53:53/udp
    -p 53:53/tcp
    internetsystemsconsortium/bind9:9.18`

Mappe les ports DNS du container sur les ports 53 du VPS.

# Configuration named.conf

        ;
    ; Fichier de zone pour l1-2.ephec-ti.be
    ;
    $ORIGIN l1-2.ephec-ti.be.
    $TTL 86400	; 1d
    @       IN      SOA     ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
                            2001062511	    ; Serial
                            21600	    ; Refresh (6h)
                            900		    ; Retry (15min)
                            604800	    ; Expire (1w)
                            86400	    ; Minimum TTL (1d)
                            )

    ; Définition des serveurs de noms
    @       IN      NS      ns.l1-2.ephec-ti.be.

    ; Définition des enregistrements A
    ns      IN      A       54.37.12.14
    www     IN      CNAME   ns
    blog    IN      CNAME   ns


## Test avec dig
dig @localhost www.google.com ne donne pas la même réponse que l'étape précédente:

    ; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @localhost www.google.com
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 46372
    ;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

# Configuration l1-2.zone

    ;
    ; Fichier de zone pour l1-2.ephec-ti.be
    ;
    $TTL 1h
    @       IN      SOA     ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
                            2024031601      ; Serial
                            3h              ; Refresh
                            1h              ; Retry
                            1w              ; Expire
                            1h              ; Minimum TTL
                            )

    ; Définition des serveurs de noms
    @       IN      NS      ns.l1-2.ephec-ti.be.

    ; Définition des enregistrements A
    ns      IN      A       54.37.12.14
    www     IN      CNAME   ns
    blog    IN      CNAME   ns
    github  IN      CNAME   https://github.com/4lex42/Admin2/

## Test avec dig
dig @localhost www.l1-2.ephec-ti.be donne une réponse correcte:

    ; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @localhost www.l1-2.ephec-ti.be
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15605
    ;; flags: qr aa rd; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1


Vérifier les fichiers de configuration et de zone avec named-checkconf et named-checkzone.
Si le processus Bind n’a pas démarré, le faire manuellement avec bind -g -u bind.
Consulter les logs depuis docker logs dns.