### The LAMPS Configuration File  

    LAMPS_USER_NAME=root
    LAMPS_USER_PASS=""

    LAMPS_APACHE_HTTP=80
    LAMPS_APACHE_HTTPS=443

    LAMPS_APACHE_5_HTTP=8080
    LAMPS_APACHE_5_HTTPS=8081

    LAMPS_SVN_HTTP=90 

    LAMPS_MARIADB=3306 
    LAMPS_DB=db
    LAMPS_ROOT=yes
    LAMPS_ROOT_PASS=""

    LAMPS_PHPMYADMIN=9000  

____  

#### Configuration File Definitions  

<table>
    <thead>
        <tr>
            <th colspan=2>
                LAMPS Scripts in /userbin
            </th>
        </tr>
        <tr>
            <th>
                Script
            </th>
            <th>
                Use
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                lamps-restart
            </td>
            <td>
              Restarts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                lamps-run
            </td>
            <td>
              Creates and starts all LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                lamps-start
            </td>
            <td>
              Starts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                lamps-stop
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
    </tbody>
</table>  

