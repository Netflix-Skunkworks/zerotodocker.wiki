Base Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| java   | ubuntu | Oracle Java X.X.X |
| tomcat | java | Tomcat 7.X.X |

Standalone Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| exhibitor-zookeeper | java | Exhibitor 1.5.2 and Zookeeper X.X.X.X |
| asgard | tomcat | Asgard 1.5 |

Runtime Platform Images:

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| eureka | tomcat | Eureka 1.1.142 |
| hello-netflix-oss | tomcat | Karyon Hello Netflix OSS Sample App 1.0.27 |
| zuul | tomcat | Zuul 1.0.28 |
