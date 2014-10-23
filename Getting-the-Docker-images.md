You can use these Docker build files in two ways.

Recommended:

* Perform a docker run which will perform a docker pull from our trusted builds on Dockerhub (*link coming soon*).

If you want to know how it works:

* Run buildimages.sh and inspect the relevant Dockerfile and supporting files.

Once you have the images, your docker images output should look something like this:

```
root@ubuntu:~# docker images
REPOSITORY                     TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
netflixoss-hello-netflix-oss   1.0.27              9718ea216e09        About an hour ago   553.2 MB
netflixoss-zuul                1.0.28              25fb1807d471        About an hour ago   574.8 MB
netflixoss-exhibitor           1.5.2               9035b8ddcc03        About an hour ago   700.1 MB
netflixoss-eureka              1.1.142             119612ab4c49        About an hour ago   558.9 MB
netflixoss-asgard              1.5                 1edeb9cc7992        About an hour ago   614.8 MB
netflixoss-tomcat              7                   ec887d6ad95b        About an hour ago   535.1 MB
netflixoss-java                7                   6ba71d3e998f        About an hour ago   501 MB
ubuntu                         trusty              eca7633ed783        2 days ago          192.7 MB
```