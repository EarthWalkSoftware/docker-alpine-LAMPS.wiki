____  

[Adding new fields&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/adding-fields)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Initializing LAMPS Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Initializing-containers)  
____  


### lamps-install - Creating the LAMPS Images.

The **lamps-install** script downloads (_docker pull_) each of the docker images required to build a **LAMPS** system.  The images are localized (_docker tag_) and the original images are removed (_docker rmi_).

    docker pull nimmis/alpine-micro:latest

    docker pull nimmis/alpine-apache-php7:latest
    docker tag  nimmis/alpine-apache-php7:latest apache-php7:latest
    docker rmi  nimmis/alpine-apache-php7:latest

    docker pull nimmis/alpine-apache-php5:latest
    docker tag  nimmis/alpine-apache-php5:latest apache-php5:latest
    docker rmi  nimmis/alpine-apache-php5:latest

    docker pull nimmis/alpine-mariadb:latest
    docker tag  nimmis/alpine-mariadb:latest mariadb:latest
    docker rmi  nimmis/alpine-mariadb:latest

    docker pull earthwalksoftware/alpine-svn:latest
    docker tag  earthwalksoftware/alpine-svn:latest apache-svn:latest
    docker rmi  earthwalksoftware/alpine-svn:latest

    docker pull phpmyadmin/phpmyadmin:latest
    docker tag  phpmyadmin/phpmyadmin:latest phpmyadmin:latest
    docker rmi  phpmyadmin/phpmyadmin:latest

____  

[Adding new fields&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/adding-fields)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==> Initializing LAMPS Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Initializing-containers)  
 
____  

