You can use these Docker build files in two ways.

Recommended:

* Perform a docker run which will perform a docker pull from our [trusted builds on Dockerhub](https://registry.hub.docker.com/repos/netflixoss/).  The docker run commands are [shown here].(https://github.com/Netflix-Skunkworks/zerotodocker/wiki/Running-the-Images)

If you want to know how it works:

* Run buildimages.sh and inspect the relevant Dockerfile and supporting files.

Once you have the images, your docker images output should look something like this:

```
root@ubuntu:~# docker images
REPOSITORY                     TAG                 IMAGE ID            CREATED              VIRTUAL SIZE
netflixoss/hello-netflix-oss   1.0.27              0920057caf68        About a minute ago   553.2 MB
netflixoss/zuul                1.0.28              a9cf9953feaa        About a minute ago   574.8 MB
netflixoss/exhibitor           1.5.2               70b257de21c3        2 minutes ago        700.1 MB
netflixoss/eureka              1.1.142             1d44a52d6815        3 minutes ago        558.9 MB
netflixoss/asgard              1.5                 9852150552e7        3 minutes ago        614.8 MB
netflixoss/tomcat              7                   02680e4694ef        3 minutes ago        535.1 MB
netflixoss/java                7                   39d72e08cac7        4 minutes ago        501 MB
ubuntu                         trusty              eca7633ed783        3 days ago           192.7 MB
```