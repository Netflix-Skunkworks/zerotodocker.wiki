### Base Images

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| java   | ubuntu | Oracle Java 1.7.0_72-b14 |
| tomcat | java | Tomcat 7.0.56 |

### Standalone Images

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| exhibitor-zookeeper | java | Exhibitor 1.5.2 and Zookeeper 3.4.6 |
| asgard | tomcat | Asgard 1.5 |
| edda | tomcat | Edda 2.1 |

### Runtime Platform Images

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| eureka | tomcat | Eureka 1.1.142 |
| hello-netflix-oss | tomcat | Karyon Hello Netflix OSS Sample App 1.0.27 |
| zuul | tomcat | Zuul 1.0.28 |

### Security Monkey Images

| Name | Base Image | Contained |
| ---- | ---------- | --------- |
| security_monkey-postgres | postgres:9.3.5 | postres 9.3.5 |
| security_monkey-apiinit | ubuntu:14.04 | security_monkey-apiinit 0.2.0 | 
| security_monkey-api | ubuntu:14.04 | security_monkey-api 0.2.0 |
| security_monkey-nginx | nginx:1.7.7 | security_monkey-nginx 0.2.0 |
| security_monkey-scheduler | ubuntu:14.04 | security_monkey-scheduler 0.2.0 |

If you are interested in the differences between these images and production configuration of NetflixOSS code, please read the [Why Not Production](https://github.com/Netflix-Skunkworks/zerotodocker/wiki/Not-Production) page.
