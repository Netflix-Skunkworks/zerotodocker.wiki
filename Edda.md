# WIP

# Introduction

[Netflix/Edda](https://github.com/Netflix/edda) is a caching service for AWS API calls that can help 

# Caveats

The current Edda docker image is **not production ready**. This guide will help you get up and running quickly, but take note of the following:

* Ensure the docker host has the correct time. Communication with the AWS API's require the container to be within 15 minutes of actual.
* The docker images currently do not export logs off the container.
* The Tomcat configuration has not been tuned for large collections.

# Pre-Requisites

* Create an S3 bucket to store current crawl state.
* For local exec

# Run the Container

