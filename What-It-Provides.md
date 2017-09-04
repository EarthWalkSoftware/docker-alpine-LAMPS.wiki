### What It Provides
**alpine-LAMPS** is used to build a docker container to install the following *LAMPS* scripts on the docker container host, and then to end and remove itself (leaving only the **alpine-LAMPS** docker image). The following scripts to control and manage *LAMPS* images and containers are installed:
#### Utility Scripts
- #### lamps-install
   Download, create localized images, and remove the original images.
- #### lamps-pull
   Pull all *LAMPS* images to the docker host.
- #### lamps-rm
   Remove all *LAMPS* containers.
- #### lamps-rmi
   Remove all *LAMPS* images.
- #### lamps-rmpulls
   Remove all originally pulled (non-localized) *LAMPS* images.
- #### lamps-tag
   Localize all newly pulled *LAMPS* images.
- #### lamps-uninstall
   Stop and remove all *LAMPS* containers and images.

#### Control Scripts
- #### lamps-start
   Start all *LAMPS* containers
- #### lamps-stop
   Stop all running *LAMPS* containers.
- #### lamps-restart
   Restart all *LAMPS* containers
- #### lamps-run
   Run (create and start) all *LAMPS* containers in the proper sequence and with the proper options and environment variables.  Uses the following configuration file:
   + #### lamps-run-settings  

***
Proceed to the section titled [Installing the LAMPS Scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Scripts).
***
