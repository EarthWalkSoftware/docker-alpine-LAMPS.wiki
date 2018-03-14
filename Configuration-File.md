### Configuring the container scripts  
____  
#### The LAMPS Configuration File  

    LAMPS_DATA=/data

    LAMPS_USER_NAME=root
    LAMPS_USER_PASS=""

    LAMPS_APACHE_HTTP=80
    LAMPS_APACHE_HTTPS=443
    LAMPS_APACHE_WEB=${HOME}/public_html

    LAMPS_APACHE_5_HTTP=8080
    LAMPS_APACHE_5_HTTPS=8081
    LAMPS_APACHE_5_WEB=${HOME}/public_html_5

    LAMPS_SVN_HTTP=90 
    LAMPS_SVN_REPO=""
    LAMPS_SVN_USER=""
    LAMPS_SVN_PASS=""
    LAMPS_SVN_HTML=/svn

    LAMPS_MARIADB=3306 
    LAMPS_DB=db
    LAMPS_ROOT=yes
    LAMPS_ROOT_PASS=""

    LAMPS_PHPMYADMIN=9000  

____  

#### Configuration File Definitions  

The following fields are defined within the **lamps.conf** configuration file and are applied by the _lamps-run_ and _lamps-init_ scripts.

<table>
    <thead>
        <tr>
            <th colspan=3>
                LAMPS Scripts Configuration File
            </th>
        </tr>
        <tr>
            <th>
                Container Name
            </th>
            <th>
                Field Name
            </th>
            <th>
                Value
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td COLSPAN=3>
                <b><center>
                  all containers
                </center></b>
            </td>
        </tr>
        <tr>
            <td>
               all containers
            </td>
            <td>
                LAMPS_DATA
            </td>
            <td>
              location of permanent storage on the docker host
              <ul>
                <li>Defaults to /data
              </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               apache-svn,  
               mariadb
            </td>
            <td>
                LAMPS_USER_NAME
            </td>
            <td>
              User name to create a new SVN and/or MARIADB database
              <ul>
                <li>Defaults to root
              </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-svn,  
               mariadb
            </td>
            <td>
                LAMPS_USER_PASS
            </td>
            <td>
                User password to create a new SVN and/or MARIADB database
                <ul>
                    <li>Defaults to 443
                </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               apache
            </td>
            <td>
                LAMPS_APACHE_HTTP
            </td>
            <td>
              HTTP port number
              <ul>
                <li>Defaults to 80
              </ul>
            </td>
        </tr>
        <tr>
            <td>
                apache
            </td>
            <td>
                LAMPS_APACHE_HTTPS
            </td>
            <td>
                HTTPS port number
                <ul>
                    <li>Defaults to 443
                </ul>
            </td>
        </tr>
        <tr>
            <td>
                apache
            </td>
            <td>
                LAMPS_APACHE_WEB
            </td>
            <td>
                Path to the apache web page 
                <ul>
                    <li>Defaults to ${HOME}/public_html
                </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               apache-php5
            </td>
            <td>
                LAMPS_APACHE_5_HTTP
            </td>
            <td>
                HTTP port number
                <ul>
                    <li>Defaults to 8000
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-php5
            </td>
            <td>
                LAMPS_APACHE_5_HTTPS
            </td>
            <td>
                HTTPS port number
                <ul>
                    <li>Defaults to 8001
                </ul>
            </td>
        </tr>
        <tr>
            <td>
                apache-php5
            </td>
            <td>
                LAMPS_APACHE_5_WEB
            </td>
            <td>
                Path to the apache web page 
                <ul>
                    <li>Defaults to ${HOME}/public_html_5
                </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               apache-svn
            </td>
            <td>
                LAMPS_SVN_HTTP
            </td>
            <td>
                HTTP port number
                <ul>
                    <li>Defaults to 90
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-svn
            </td>
            <td>
                LAMPS_SVN_REPO
            </td>
            <td>
                Subversion repository name
                <ul>
                    <li>Defaults to empty
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-svn
            </td>
            <td>
                LAMPS_SVN_USER
            </td>
            <td>
                Subversion repository user to create
                <ul>
                    <li>Defaults to empty (don't create a user)
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-svn
            </td>
            <td>
                LAMPS_SVN_PASS
            </td>
            <td>
                Subversion repository user's password to modify/create
                <ul>
                    <li>Defaults to empty (don't modify/create)
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               apache-svn
            </td>
            <td>
                LAMPS_SVN_HTML
            </td>
            <td>
                Path to the html file to serve
                <ul>
                    <li>Defaults to empty (don't modify/create)
                    <li>OPTIONAL
                </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               mariadb
            </td>
            <td>
                LAMPS_MARIADB
            </td>
            <td>
                HTTP port number.
                <ul>
                    <li>Defaults to 3306
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               mariadb
            </td>
            <td>
                LAMPS_DB
            </td>
            <td>
                default database name.
                <ul>
                    <li>Defaults to "db"
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               mariadb
            </td>
            <td>
                LAMPS_ROOT
            </td>
            <td>
                root access allowed.
                <ul>
                    <li>Defaults to "yes"
                </ul>
            </td>
        </tr>
        <tr>
            <td>
               mariadb
            </td>
            <td>
                LAMPS_ROOT_PASS
            </td>
            <td>
                root password.
                <ul>
                    <li>Defaults to empty.
                </ul>
            </td>
        </tr>
        <tr>
            <td COLSPAN=3>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
               phpmyadmin
            </td>
            <td>
                LAMPS_PHPMYADMIN
            </td>
            <td>
                HTTP port number.
                <ul>
                    <li>Defaults to 9000
                </ul>
            </td>
        </tr>
    </tbody>
</table>  

____  

[Installed LAMPS Scripts&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installed-LAMPS-Scripts)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  apache Container](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/apache-Container)  

