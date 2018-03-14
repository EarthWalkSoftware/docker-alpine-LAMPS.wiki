### Installing the LAMPS Images and Scripts
***
#### Docker User Namespaces (a.k.a. Subordinate uid/gid)  

The examples below assume that the **docker host** has been setup to use _Docker User Namespaces_.  If your **docker host** has not been setup this way (refer to [Install Docker CE on Debian 9](https://github.com/EarthWalkSoftware/earthwalksoftware.github.io/wiki/Install-Docker-CE-on-Debian-9)), you **must** add the _LUID_ and _LGID_ environment variables to the example docker run commands

    -e LUID=$(id -u) -e LGID=$(id -g) 

to set the _LUID_ and _LGID_ environment variables to the proper _user id_ and _group id_, respectively. 

____  
The **alpine-lamps** container can be downloaded and installed using a command of the form:

    docker run --rm \
               -v path-to-server-data:/data \ 
               -v path-to-config:/config \
               -v path-to-bin:/userbin \
               --name=user-container-name \
           earthwalksoftware/alpine-lamps  

The variables used above are defined in the following table:  

<table>
  <thead>
    <tr>
      <th>Variable</th>
      <th>Use</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>path-to-server-data</td>
      <td>
        The path to the server data storage on the docker host.  
        <ul>
          <li>Optional.
          <li>Defaults to the internal (contaidefined-defined-defined-ner) folder /data.
        </ul>
      </td>
    </tr>
    <tr>
      <td>path-to-config</td>
      <td>
        The path to the LAMPS configuration file (lamps.conf) on the docker host.  
        <ul>
          <li>Required.
          <li>No Default.
        </ul>
      </td>
    </tr>
    <tr>
      <td>path-to-bin</td>
      <td>
        The path to the bin folder to store the LAMPS scripts on the docker host.  
        <ul>
           <li>Required.
           <li>Defaults to ${HOME}/bin in the container.
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan=2>&nbsp;</td>
    </tr>
    <tr>
      <td>user-container-name</td>
      <td>
        The user-defined container name.  
        <ul>
           <li>Optional.
           <li>Defaults to a really stupid random name that's hard to type.
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

For example, the following statement

    docker run -v ${HOME}/lamps:/data -v ${HOME}/.config/docker/lamps:/config -v ${HOME}/bin:/userbin --rm --name=lamps earthwalksoftware/alpine-lamps  

will run the lamps container, install the lamps scripts in the user's **bin** folder, setup the data location for each server to the user's **lamps** folder, and copy the LAMPS configuration file to the user's **.config/docker/lamps** folder.

____  

[alpine-LAMPS&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/alpine-LAMPS)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Installed LAMPS Scripts](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Installed-LAMPS-Scripts)  
