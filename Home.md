Zero To Docker is a project to help accelerate the evaluation of [NetflixOSS](http://netflix.github.io/).

The Docker images created are not intended to be used in production as is.  The Docker images created are to allow for easier evaluation of the various NetflixOSS technologies, similar to many other published open source Docker images.  Netflix continues to run our cloud deployments on virtual machines leveraging the deep IaaS support of Amazon EC2.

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

Once you have the images, get ready to run them.  As documented in the launchcommands.txt, here are the steps and explanations:

### Java and Tomcat
Instead of using existing images for Java and Tomcat by other Docker community members, we have chosen to replicate these within our own Netflix trusted builds, so we have complete control over the versions of Java and Tomcat.  Also, by creating our own we are certain about their contents making the builds even more trustable.  You should not need to run these images by themselves as they are just base images for the following NetflixOSS images.

### Asgard
```
docker run -d --name asgard -v `pwd`/asgard/Config.groovy.mine:/root/.asgard/Config.groovy netflixoss-asgard:1.5
```
Before running this command, you must create a Config.groovy.mine by customizing the provided Config.groovy.  You will see that you need to provide your Amazon EC2 AccountIDNumber, AccountAccessKeyId, AccountAccessKeySecretKey updating four fields.  By running this command you will be adding your Config.groovy into where Asgard looks for configuration.

Once started, you can get the IP address by running ./dinspect.sh and loading the following url:

```
http://ASGARDIPADDRESS:8080/
```

### Exhibitor and Zookeeper
``
docker run -d --name exhibitor netflixoss-exhibitor:1.5.2
``

Once started, obtain the IP address using dinspect.sh and then load the following url:

```
http://EXHIBITORIPADDRESS:8080/exhibitor/v1/ui/index.html
```

### Eureka
```
docker run -d --name eureka -d netflixoss-eureka:1.1.142
```

This will start the Eureka server with a name of "eureka", which means anyone who links to the container will be able to address the server via the hostname **eureka**.

Once started, obtain the IP address using dinspect.sh and then load the following url:

```
http://EUREKAIPADDRESS:8080/eureka/
```

### Hello Netflix OSS Sample application
```
docker run -d --name hello-netflix-oss --link eureka:eureka netflixoss-hello-netflix-oss:1.0.27
```

This will start a sample Karyon server.  The container will be linked to the Eureka container instance, so a minute or so after startup, you should see it show up in the Eureka console.

Once started, obtain the IP address using dinspect.sh and then load the following urls (the first is the application, the second is the embedded karyon admin services console):

```
http://HELLONETFLIXOSSIPADDRESS:8080/
http://HELLONETFLIXOSSIPADDRESS:8077/
```

### Zuul
```
docker run -e "origin.zuul.client.DeploymentContextBasedVipAddresses=HELLO-NETFLIX-OSS" -d --name zuul --link eureka:eureka netflixoss-zuul:1.0.28
```

This will start a Zuul server that will front end the sample application.  The container will be linked to the Eureka container instance, so a minute or so after startup, you should see it show up in the Eureka console.  Also, given we overrode the origin by providing a Eureka based vip address, all requests to the Zuul server will be proxied to any instances registered in Eureka for the Hello Netflix OSS sample application.

Once started, obtain the IP address using dinspect.sh and then load the following url:

```
http://ZUULIPADDRESS:8080/
```