____  

[mariadb Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/mariadb-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-svn Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)  

____  

### Configure the *phpmyadmin* container (*phpMyAdmin*).  

The following command line is included in the _lamp-run_ script to create and run the **mariadb** container  

       docker run -d \
                  --name phpmyadmin \
                  -p $LAMPS_PHPMYADMIN:80 \
                  --link mariadb:db \
                  -e MYSQL_ROOT_PASSWORD=$LAMPS_ROOT_PASS \
              phpmyadmin:latest  


with variables provided by lamps.conf:  

    LAMPS_PHPMYADMIN=9000

Refer to [phpmyadmin/phpmyadmin](https://github.com/phpmyadmin/docker) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p $LAMPS_PHPMYADMIN:80  

     - In the command line above, *-p $LAMPS_PHPMYADMIN:80* maps the *docker host port $LAMPS_PHPMYADMIN* to *container port 80*.
     - This setting is *REQUIRED* in order to communicate from an external host.

   + **Link**  
     Set the **phpmyadmin-link** to the name of the Docker container to link to (mariadb)

           --link mariadb:db  

     - In the command line above, *--link mariadb:db* links the *phpmyadmin-db db* to *container mariadb*.
     - This setting is *REQUIRED*.
     - Options other than **link** are possible, check the source documentation.

   #### Environment Settings

   + **MYSQL_ROOT_PASSWORD**  
     Set the **root-password** by assigning the database root (administrative) password

           -e MYSQL_ROOT_PASSWORD=$LAMPS_ROOT_PASS  

     - In the command line above, *-e MYSQL_ROOT_PASSWORD=$LAMPS_ROOT_PASS* assigns the string *$LAMPS_ROOT_PASS* to *container environment variable MYSQL_ROOT_PASSWORD*.
     - This password should be the same as **MARIADB_ROOT_PASSWORD**.

____  

[apache Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache-svn Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-svn-Container)  


____  
