### Configuring the *Run* Script
***
The run script, **lamps-run**, creates and runs containers from each of the downloaded images.  The containers that are created must be configured in the **lamps-run** script to set the run-time options.

1. Configure the **apache** (**Apache 2.2 + PHP-7**)

        docker run -d --name=apache --restart unless-stopped -p 80:80 -p 443:443 -v /path-to-html-document:/web  apache-php7:latest  

   #### Goto [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
   Set the **http** port by mapping an external port (docker host) to the internal port (80)  

        -p *docker-host-port*:*container-port*

     - In the command line above, *-p 80:80* maps the *docker host port 80* to *container port 80*.  

   + **https Port**  
   Set the **https** port by mapping a docker host port to the container port 443  

        -p *docker-host-port*:*container-port*

     - In the command line above, *-p 443:443* maps the *docker host port 443* to *container port 443*.

   + **Volume**  
   Set the **Apache Document Volume** by mapping a docker host folder to *container volume*

        -v *docker-volume*:*container-volume*

     - In the command line above, *-v /path-to-html-document* maps the *docker volume /web* to *container volume /scripts*.

2. Configure the **apache** (**Apache 2.2 + PHP-7**)

        docker run -d --name=apache --restart unless-stopped -p 80:80 -p 443:443 -v /path-to-html-document:/web  apache-php7:latest  

   #### Goto [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   **http Port**  
   Set the **http** port by mapping an external port (docker host) to the internal port (80)  

        -p *docker-host-port*:*container-port*

   - In the command line above, *-p 80:80* maps the *docker host port 80* to *container port 80*.  

   **https Port**  
   Set the **https** port by mapping a docker host port to the container port 443  

        -p *docker-host-port*:*container-port*

   - In the command line above, *-p 443:443* maps the *docker host port 443* to *container port 443*.

   **Apache Document Volume**  
   Set the **Apache Document Volume** by mapping a docker host folder to *container volume*

        -v *docker-volume*:*container-volume*

   - In the command line above, *-v /path-to-html-document* maps the *docker volume /web* to *container volume /scripts*.

