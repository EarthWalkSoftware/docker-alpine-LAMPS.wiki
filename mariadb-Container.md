[apache-svn Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  phpmyadmin Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/phpmyadmin-Container)  

____  

### Configure the *mariadb* (*MariaDB*) container.

The following command line is included in the _lamp-run_ script to create and run the **mariadb** container  

       docker run -d \
                  --name=mariadb \
                  --restart unless-stopped \
                  -p $LAMPS_MARIADB:3306 \
                  -e MARIADB_DATABASE=$LAMPS_DB \
                  -e MARIADB_ROOT_PASSWORD=$LAMPS_ROOT_PASS \
                  -e MARIADB_REMOTE_ROOT=$LAMPS_ROOT \
                  -v $LAMPS_MARIADB_DATA:/data \
              mariadb:latest  

with variables provided by lamps.conf:

    LAMPS_MARIADB=3306 
    LAMPS_DB=db
    LAMPS_ROOT=yes
    LAMPS_ROOT_PASS=""  

Refer to [nimmis/alpine-mariadb](https://hub.docker.com/r/nimmis/alpine-mariadb/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **Volume**  
     Set the **mariadb-folder-path** (the path to the database) by mapping a *docker host volume* to *container volume /data*

           -v $LAMPS_MARIADB_DATA:/data  

     - In the command line above, *-v $LAMPS_MARIADB_DATA* maps the *docker-host-volume $LAMPS_MARIADB_DATA* to *container volume /data*.

   #### Environment Settings

   + **MARIADB_DATABASE**  
     Set the **database-name** by assigning the name of the database to use/create

           -e MARIADB_DATABASE=$LAMPS_DB  

     - In the command line above, *-e MARIADB_DATABASE=$LAMPS_DB* assigns the string *$LAMPS_DB* to *container environment variable MARIADB_DATABASE*.  If none is set, /data inside the docker container will be used for the db.

   + **MARIADB_ROOT_PASSWORD**  
     Set the **root-password** by assigning the database root (administrative) password

           -e MARIADB_ROOT_PASSWORD=$LAMPS_ROOT_PASS  

     - In the command line above, *-e MARIADB_ROOT_PASSWORD=$LAMPS_ROOT_PASS* assigns the string *$LAMPS_ROOT_PASS* to *container environment variable MARIADB_ROOT_PASSWORD*.

   + **MARIADB_REMOTE_ROOT**  
     Set the **remote-root** authorization by assigning *yes* to the MARIADB_REMOTE_ROOT environment variable

           -e MARIADB_REMOTE_ROOT=$LAMPS_ROOT  

     - In the command line above, *-e MARIADB_REMOTE_ROOT=$LAMPS_ROOT* assigns the string *$LAMPS_ROOT* to *container environment variable MARIADB_REMOTE_ROOT*.  The default value is *no*.

   #### Advanced Option Settings
   The following 2 options are used to create a new user to access the designated database:

       -e MARIADB_USER=$LAMPS_USER_NAME -e MARIADB_ROOT_PASSWORD=$LAMPS_USER_PASS  

    + **MARIADB_USER**  
     Set the **LAMPS_USER_NAME** by assigning the user's *login name*

           -e MARIADB_USER=$LAMPS_USER_NAME  

     - In the command line above, *-e MARIADB_USER=$LAMPS_USER_NAME* assigns the string *$LAMPS_USER_NAME* to *container environment variable MARIADB_USER*.

   + **MARIADB_PASSWORD**  
     Set the **LAMPS_USER_PASS** by assigning the user's *password*

           -e MARIADB_PASSWORD=$LAMPS_USER_PASS  

     - In the command line above, *-e MARIADB_PASSWORD=$LAMPS_USER_PASS* assigns the string *$LAMPS_USER_PASS* to *container environment variable MARIADB_PASSWORD*.  

____  

[apache-svn Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  phpmyadmin Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/phpmyadmin-Container)  

