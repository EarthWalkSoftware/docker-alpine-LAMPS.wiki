____  

[phpmyadmin Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/phpmyadmin-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Creating LAMPS Images](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Creating-the-LAMPS-Images)  
____  

### Adding new fields to the lamps.conf file.  
The **lamps.conf** file does not exist inside the source for **earthwalksoftware/alpine-LAMPS**.  It is generated during _docker build_ from information in the **Dockerfile** by the **installLamps.sh** script.  

____  
#### Modifying the source


The environment variable defaults are defined in the **Dockerfile** source:  

    ENV LAMPS=/userbin \
        LCONFIG=/config \
        LDATA=/data \
        LAMPS_APACHE_HTTP=80 \
        LAMPS_APACHE_HTTPS=443 \
        LAMPS_APACHE_WEB=/data/apache-php7 \
        LAMPS_APACHE_5_HTTP=8080 \
        LAMPS_APACHE_5_HTTPS=8081 \
        LAMPS_APACHE_5_WEB=/data/apache-php5 \
        LAMPS_SVN_HTTP=90 \
        LAMPS_SVN_REPO="" \
        LAMPS_SVN_USER="" \
        LAMPS_SVN_PASS="" \
        LAMPS_SVN_HTML=/svn \
        LAMPS_MARIADB=3306 \
        LAMPS_MARIADB_USER=""  \
        LAMPS_MARIADB_PASS="" \
        LAMPS_MARIADB_DB="" \
        LAMPS_DB=db \
        LAMPS_ROOT=yes \
        LAMPS_ROOT_PASS="" \
        LAMPS_PHPMYADMIN=9000  


____  

[phpmyadmin Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/phpmyadmin-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Creating LAMPS Images](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Creating-the-LAMPS-Images)  
____  

