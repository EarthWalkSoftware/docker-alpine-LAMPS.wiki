### Configuring the *Run* Script
***
The run script, **lamps-run**, creates and runs containers from each of the downloaded images.  The containers that are created must be configured in the **lamps-run** script to set the run-time options.
***
1. ### Configure the *apache* container (*Apache 2.2 + PHP-7*).

        docker run -d --name=apache --restart unless-stopped -p 80:80 -p 443:443 -v /path-to-html-document:/web  apache-php7:latest  

   #### Goto [nimmis/alpine-apache-php7](https://hub.docker.com/r/nimmis/alpine-apache-php7/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p docker-host-port:80  

     - In the command line above, *-p 80:80* maps the *docker host port 80* to *container port 80*.  

   + **https Port**  
     Set the **https** port by mapping a *docker host port* to *container port 443*

           -p docker-host-port:443  

     - In the command line above, *-p 443:443* maps the *docker host port 443* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to the *container volume /web*

           -v docker-host-volume:/web  

     - In the command line above, *-v /path-to-html-document* maps the *docker-host-volume /path-to-html-document* to *container volume /web*.
***
2. ### Configure the *apache-php5* container (*Apache 2.2 + PHP-5*).

        docker run -d --name=apache-php5 --restart unless-stopped -p 8000:80 -p 8001:443 -v /path-to-html-document:/web  apache-php5:latest  

   #### Goto [nimmis/alpine-apache-php5](https://hub.docker.com/r/nimmis/alpine-apache-php5/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p docker-host-port:80  

     - In the command line above, *-p 8000:80* maps the *docker host port 8000* to *container port 80*.  

   + **https Port**  
     Set the **https** port by mapping a *docker host port* to *container port 443*

           -p docker-host-port:443  

     - In the command line above, *-p 8001:443* maps the *docker host port 8001* to *container port 443*.  

   + **Volume**  
     Set the **Apache Document Volume** by mapping a docker host volume to *container volume /web*

           -v docker-host-volume:/web  

     - In the command line above, *-v /path-to-html-document* maps the *docker-host-volume /path-to-html-document* to *container volume /web*.
***
3. ### Configure the *mariadb* (*MariaDB*) container.

       docker run -d --name=mariadb --restart unless-stopped -p 3306:3306 -e MARIADB_DATABASE=database-name -e MARIADB_ROOT_PASSWORD=password -e MARIADB_REMOTE_ROOT=yes -e MARIADB_USER=user-name -e MARIADB_PASSWORD=user-password -v /home/user-name/mariadb:/data mariadb:latest  

   #### Goto [nimmis/alpine-mariadb](https://hub.docker.com/r/nimmis/alpine-mariadb/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **Volume**  
     Set the **mariadb-folder-path** by mapping a *docker host volume* to *container volume /data*

           -v docker-host-volume:/data  

     - In the command line above, *-v /home/user-name/mariadb* maps the *docker-host-volume /home/user-name/mariadb* to *container volume /data*.

   #### Environment Settings

   + **MARIADB_DATABASE**  
     Set the **database-name** by assigning the name of the database to use/create

           -e MARIADB_DATABASE=db  

     - In the command line above, *-e MARIADB_DATABASE=database-name* assigns the string *database-name* to *container environment variable MARIADB_DATABASE*.  If none is set, /data inside the docker container will be used for the db.

   + **MARIADB_ROOT_PASSWORD**  
     Set the **root-password** by assigning the database root (administrative) password

           -e MARIADB_ROOT_PASSWORD=password  

     - In the command line above, *-e MARIADB_ROOT_PASSWORD=password* assigns the string *password* to *container environment variable MARIADB_ROOT_PASSWORD*.

   + **MARIADB_REMOTE_ROOT**  
     Set the **remote-root** authorization by assigning *yes* to the MARIADB_REMOTE_ROOT environment variable

           -e MARIADB_REMOTE_ROOT=yes  

     - In the command line above, *-e MARIADB_REMOTE_ROOT=yes* assigns the string *yes* to *container environment variable MARIADB_REMOTE_ROOT*.  The default value is *no*.

   + **MARIADB_USER**  
     Set the **user-name** by assigning the user's *login name*

           -e MARIADB_USER=user-name  

     - In the command line above, *-e MARIADB_USER=user-name* assigns the string *user-name* to *container environment variable MARIADB_USER*.

   + **MARIADB_PASSWORD**  
     Set the **user-password** by assigning the user's *password*

           -e MARIADB_PASSWORD=user-password  

     - In the command line above, *-e MARIADB_PASSWORD=user-password* assigns the string *user-password* to *container environment variable MARIADB_PASSWORD*.

***
4. ### Configure the *apache-svn* container (*Apache 2.2 + Subversion + WebDAV*).

        docker run -d --name=apache-svn --restart unless-stopped -p 90:80 -e SVN_REPO=project SVN_USER=user SVN_PASS=password SVN_HTML=svn.html -v /subversion-folder:/svn  apache-svn:latest  

   #### Goto [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p docker-host-port:80  

     - In the command line above, *-p 90:80* maps the *docker host port 80* to *container port 80*.
     - If the **SVN_HTML** environment variable is *not* set, a listing of the *Subversion Repositories* in the specified /svn volume is produced from this port.  

   + **Volume**  
     Set the **subversion-folder** by mapping a docker host folder to *container volume /svn*

           -v docker-host-volume:/svn  

     - In the command line above, *-v /subversion-folder* maps the *docker-host-volume /subversion-folder* to *container volume /svn*.

   #### Environment Settings

   + **SVN_REPO**  
     Set the **svn-repository-name** by assigning the name of the repository to use/create

           -e SVN_REPO=repository-name  

     - In the command line above, *-e SVN_REPO=project* assigns the name *project* to *container environment variable SVN_REPO*.
     - If ##SVN_REPO** is set, no repository will be created or selected automatically.

   + **SVN_USER**  
     Create/Modify a **svn-user** by assigning the name of the user

           -e SVN_USER=user-name  

     - In the command line above, *-e SVN_USER=user-name* assigns the *user-name* to *container environment variable SVN_USER*.  If the SVN_USER environment variable is set, 
  + a new user *user-name* is added to the authorization directory;
  + the SVN_PASS environment variable must be set, or this setting is ignored.

   + **SVN_PASS**  
     Create/Modify a **svn-password** by assigning the password

           -e SVN_PASS=user-password  

     - In the command line above, *-e SVN_PASS=user-password* assigns the *user-password* to *container environment variable SVN_PASS*.  

  If the SVN_PASS environment variable is **set**, 
  + a new user *user-password* is added to the authorization directory;
  + the SVN_USER environment variable must be set, or this setting is ignored.

   + **SVN_USER**  
     Create/Modify a **svn-user** by assigning the name of the user

           -e SVN_USER=user-name  

     - In the command line above, *-e SVN_USER=user-name* assigns the *user-name* to *container environment variable SVN_USER*.  If the SVN_USER environment variable is set, 
  + a new user *user-name* is added to the authorization directory;
  + the SVN_PASS environment variable must be set, or this setting is ignored.

   + **SVN_HTML**  
     Set the path to a **svn-html-folder** by assigning the name of the html folder

           -e SVN_HTML=svn-html-folder  

     - In the command line above, *-e SVN_HTML=svn-html-folder* assigns the *folder name* to *container environment variable SVN_HTML*.  

     - This setting is *OPTIONAL*.

***
5. ### Configure the **apache-svn** container (**Apache 2.2 + Subversion + WebDAV**).

        docker run -d --name=apache-svn --restart unless-stopped -p 90:80 -e SVN_REPO=project SVN_USER=user SVN_PASS=password SVN_HTML=svn.html -v /subversion-folder:/svn  apache-svn:latest  

   #### Goto [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/) for a complete discussion of the available options and settings.  

   #### Minimum Option Settings

   + **http Port**  
     Set the **http** port by mapping a *docker host port* to *container port 80*

           -p docker-host-port:80  

     - In the command line above, *-p 90:80* maps the *docker host port 80* to *container port 80*.  

   + **Volume**  
     Set the **subversion-folder** by mapping a docker host folder to *container volume /svn*

           -v docker-host-volume:/svn  

     - In the command line above, *-v /subversion-folder* maps the *docker-host-volume /subversion-folder* to *container volume /svn*.

   #### Environment Settings

   + **SVN_REPO**  
     Set the **svn-repository-name** by assigning the name of the repository to use/create

           -e SVN_REPO=repository-name  

     - In the command line above, *-e SVN_REPO=project* assigns the name *project* to *container environment variable SVN_REPO*.  If none is set, not repository will be created or selected automatically.

   + **SVN_USER**  
     Create/Modify a **svn-user** by assigning the name of the user

           -e SVN_USER=user-name  

     - In the command line above, *-e SVN_USER=user-name* assigns the *user-name* to *container environment variable SVN_USER*.  If the SVN_USER environment variable is set, 
  + a new user *user-name* is added to the authorization directory;
  + the SVN_PASS environment variable must be set, or this setting is ignored.

   + **SVN_PASS**  
     Create/Modify a **svn-password** by assigning the password

           -e SVN_PASS=user-password  

     - In the command line above, *-e SVN_PASS=user-password* assigns the *user-password* to *container environment variable SVN_PASS*.  

  If the SVN_PASS environment variable is **set**, 
  + a new user *user-password* is added to the authorization directory;
  + the SVN_USER environment variable must be set, or this setting is ignored.

   + **SVN_USER**  
     Create/Modify a **svn-user** by assigning the name of the user

           -e SVN_USER=user-name  

     - In the command line above, *-e SVN_USER=user-name* assigns the *user-name* to *container environment variable SVN_USER*.  If the SVN_USER environment variable is set, 
  + a new user *user-name* is added to the authorization directory;
  + the SVN_PASS environment variable must be set, or this setting is ignored.

   + **SVN_HTML**  
     Set the path to a **svn-html-folder** by assigning the name of the html folder

           -e SVN_HTML=svn-html-folder  

     - In the command line above, *-e SVN_HTML=svn-html-folder* assigns the *folder name* to *container environment variable SVN_HTML*.  

     - This setting is *OPTIONAL*.

***
6.
***
