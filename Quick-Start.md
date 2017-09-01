### Quick Start
***
Run latest version (user=guest , password=guest)

      docker run -d -P --name=apache-svn earthwalksoftware/alpine-svn  

This will run subversion in a container named apache-svn.  The subversion repositories  
will be in a folder (/svn) inside the container.  The container may be accessed from the  
docker host at

   http://localhost/svn/reponame

and at the docker host IP address from external hosts.
