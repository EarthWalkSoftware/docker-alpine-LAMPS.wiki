### alpine-LAMPS
**alpine-LAMPS** is used to build a docker container to install the following *LAMPS* scripts on the docker container host, and then to end and remove itself (leaving only the **alpine-LAMPS** docker image). The following scripts to control and manage *LAMPS* images and containers are installed:


<table>
  <thead>
    <tr>
      <th colspan=2>Control Scripts</th>
    </tr>
    <tr>
      <th>Script</th>
      <th>Use</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>lamps-run</b></td>
      <td>Run (create and start) all <b>LAMPS</b> containers in the proper sequence <br> and with the proper options and environment variables.</td>
    </tr>
    <tr>
      <td colspan=2>&nbsp;</td>
    </tr>
    <tr>
      <td><b>lamps-start</b></td>
      <td>Start all stopped <b>LAMPS</b> containers</td>
    </tr>
    <tr>
      <td><b>lamps-stop</b></td>
      <td>Stop all running <b>LAMPS</b> containers.</td>
    </tr>
    <tr>
      <td><b>lamps-restart</b></td>
      <td>Restart all <b>LAMPS</b> containers</td>
    </tr>
  </tbody>
</table>  

<table>
  <thead>
    <tr>
      <th colspan=2>Utility Scripts</th>
    </tr>
    <tr>
      <th>Script</th>
      <th>Use</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>lamps-install</td>
      <td>Download, create localized images, and remove the original images.</td>
    </tr>
    <tr>
      <td>lamps-pull</td>
      <td>Pull all *LAMPS* images to the docker host.</td>
    </tr>
    <tr>
      <td>lamps-rm</td>
      <td>Remove all *LAMPS* containers.</td>
    </tr>
    <tr>
      <td>lamps-rmi</td>
      <td>Remove all *LAMPS* images.</td>
    </tr>
    <tr>
      <td>lamps-rmpulls</td>
      <td>Remove all originally pulled (non-localized) *LAMPS* images.</td>
    </tr>
    <tr>
      <td>lamps-tag</td>
      <td>Localize all newly pulled *LAMPS* images.</td>
    </tr>
    <tr>
      <td>lamps-uninstall</td>
      <td>Stop and remove all *LAMPS* containers and images.</td>
    </tr>
  </tbody>
</table>

***
Proceed to the section titled [Installing the LAMPS Scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Scripts).
***
