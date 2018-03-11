### EarthWalkSoftware/LAMPS  
____  
#### Linux-Apache-Mariadb-Php-Subversion (LAMPS) using [Alpine Linux](https://alpinelinux.org/) [docker](https://www.docker.com/) images

The purpose of the **earthwalksoftware/alpine-LAMPS** project is to provide a quick and reliable way to install **LAMPS** systems.  The plug-in architecture of [Docker](https://www.docker.com/) makes it possible to scale the installation to meet the needs of the user.

The alpine-LAMPS repository contains shell scripts designed to install, setup and maintain a "latest" version of a LAMPS (Linux-Apache-MariaDB-Php-Subversion) server.  The following [docker](https://www.docker.com/)-based [Alpine Linux](https://alpinelinux.org/) images will be installed on a Linux host:

<ul>
<dl>
  <dt>Apache 2.2 Web Server</dt>
    <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-apache/">nimmis/alpine-apache</a></dd>
  <dt>MariaDB Database Server (a MySql spin)</dt>
    <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-mariadb/">nimmis/alpine-mariadb</a></dd>
  <dt>PHP 7 or PHP 5 or both</dt>
    <dd>from <a href="https://hub.docker.com/r/nimmis/alpine-apache-php7/">nimmis/alpine-apache-php7</a><br>  
        from <a href="https://hub.docker.com/r/nimmis/alpine-apache-php5/">nimmis/alpine-apache-php5</a>
    </dd>
  <dt>Subversion Server (Apache2.2 + WebDAV + DAV-SVN)</dt>
    <dd>from <a href="https://hub.docker.com/r/earthwalksoftware/alpine-svn/">earthwalksoftware/alpine-svn</a></dd>
  <dt>phpMyAdmin</dt>
    <dd>from <a href="https://hub.docker.com/r/phpmyadmin/phpmyadmin/">phpmyadmin/phpmyadmin</a></dd>
</dl>
</ul>

Scripts are provided to uninstall, tag, and remove docker images and scripts to run, start, restart and stop docker containers created from the docker images (refer to the section titled [alpine-LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS) for more details).

All of the docker images are well documented and maintained on [Docker Hub](hub.docker.com), with the source maintained on [GitHub](github.com).  

The use of [Alpine Linux](https://alpinelinux.org/) and [nimmis/alpine-micro](https://hub.docker.com/r/nimmis/alpine-micro/) containers keeps the docker image overhead to less than 600 MB.
***
Proceed to the next section titled [alpine-LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS) for an overview of **earthwalksoftware/alpine-LAMPS**.
***
[HOME](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/EarthWalkSoftware-LAMPS)  
[alpine-LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS)  
***
Setup LAMPS  
- [Installing LAMPS Images](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Images)
  + [Installed scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installed-LAMPS-Scripts)  
- [Configuring Containers](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuration-File)  
  + [Manually Configuring](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuring-the-Run-Script)
  + [Configuration File]()
  + [Adding Fields]()
***  
Running LAMPS  
- [Installing Images](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Scripts)
  + [Initialize Databases](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing,-Running-and-Controlling-LAMPS)  
- [Create & Run]( )  
- [Rebuild Containers]( )  
- [Start Containers]( )  
- [Restart Containers]( )  
- [Stop Containers]( )  
- [Remove Containers]( )

***  
Uninstalling LAMPS  
- [Uninstalling Images]( )
  + [Uninstall]( )

***  
[License](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/License)
