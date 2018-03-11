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
      <td>Run (create and start) all <b>LAMPS</b> containers in the proper sequence and <br> with the proper options and environment variables.</td>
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
      <td><b>lamps-install</b></td>
      <td>Download, create localized images, and remove the original images.</td>
    </tr>
    <tr>
      <td><b>lamps-pull</b></td>
      <td>Pull all <b>LAMPS</b> images to the docker host.</td>
    </tr>
    <tr>
      <td><b>lamps-rm</b></td>
      <td>Remove all <b>LAMPS</b> containers.</td>
    </tr>
    <tr>
      <td><b>lamps-rmi</b></td>
      <td>Remove all <b>LAMPS</b> images.</td>
    </tr>
    <tr>
      <td><b>lamps-rmpulls</b></td>
      <td>Remove all originally pulled (non-localized) <b>LAMPS</b> images.</td>
    </tr>
    <tr>
      <td><b>lamps-tag</b></td>
      <td>Localize all newly pulled <b>LAMPS</b> images.</td>
    </tr>
    <tr>
      <td><b>lamps-uninstall</b></td>
      <td>Stop and remove all <b>LAMPS</b> containers and images.</td>
    </tr>
  </tbody>
</table>

***
Proceed to the section titled [Installing the LAMPS Scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Scripts).
***
