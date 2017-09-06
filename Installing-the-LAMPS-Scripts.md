***
## THIS PAGE IS CURRENTLY UNDER DEVELOPMENT  
###   2017-09-06
***
### Installing the LAMPS Scripts
***
The **alpine-lamps** container can be downloaded and installed in the user's home folder (at /home/*user-name*/bin) with the following command:

    docker run --rm --name=lamps -e LUID=$(id -u) -e LGID=$(id -g) -v /var/data/:/data -v $HOME/lamps/:/config -v $HOME:/scripts  earthwalksoftware/alpine-lamps  

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts in the user's **bin** folder of the indicated location (/home/*user-name*/bin).

It will also set the **LAMPS_DATA** environment variable to the value in **LDATA** (*/var/data*) and store it in the *lamps-run-settings* file, to indicate where the *LAMPS* data files for each container can be found.

    docker run --rm --name=lamps -e LUID=0 -e LGID=0 -e LDATA=/var/www/servers -v /usr/local:/scripts  earthwalksoftware/alpine-lamps

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts as root in the **/usr/local/bin** folder.

It will also set the **LAMPS_DATA** environment variable to the value in **LDATA** (*/var/www/servers*) and store it in the *lamps-run-settings* file, to indicate where the *LAMPS* data files for each container can be found.
***
#### In general...
The general form of the command to pull the **earthwalksoftware/alpine-lamps** image and create a run-time container is:

    docker run --rm --name=<anything> -e LUID=<user-id> -e LGID=<group id> -e LDATA=/<server-data-folders> -v /<installation-root-path>:/scripts earthwalksoftware/alpine-lamps

The container name option (**--name**) can be anything you want, or leave it off completely.  The remove (**--rm**) options will remove the container as soon as the scripts are installed.

  **user-id** = the user to install the scripts under;  
  **group-id** = the group to install the scripts under;  
  **installation-root-path** = the root folder to install **bin/lamps-programs**  
  **server-data-folders** = the root folder to look for the server data folders for each server container
***
#### Proceed to [Configuring the Run Script](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuring-the-Run-Script).
***
