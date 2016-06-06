

# Apache

pour la création de notre serveur web Apache nous avons utilisé un dockerfile 

premièrement créer la hiérarchie suivante pour notre cas:
    
      myDockerfile
          mes-sites
                wt14.ephec-ti.be
                     public_html
                b2b.ephec-ti.be
                     public_html
                intranet.ephec-ti.be
                     public_html

              
          configuration

## Dockerfile

créer le dans le dossier myDockerfile

     FROM ubuntu:14.04
     EXPOSE 80
     RUN apt-get update && apt-get install apache2 -y //fait les update de Ubuntu et installe apache
     CMD /usr/sbin/apache2ctl -D FOREGROUND
     COPY mes-sites/ /var/www/  //on copie les fichier et dossier se trouvant dans mes-sites sur le container 
     COPY configuration/ /etc/apache2/sites-avaible/  //on copy les fichier se trouvant dans configuration sur le container  
     sudo chmod -R 755 /var/www   //on modifie les droits d'accès au dossier contenant les sites
     RUN sudo a2ensite wt14.ephec-ti.be.conf  //active le site
     RUN sudo a2ensite b2b.ephec-ti.be.conf   //active le site
     RUN sudo service apache2 restart  //restart apache pour mettre à jour la config
  
### Lancer le dockerfile du serveur apache

>sudo docker run -it -p 80:80 -d --name my-running-app my-apache2

***

### Créer le dockerfile du serveur apache 

>sudo docker build -t my-apache2 .  

***
## Configuration Apache

fichier a placer dans le dossier configuration 

### serveur b2b.wt14.ephec-ti.be

    <VirtualHost *:80>
         ServerAdmin Scuflaire.Thomas@live.be
         ServerName b2b.wt14.ephec-ti.be
         ServerAlias www.b2b.wt14.ephec-ti.be
         DocumentRoot /var/www/b2b.ephec-ti.be/public_html
         ErrorLog ${APACHE_LOG_DIR}/error.log
         CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

### Serveur www.wt14.ephec-ti.be

    <VirtualHost *:80>
         ServerAdmin Scuflaire.Thomas@live.be //adresse mail du server admin
         ServerName wt14.ephec-ti.be  // nom du serveur
         ServerAlias www.wt14.ephec-ti.be //
          DocumentRoot /var/www/wt14.ephec-ti.be/public_html
         ErrorLog ${APACHE_LOG_DIR}/error.log
         CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>


## page web

les page web sont à placer dans le dossier mes-sites dans un dossier public_html se situant dan un dossier portant le nom du servername du site

### page index.html du site www.wt14.ephec-ti.be
     
     <html>
	    <head>
		    <title> Accueil </title>
	    </head>
	    <body>
		     <h1> Vous êtes sur le site www.wt14.ephec-ti.be </h1>
		     <p> ce site fonctionne est hébergé sur un serveur apache 2 </p>
	    </body>
     </html>


### page index.html du site b2b.wt14.ephec-ti.be
      <html>
	    <head>
		    <title> Accueil </title>
	    </head>
	    <body>
		     <h1> Vous êtes sur le site b2b.wt14.ephec-ti.be </h1>
		     <p> ce site fonctionne est hébergé sur un serveur apache 2 </p>
	    </body>
     </html>




