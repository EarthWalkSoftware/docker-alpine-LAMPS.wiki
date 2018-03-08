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

The following fields are defined within the **lamps.conf** configuration file and are applied by the _lamps-run_ and _lamps-init_ scripts.

<table>
    <thead>
        <tr>
            <th colspan=2>
                LAMPS Scripts Configuration File
            </th>
        </tr>
        <tr>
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
            <td>
                LAMPS_USER_NAME
            </td>
            <td>
              Restarts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_USER_PASS
            </td>
            <td>
              Creates and starts all LAMPS containers.
            </td>
        </tr>
        <tr>
            <td COLSPAN=2>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_APACHE_HTTP
            </td>
            <td>
              Starts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_APACHE_HTTPS
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
        <tr>
            <td COLSPAN=2>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_APACHE_5_HTTP
            </td>
            <td>
              Starts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_APACHE_5_HTTPS
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
        <tr>
            <td COLSPAN=2>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_SVN_HTTP
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
        <tr>
            <td COLSPAN=2>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_MARIADB
            </td>
            <td>
              Starts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_DB
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_ROOT
            </td>
            <td>
              Starts all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_ROOT_PASS
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
        <tr>
            <td COLSPAN=2>
                &nbsp;
            </td>
        </tr>
        <tr>
            <td>
                LAMPS_PHPMYADMIN
            </td>
            <td>
              Stops all running LAMPS containers.
            </td>
        </tr>
    </tbody>
</table>  

