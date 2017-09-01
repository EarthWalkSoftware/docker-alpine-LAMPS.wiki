### Installing LAMPS Scripts
***
The **alpine-lamps** container can be downloaded and installed in the user's home folder (at **/home/user-name/bin**) with the following command:

    docker run --rm --name=lamps -e $(id -u):LUID -e $(id -g):LGID -v /home/$(id -u -n):/scripts  earthwalksoftware/alpine-lamps  

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts in the user's **bin** folder of the indicated location (**/home/<user name>/bin**).

    docker run --rm --name=lamps -e 0:LUID -e 0:LGID -v /usr/local:/scripts  earthwalksoftware/alpine-lamps

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts as root in the **/usr/local/bin** folder.

#### Proceed to the [Set-up and Install LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Pre-install).
***
