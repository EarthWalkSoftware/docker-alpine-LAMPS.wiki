### THIS WIKI IS CURRENTLY UNDER DEVELOPMENT  
#### (2018-03-11).
***
#### LAMPS (Linux-Apache-Mariadb-Php-Subversion) in docker Alpine Linux images
____
The purpose of the **earthwalksoftware/alpine-LAMPS** project is to provide a quick and reliable way to install and deploy **LAMPS** systems.  The plug-in architecture of Docker makes it possible to scale the installation to meet the needs of the user.

The alpine-LAMPS repository contains a group of shell scripts designed to install, setup and maintain a "latest" version of a LAMPS (Linux-Apache-MariaDB-Php-Subversion) server.  The following docker-based Alpine Linux images will be installed in Docker on a Linux host:

<ul>
  <dl>
    <dt>Apache 2.2 Web Server</dt>
      <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-apache/">nimmis/alpine-apache</a></dd>
    <dt>MariaDB Database Server (a MySql spin)</dt>
      <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-mariadb/">nimmis/alpine-mariadb</a></dd>
    <dt>PHP 7 or PHP 5 or both</dt>
      <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-apache-php7/">nimmis/alpine-apache-php7</a></dd>
      <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-apache-php5/">nimmis/alpine-apache-php5</a></dd>
    <dt>Subversion Server (Apache2.2 + WebDAV + DAV-SVN)</dt>
      <dd>from <a href="https://hub.docker.com/r/earthwalksoftware/alpine-svn/">earthwalksoftware/alpine-svn</a><dd>
    <dt>phpMyAdmin</dt>
      <dd>from <a href="https://hub.docker.com/r/phpmyadmin/phpmyadmin/">phpmyadmin/phpmyadmin</a></dd>
  </dl>
</ul>  

All of these docker images are well documented and maintained on Docker Hub (hub.docker.com), with the source maintained on GitHub (github.com).  

The use of Alpine Linux and nimmis/alpine-micro containers (https://hub.docker.com/r/nimmis/alpine-micro/) keeps the docker image overhead to less than 600 MB.

____  

[NEXT&nbsp;&nbsp;==>  alpine-LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS)  
