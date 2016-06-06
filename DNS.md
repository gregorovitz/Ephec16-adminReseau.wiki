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

## named.conf.local

       zone " wt14.ephec-ti.be" IN{
       Type master;// utiliser pour dire que le dns est un dns maitre
       file "/etc/bind/db.wt14.ephec-ti.be";// lien vers le fichier de zone

## db.wt14.ephec-t.be

le fichier db.wt14.ephec-ti.be contient le fichier de zone du dns

      ; BIND data file for local loopback interface 
      ; 
      $TTL    604800 
      @        IN     SOA      wt14.ephec-ti.be root.wt14.ephec-ti.be. ( 
                          2001122303 ; Numero 
                          28800      ; Refresh 
                          14400      ; Retry 
                          3600000    ; Expire 
                          604800 )       ; Negative Cache TTL 
     ; 
 
 
     @           IN      NS             ns1.wt14.ephec-ti.be. 
     ns1         IN      A              51.255.40.169 
                 IN      MX             mail.wt14.ephec-ti.be.
     mail        IN      A              51.255.40.169
     www         IN      A              51.255.40.78 
     b2b         IN      A              51.255.40.78
     intranet    IN      A              51.255.40.78 


