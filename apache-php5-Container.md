[apache Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-svn Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)  

____   

### Configure the *apache-php5* container (*Apache 2.2 + PHP-5*).  

The following command line is included in the _lamp-run_ script to create and run the **apache-php5** container  

       docker run -d \
                  --name=apache-php5 \
                  --restart unless-stopped \
                  -p $LAMPS_APACHE_5_HTTP:80 \
                  -p $LAMPS_APACHE_5_HTTPS:443 \
                  -v $LAMPS_APACHE_5_WEB:/web  \
              apache-php5:latest  

with variables provided by lamps.conf:

    LAMPS_APACHE_5_HTTP=8080
    LAMPS_APACHE_5_HTTPS=8081
    LAMPS_APACHE_5_WEB=${HOME}/public_html_5


Refer to [nimmis/alpine-apache-php5](https://hub.docker.com/r/nimmis/alpine-apache-php5/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **LAMPS_APACHE_5_HTTP**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p $LAMPS_APACHE_5_HTTP:80  

     - In the command line above, *-p $LAMPS_APACHE_5_HTTP:80* maps the *docker host port LAMPS_APACHE_5_HTTP* to *container port 80*.  

   + **LAMPS_APACHE_5_HTTPS**  
     Set the **https** port by mapping a *docker host port* to *container port 443*

           -p $LAMPS_APACHE_5_HTTPS:443  

     - In the command line above, *-p $LAMPS_APACHE_5_HTTPS:443* maps the *docker host port LAMPS_APACHE_5_HTTPS* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to *container volume /web*

           -v $LAMPS_APACHE_5_WEB:/web  

     - In the command line above, *-v $LAMPS_APACHE_5_WEB* maps the *docker-host-volume $LAMPS_APACHE_5_WEB* to *container volume /web*.
____  

[apache Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-svn Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)  

