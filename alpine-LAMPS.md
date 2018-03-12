### alpine-LAMPS
**alpine-LAMPS** is used to build a docker container to install the following **LAMPS** scripts and required **LAMPS** images on the _docker container_ host. 

____  
The following scripts may be used to control the created **LAMPS** containers:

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
      <td>Create and run all <b>LAMPS</b> containers in the proper sequence and with the proper options and environment variables.</td>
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

____  
The following _utility_ scripts may be used to manage the **LAMPS** images and containers:  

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
      <td><b>lamps-uninstall</b></td>
      <td>Stop and remove all <b>LAMPS</b> containers and images.</td>
    </tr>
    <tr>
      <td colspan=2>&nbsp;</td>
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
  </tbody>
</table>

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/EarthWalkSoftware-LAMPS)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Installing the LAMPS Images](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installing-the-LAMPS-Images)  
