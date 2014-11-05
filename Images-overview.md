Base Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| java   | ubuntu | Oracle Java 1.7.0_72-b14 |
| tomcat | java | Tomcat 7.0.56 |

Standalone Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| exhibitor-zookeeper | java | Exhibitor 1.5.2 and Zookeeper 3.4.6 |
| asgard | tomcat | Asgard 1.5 |

Runtime Platform Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| eureka | tomcat | Eureka 1.1.142 |
| hello-netflix-oss | tomcat | Karyon Hello Netflix OSS Sample App 1.0.27 |
| zuul | tomcat | Zuul 1.0.28 |

If you are interested in the differences between these images and production configuration of NetflixOSS code, please read the ["Why Not Production"](https://github.com/Netflix-Skunkworks/zerotodocker/wiki/Not-Production) page.
