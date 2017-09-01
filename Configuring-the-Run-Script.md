### Configuring the *Run* Script
***
The run script, **lamps-run**, creates and runs containers from each of the downloaded images.  The containers that are created must be configured in the **lamps-run** script to set the run-time options.

1. Configure the **apache** (**Apache 2.2 + PHP-7**)

        docker run --rm --name=lamps -e $(id -u):LUID -e $(id -g):LGID -v /home/$(id -u -n):/scripts  earthwalksoftware/alpine-lamps

    docker run -d --name=apache --restart unless-stopped -p 80:80 -p 443:443 -v /media/docker/server/apache:/web  apache-php7:latest  

   Goto [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   **Options**
   
2. Configure the **apache-php5** (**Apache 2.2 + PHP 5**) container.