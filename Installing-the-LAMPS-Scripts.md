### Installing the LAMPS Scripts
***
The **alpine-lamps** container can be downloaded and installed in the user's home folder (at **/home/user-name/bin**) with the following command:

    docker run --rm --name=lamps -e $(id -u):LUID -e $(id -g):LGID -v /home/$(id -u -n):/scripts  earthwalksoftware/alpine-lamps  

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts in the user's **bin** folder of the indicated location (/home/*user-name*/bin).

    docker run --rm --name=lamps -e 0:LUID -e 0:LGID -v /usr/local:/scripts  earthwalksoftware/alpine-lamps

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts as root in the **/usr/local/bin** folder.
***
#### In general...
The general form of the command to pull the **earthwalksoftware/alpine-lamps** image and shape into a run-time container is:

    docker run --rm --name=<anything> -e <user-id>:LUID -e <group id>:LGID -v /<installation-root-path>:/scripts earthwalksoftware/alpine-lamps

The container name option (**--name**) can be anything you want, or leave it off completely.  The remove (**--rm**) options will remove the container as soon as the scripts are installed.

  **user-id** = the user to install the scripts under;  
  **group-id** = the group to install the scripts under;  
  **installation-root-path** = the root folder to install **bin/lamps-programs**  
***
#### Proceed to the [Configuring the *lamps-run* Script](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuring-the-lamps-run-Script).
***
