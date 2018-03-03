### Installing, Running and Controlling LAMPS
***
### This section discusses the *LAMPS* scripts and their purpose.  

In the following, it assumed that the *LAMPS* scripts have been installed in the **/usr/local/bin** directory on the docker _host_.
  + also-known-as **the LAMPS directory**.
***
### Installing the *LAMPS* docker images.  
  The *LAMPS* docker images are installed by running the *lamps-install* script in the *LAMPS* directory:  

        /usr/local/bin/lamps-install

  This will install the required images, localize (re-tag) the images and remove the original un-localized images on the docker host.

  Examining the docker images

        docker images

  should show something like the following:

        REPOSITORY            TAG                 IMAGE ID            CREATED             SIZE
        phpmyadmin            latest              3405a88394e3        8 days ago          111MB
        apache-svn            latest              141d20c87f49        2 weeks ago         19.3MB
        apache-php5           latest              882df83ab4d7        3 weeks ago         180MB
        apache-php7           latest              07561031a4f4        3 weeks ago         98.1MB
        mariadb               latest              d6c0657f62a0        5 weeks ago         182MB
        nimmis/alpine-micro   latest              6fa751d46a7a        5 weeks ago         7.74MB
        alpine                latest              7328f6f8b418        2 months ago        3.97MB

***
