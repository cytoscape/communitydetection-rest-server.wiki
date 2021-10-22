[java]: https://www.oracle.com/java/index.html
[docker]: https://www.docker.com/

This page describes how to setup the Community Detection REST Service to run a Diffusion service that mimics
the behavior of the [heat-diffusion](https://github.com/idekerlab/heat-diffusion) service. These instructions may contain errors and omissions. Please follow at your own risk.

# Prerequisites

 * A running Community Detection REST Service. For help setting up a service see one of the following documents:
 
     * [Running Community Detection REST Service locally](Running-Community-Detection-REST-Service-locally)

     * [Running Community Detection REST Service on Rocky Linux](Running-Community-Detection-REST-Service-on-Rocky-Linux)


# Step 1 - Build Diffusion [Docker](https://github.com/idekerlab/cddiffusion) container

The Diffusion service uses [Network Heat Diffusion](https://github.com/idekerlab/cddiffusion) container to run the actual diffusion. 

In this step follow [these](https://github.com/idekerlab/cddiffusion#building) instructions to build the Diffusion container. 

**NOTE:** If Diffusion container was built on different server, it needs to be loaded into [Docker] on that server. This can be done by running the command ``docker save <image name> -o cddiffusion.tar``, copying the ``cddiffusion.tar`` file and runnning ``docker load -i cddifustion.tar`` on the server running Community Detection REST service.

# Step 2 - Configuration changes

# Step 3 - Test