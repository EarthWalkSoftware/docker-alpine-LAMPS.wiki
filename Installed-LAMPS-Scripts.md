## Installed LAMPS Scripts

The following **LAMPS** scripts should have been installed in the _docker host_ directory mapped to **/userbin** _docker containter_ directory.  For example,  

    -v ${HOME}/bin:/userbin  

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

____  

The following **LAMPS** _utility_ scripts can be found in the sub-folder named **lamps-utils**.  

<table>
    <thead>
        <tr>
            <th colspan=2>
                LAMPS Utility Scripts in /userbin/lamps-utils
            </th>
        </tr>
        <tr>
            <th>
                Utility Script
            </th>
            <th>
                Use
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                lamps-init
            </td>
            <td>
              Creates and starts all LAMPS containers from localized LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-install
            </td>
            <td>
              Downloads and localizes (re-tags) all LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-pull
            </td>
            <td>
              Pulls all required original LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-rm
            </td>
            <td>
              Removes all stopped LAMPS containers.
            </td>
        </tr>
        <tr>
            <td>
                lamps-rmi
            </td>
            <td>
              Removes all unassigned, localized LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-rmipulls
            </td>
            <td>
              Removes all original LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-tag
            </td>
            <td>
              Localizes (re-tags) all original LAMPS images.
            </td>
        </tr>
        <tr>
            <td>
                lamps-uninstall
            </td>
            <td>
              Uninstalls all unassigned, localized LAMPS images.
            </td>
        </tr>
    </tbody>
</table>  

____  

Proceed to [Configuring the Run Script](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuring-the-Run-Script), or return to [Installing the LAMPS Scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Scripts).  

____  

**<==&nbsp;&nbsp;BACK**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**NEXT&nbsp;&nbsp;==>**
