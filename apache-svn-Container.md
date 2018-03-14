[apache-php5 Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-php5-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  mariadb Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/mariadb-Container)  
____  

### Configure the *apache-svn* container (*Apache 2.2 + Subversion + WebDAV*).

The following command line is included in the _lamp-run_ script to create and run the **apache-svn** container

       docker run -d \
                  --name=apache-svn \
                  --restart unless-stopped \
                  -p $LAMPS_SVN_HTTP:80 \
                  -e SVN_REPO=$LAMPS_SVN_REPO \
                  -e SVN_HTML=$LAMPS_SVN_HTML \
                  -v $LAMPS_SVN:/svn  
              apache-svn:latest  

with variables provided by lamps.conf:

    LAMPS_SVN_HTTP=90 
    LAMPS_SVN_REPO=""
    LAMPS_SVN_USER=""
    LAMPS_SVN_PASS=""
    LAMPS_SVN_HTML=/svn  

Refer [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/) for a complete discussion of the available options and settings.  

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

           -e SVN_REPO=$LAMPS_SVN_REPO    

     - In the command line above, *-e SVN_REPO=$LAMPS_SVN_REPO* assigns the name *$LAMPS_SVN_REPO* to *container environment variable SVN_REPO*.
     - If **SVN_REPO** is set, no repository will be created or selected automatically.
     - This setting is *OPTIONAL*.

   + **SVN_HTML**  
     Set the path to a **svn-html-folder** by assigning the name of the html folder

           -e SVN_HTML=$LAMPS_SVN_HTML  

     - In the command line above, *-e SVN_HTML=$LAMPS_SVN_HTML* assigns the *$LAMPS_SVN_HTML* to *container environment variable SVN_HTML*.  
     - This setting is *OPTIONAL*.

   #### Advanced Option Settings  

   The following 2 options are used to create a new user to access the designated database:

       -e SVN_USER=$LAMPS_SVN_USER -e SVN_PASS=$LAMPS_SVN_PASS  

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

____  

[apache-php5 Container&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-php5-Container)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  mariadb Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/mariadb-Container)  

***
