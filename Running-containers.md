____  

[Initializing LAMPS Containers&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Initializing-containers)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Starting LAMPS Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Starting-containers)  
____  

### lamps-run - Running containers

The **lamps-run** script imports the configuration file (_/config/lamps.conf_) and applies the configuration to each of the **LAMPS** docker images to create custom containers.  

All of the containers are created in _daemon_ mode, and are conditioned to automatically restart on each restart of the **LAMPS** docker host, unless the container has been explicitly stopped by the user (_docker stop_) or the container fails.

    docker run -d \
               --name=apache \
               --restart unless-stopped \
               -p $LAMPS_APACHE_HTTP:80 \
               -p $LAMPS_APACHE_HTTPS:443\
               -v $LAMPS_APACHE_WEB:/web \
           apache-php7:latest

    docker run -d \
               --name=apache-php5 \
               --restart unless-stopped \
               -p $LAMPS_APACHE_5_HTTP:80 \
               -p $LAMPS_APACHE_5_HTTPS:443 \
               -v $LAMPS_APACHE_5_WEB:/web \
           apache-php5:latest

    docker run -d \
               --name=apache-svn \
               --restart unless-stopped \
               -p $LAMPS_SVN_HTTP:80 \
               -v /data:/svn \
               -e SVN_REPO=$LAMPS_SVN_REPO \
               -e SVN_USER=$LAMPS_SVN_USER \
               -e SVN_PASS=$LAMPS_SVN_PASS \
               -e SVN_HTML=$LAMPS_SVN_HTML \
           apache-svn:latest

    docker run -d \
               --name=mariadb \
               --restart unless-stopped \
               -p $LAMPS_MARIADB:3306 \
               -e MARIADB_REMOTE_ROOT=$LAMPS_ROOT \
               -v $LAMPS_DATA/mariadb:/data \
           mariadb:latest

    docker run -d \
               --name phpmyadmin \
               --restart unless-stopped \
               --link mariadb:db \
               -p $LAMPS_PHPMYADMIN:80 \
               -e MYSQL_ROOT_PASSWORD=$LAMPS_ROOT_PASS \
           phpmyadmin:latest


____  

[Initializing LAMPS Containers&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Initializing-containers)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Starting LAMPS Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Starting-containers)  
____  

