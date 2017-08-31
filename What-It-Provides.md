### What It Provides
This image is used to build a docker container to install the following LAMPS scripts on the docker container host, providing utility and control scripts to install and manage LAMPS images and containers:
#### Utility Scripts
- #### install
   Download, create localized images, and remove the original images.
- #### pullall
   Pull all LAMPS images to the docker host.
- #### rmall
   Remove all LAMPS containers.
- #### rmiall
   Remove all LAMPS images.
- #### rmpulls
   Remove all originally pulled (non-localized) LAMPS images.
- #### tagall
   Localize all newly pulled images.
- #### uninstall
   Stop and remove all LAMPS containers and images.

#### Control Scripts
- #### startall
   Start all LAMPS containers
- #### stopall
   Stop all running LAMPS containers.
- #### restartall
   Restart all LAMPS containers
- #### runall
   Run (create and start) all LAMPS containers in the proper sequence and with the proper options and environment variables.
