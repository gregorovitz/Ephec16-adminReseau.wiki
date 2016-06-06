# comment installer un serveur dns

installer Ubuntu 14.04 et ouvrir le port 53
>  sudo docker run -d -ti --name=dns  -p 53:53/udp -v /dns/conf:/etc/bind ubuntu /bin/bash

entrer dans le container
> sudo docker attach dns

faites les mise a jour de Ubuntu et installer bind

> apt-get update
> apt-get install bind9
> apt-get install dnsutils

mettez les fichier de config du dns dans le dossier du vps /dns/conf

pour ma par  j'ai mis  named.conf, named.conf.local , db.wt14.ephec-ti.be
 ## named.conf

le fichier named.conf contient seulement un lien vers le fichier named.conf.local

> include "/etc/bind/named.conf.local";

 ##named.conf.local

       zone " wt14.ephec-ti.be" IN{
       Type master;// utiliser pour dire que le dns est un dns maitre
       file "/etc/bind/db.wt14.ephec-ti.be";// lien vers le fichier de zone

##

