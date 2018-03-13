### Manually configuring the Run script
***
The run script, **lamps-run**, creates and runs containers from each of the downloaded images.  The containers that are created must be configured in the **lamps-run** script to set the run-time options.
***
1. ### Configure the *apache* container (*Apache 2.2 + PHP-7*).

       docker run -d \ 
                  --name=apache \
                  --restart unless-stopped \
                  -p $LAMPS_APACHE_HTTP:80 \
                  -p $LAMPS_APACHE_HTTPS:443 \
                  -v /path-to-html-document:/web  
              apache-php7:latest  

   #### Goto [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **LAMPS_APACHE_HTTP**  
     Set the **http** port by mapping a *LAMPS_APACHE_HTTP* to *container port 80*

           -p $LAMPS_APACHE_HTTP:80  

     - In the command line above, *-p $LAMPS_APACHE_HTTP:80* maps the *docker host port LAMPS_APACHE_HTTP* to *container port 80*.  

   + **LAMPS_APACHE_HTTPS**  
     Set the **https** port by mapping a *LAMPS_APACHE_HTTPS* to *container port 443*

           -p $LAMPS_APACHE_HTTPS:443  

     - In the command line above, *-p $LAMPS_APACHE_HTTPS:443* maps the *docker host port LAMPS_APACHE_HTTPS* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to the *container volume /web*

           -v /docker-host-volume:/web  

     - In the command line above, *-v /path-to-html-document* maps the *docker-host-volume /path-to-html-document* to *container volume /web*.
***
2. ### Configure the *apache-php5* container (*Apache 2.2 + PHP-5*).

       docker run -d \
                  --name=apache-php5 \
                  --restart unless-stopped \
                  -p $LAMPS_APACHE_5_HTTP:80 \
                  -p LAMPS_APACHE_5_HTTPS:443 \
                  -v /path-to-html-document:/web  \
              apache-php5:latest  

   #### Goto [nimmis/alpine-apache-php5](https://hub.docker.com/r/nimmis/alpine-apache-php5/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **LAMPS_APACHE_5_HTTP**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p $LAMPS_APACHE_5_HTTP:80  

     - In the command line above, *-p $LAMPS_APACHE_5_HTTP:80* maps the *docker host port LAMPS_APACHE_5_HTTP* to *container port 80*.  

   + **LAMPS_APACHE_5_HTTPS**  
     Set the **https** port by mapping a *docker host port* to *container port 443*

           -p $LAMPS_APACHE_5_HTTPS:443  

     - In the command line above, *-p $LAMPS_APACHE_5_HTTPS:443* maps the *docker host port LAMPS_APACHE_5_HTTPS* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to *container volume /web*

           -v docker-host-volume:/web  

     - In the command line above, *-v /path-to-html-document* maps the *docker-host-volume /path-to-html-document* to *container volume /web*.
***
3. ### Configure the *mariadb* (*MariaDB*) container.

       docker run -d \
                  --name=mariadb \
                  --restart unless-stopped \
                  -p $LAMPS_MARIADB:3306 \
                  -e MARIADB_DATABASE=$LAMPS_DB \
                  -e MARIADB_ROOT_PASSWORD=$LAMPS_ROOT_PASS \
                  -e MARIADB_REMOTE_ROOT=$LAMPS_ROOT \
                  -v /home/user-name/mariadb:/data \
              mariadb:latest  

   #### Goto [nimmis/alpine-mariadb](https://hub.docker.com/r/nimmis/alpine-mariadb/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **Volume**  
     Set the **mariadb-folder-path** by mapping a *docker host volume* to *container volume /data*

           -v docker-host-volume:/data  

     - In the command line above, *-v /home/user-name/mariadb* maps the *docker-host-volume /home/user-name/mariadb* to *container volume /data*.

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

       -e MARIADB_DATABASE=$LAMPS_USER_NAME -e MARIADB_ROOT_PASSWORD=$LAMPS_USER_PASS  

    + **MARIADB_USER**  
     Set the **LAMPS_USER_NAME** by assigning the user's *login name*

           -e MARIADB_USER=user-name  

     - In the command line above, *-e MARIADB_USER=$LAMPS_USER_NAME* assigns the string *$LAMPS_USER_NAME* to *container environment variable MARIADB_USER*.

   + **MARIADB_PASSWORD**  
     Set the **LAMPS_USER_PASS** by assigning the user's *password*

           -e MARIADB_PASSWORD=$LAMPS_USER_PASS  

     - In the command line above, *-e MARIADB_PASSWORD=$LAMPS_USER_PASS* assigns the string *$LAMPS_USER_PASS* to *container environment variable MARIADB_PASSWORD*.

***
4. ### Configure the *apache-svn* container (*Apache 2.2 + Subversion + WebDAV*).

       docker run -d \
                  --name=apache-svn \
                  --restart unless-stopped \
                  -p LAMPS_SVN_HTTP:80 \
                  -e SVN_REPO=project \
                  -e SVN_USER=user \
                  -e SVN_PASS=password \
                  -e SVN_HTML=svn.html \
                  -v /subversion-folder:/svn  
              apache-svn:latest  

   #### Goto [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **LAMPS_SVN_HTTP**  
     Set the **http** port by mapping a *docker host port* to *container port $LAMPS_SVN_HTTP*

           -p $LAMPS_SVN_HTTP:80  

     - In the command line above, *-p $LAMPS_SVN_HTTP:80* maps the *docker host port $LAMPS_SVN_HTTP* to *container port 80*.
     - If the **SVN_HTML** environment variable is *not* set, a listing of the *Subversion Repositories* in the specified /svn volume is produced from this port.  
     - This setting is *REQUIRED* in order to communicate from an external host.

   + **Volume**  
     Set the **subversion-folder** by mapping a docker host folder to *container volume /svn*

           -v docker-host-volume:/svn  

     - In the command line above, *-v /subversion-folder* maps the *docker-host-volume /subversion-folder* to *container volume /svn*.
     - This setting is *REQUIRED*.

   #### Environment Settings

   + **SVN_REPO**  
     Set the **svn-repository-name** by assigning the name of the repository to use/create

           -e SVN_REPO=repository-name  

     - In the command line above, *-e SVN_REPO=project* assigns the name *project* to *container environment variable SVN_REPO*.
     - If **SVN_REPO** is set, no repository will be created or selected automatically.
     - This setting is *OPTIONAL*.

   + **SVN_HTML**  
     Set the path to a **svn-html-folder** by assigning the name of the html folder

           -e SVN_HTML=svn-html-folder  

     - In the command line above, *-e SVN_HTML=svn-html-folder* assigns the *folder name* to *container environment variable SVN_HTML*.  
     - This setting is *OPTIONAL*.

   #### Advanced Option Settings
   The following 2 options are used to create a new user to access the designated database:

       -e MARIADB_DATABASE=$LAMPS_USER_NAME -e MARIADB_ROOT_PASSWORD=$LAMPS_USER_PASS  

   + **SVN_USER**  
     Create/Modify a **svn-user** by assigning the name of the user

           -e SVN_USER=$LAMPS_SVN_USER  

     - In the command line above, *-e SVN_USER=$LAMPS_SVN_USER* assigns the *$LAMPS_SVN_USER* to *container environment variable SVN_USER*.  
     - If the **SVN_USER** environment variable is set, 
       + a new user *user-name* is added to the authorization directory;
       + the **SVN_PASS** environment variable must be set, or this setting is ignored.
     - This setting is *OPTIONAL*.

   + **SVN_PASS**  
     Create/Modify a **svn-password** by assigning the password

           -e SVN_PASS=$LAMPS_SVN_PASS  

     - In the command line above, *-e SVN_PASS=$LAMPS_SVN_PASS* assigns the *$LAMPS_SVN_PASS* to *container environment variable SVN_PASS*.  
     - If the **SVN_PASS** environment variable is **set**, 
       + a new user password *$LAMPS_SVN_PASS* for the selected user is added to the authorization directory;
       + the **SVN_USER** environment variable must be set, or this setting is ignored.
     - This setting is *OPTIONAL*.

***
5. ### Configure the *phpmyadmin* container (*phpMyAdmin*).

       docker run -d \
                  --name phpmyadmin \
                  -p 9000:80 \
                  --link mariadb:db \
                  -e MYSQL_ROOT_PASSWORD=root-password \
              phpmyadmin:latest  

   #### Goto [phpmyadmin/phpmyadmin](https://github.com/phpmyadmin/docker) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p docker-host-port:80  

     - In the command line above, *-p 9000:80* maps the *docker host port 80* to *container port 80*.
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

           -e MYSQL_ROOT_PASSWORD=password  

     - In the command line above, *-e MYSQL_ROOT_PASSWORD=password* assigns the string *password* to *container environment variable MYSQL_ROOT_PASSWORD*.
     - This password should be the same as **MARIADB_ROOT_PASSWORD**.

***
#### Proceed to [Installing, Running and Controlling LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing,-Running-and-Controlling-LAMPS) or return to [The LAMPS Configuration File](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuration-File).
***
