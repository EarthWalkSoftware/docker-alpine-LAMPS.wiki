____  

[Initializing LAMPS Containers&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Initializing-containers)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Starting LAMPS Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Starting-containers)  
____  

### lamps-run - Running containers

The **lamps-run** script imports the configuration file (_/config/lamps.conf_) and applies the configuration to each of the LAMPS docker images to create custom containers.  

    docker run -d \
               --name=apache \
               --restart unless-stopped \
               -p $LAMPS_APACHE_HTTP:80 \
               -p $LAMPS_APACHE_HTTPS:443\
               -v $LAMPS_DATA/apache:/web \
           apache-php7:latest

    docker run -d \
               --name=apache-php5 \
               --restart unless-stopped \
               -p $LAMPS_APACHE_5_HTTP:80 \
               -p $LAMPS_APACHE_5_HTTPS:443 \
               -v $LAMPS_DATA/apache-php5:/web \
           apache-php5:latest

    docker run -d \
               --name=apache-svn \
               --restart unless-stopped \
               -p $LAMPS_SVN_HTTP:80 \
               -v $LAMPS_DATA/apache-svn/svn:/svn \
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

