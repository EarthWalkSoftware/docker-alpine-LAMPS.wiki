### EarthWalkSoftware/LAMPS  
____  
#### Linux-Apache-Mariadb-Php-Subversion (LAMPS) in using [Alpine Linux](https://alpinelinux.org/) [docker](https://www.docker.com/) images

The purpose of the **earthwalksoftware/alpine-LAMPS** project is to provide a quick and reliable way to install **LAMPS** systems.  The plug-in architecture of [Docker](https://www.docker.com/) makes it possible to scale the installation to meet the needs of the user.

The alpine-LAMPS repository contains a group of shell scripts designed to install, setup and maintain a "latest" version of a LAMPS (Linux-Apache-MariaDB-Php-Subversion) server.  The following [docker](https://www.docker.com/)-based [Alpine Linux](https://alpinelinux.org/) images will be installed on a Linux host:

  - #### Apache 2.2 Web Server
    + from [nimmis/alpine-apache](https://hub.docker.com/r/nimmis/alpine-apache/)
  - #### MariaDB Database Server (a MySql spin)
    + from [nimmis/alpine-mariadb](https://hub.docker.com/r/nimmis/alpine-mariadb/)
  - #### PHP 7 or PHP 5 or both
    + from [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/)
    + from [nimmis/alpine-apache-php5](https://hub.docker.com/r/nimmis/alpine-apache-php5/)
  - #### Subversion Server (Apache2.2 + WebDAV + DAV-SVN)
    + from [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/)
  - #### phpMyAdmin
    + from [phpmyadmin/phpmyadmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin/)  

Scripts are provided to uninstall, tag, and remove docker images and scripts to run, start, restart and stop docker containers created from the docker images (refer to the section titled [What It Provides](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/What-It-Provides) for more details).

All of the docker images are well documented and maintained on [Docker Hub](hub.docker.com), with the source maintained on [GitHub](github.com).  

The use of [Alpine Linux](https://alpinelinux.org/) and [nimmis/alpine-micro](https://hub.docker.com/r/nimmis/alpine-micro/) containers keeps the docker image overhead to less than 600 MB.
***
Proceed to the next section titled [alpine-LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS) for an overview of **earthwalksoftware/alpine-LAMPS**.
***
