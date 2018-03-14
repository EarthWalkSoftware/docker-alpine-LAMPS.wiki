____  
[Configuration File&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuration-File)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-php5 Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-php5-Container)  

____  

### Configuring the _apache_ container (*Apache 2.2 + PHP-7*).  

The following command line is included in the lamp-run script to create and run the apache-php7 container

       docker run -d \ 
                  --name=apache \
                  --restart unless-stopped \
                  -p $LAMPS_APACHE_HTTP:80 \
                  -p $LAMPS_APACHE_HTTPS:443 \
                  -v $LAMPS_APACHE_WEB:/web  
              apache-php7:latest  

with variables provided by lamps.conf:

    LAMPS_APACHE_HTTP=80
    LAMPS_APACHE_HTTPS=443
    LAMPS_APACHE_WEB=${HOME}/public_html

Refer to [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **LAMPS_APACHE_HTTP**  
     Set the **http** port by mapping a *LAMPS_APACHE_HTTP* to *container port 80*

           -p $LAMPS_APACHE_HTTP:80  

     - In the command line above, *-p $LAMPS_APACHE_HTTP:80* maps the *docker host port LAMPS_APACHE_HTTP* to *container port 80*.  

   + **LAMPS_APACHE_HTTPS**  
     Set the **https** port by mapping a *LAMPS_APACHE_HTTPS* to *container port 443*

           -p $LAMPS_APACHE_HTTPS:443  

     - In the command line above, *-p $LAMPS_APACHE_HTTPS:443* maps the *docker host port LAMPS_APACHE_HTTPS* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to the *container volume /web*  

           -v /$LAMPS_APACHE_WEB:/web  

     - In the command line above, *-v $LAMPS_APACHE_WEB* maps the *docker-host-volume $LAMPS_APACHE_WEB* to *container volume /web*.  

____  

[Configuration File&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuration-File)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-php5 Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-php5-Container)  

____  
