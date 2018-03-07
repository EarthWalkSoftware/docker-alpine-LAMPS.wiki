### Installing the LAMPS Scripts
***
The **alpine-lamps** container can be downloaded and installed using a command of the form:

    docker run -v path-to-server-data:/data -v path-to-config:/config -v path-to-bin:/userbin --rm --name=user-container-name earthwalksoftware/alpine-lamps  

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
#### Docker User Namespaces (a.k.a. Subordinate uid/gid)  

It will also set the **LAMPS_DATA** environment variable to the value in **LDATA** (*/var/data*) and store it in the *lamps-run-settings* file, to indicate where the *LAMPS* data files for each container can be found.

    docker run --rm --name=lamps -e LUID=0 -e LGID=0 -e LDATA=/var/www/servers -v /usr/local:/scripts  earthwalksoftware/alpine-lamps

This will pull down the **earthwalksoftware/alpine-lamps** image from [Docker Hub](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/hub.docker.com), create and run the lamps container, and install the lamps scripts as root in the **/usr/local/bin** folder.

It will also set the **LAMPS_DATA** environment variable to the value in **LDATA** (*/var/www/servers*) and store it in the *lamps-run-settings* file, to indicate where the *LAMPS* data files for each container can be found.
***
#### In general...
The general form of the command to pull the **earthwalksoftware/alpine-lamps** image and create a run-time container is:

    docker run --rm --name=<anything> -e LUID=<user-id> -e LGID=<group id> -e LDATA=/<server-data-folders> -v /<installation-root-path>:/scripts earthwalksoftware/alpine-lamps

The container name option (**--name**) can be anything you want, or leave it off completely.  The remove (**--rm**) options will remove the container as soon as the scripts are installed.

  **user-id** = the user to install the scripts under;  
  **group-id** = the group to install the scripts under;  
  **installation-root-path** = the root folder to install **bin/lamps-programs**  
  **server-data-folders** = the root folder to look for the server data folders for each server container
***
#### Proceed to [Configuring the Run Script](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS/wiki/Configuring-the-Run-Script).
***
