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

To enable Community Detection REST service to mimic the Diffusion service, there needs to be a small configuration change to ``communitydetection.conf`` and the diffusion algorithm needs to be set in ``communitydetectionalgorithms.json``. This can be done by

 1. Uncomment or add ``communitydetection.diffusion.algorithm = networkheatdiffusion`` property to ``communitydetection.conf`` file
    
 1. Replace ``communitydetectionalgorithms.json`` file contents of this [file](https://raw.githubusercontent.com/cytoscape/communitydetection-rest-server/master/systemdservice/diffusionalgorithm.json)


# Step 3 - Test

  To check the service is looking for diffusion requests visit ``http://localhost:8180/cd/diffusion/diffusion/`` endpoint with a **GET** request and output should be similar to this:

  ``` 
  {
  "data": "",
  "errors": [
    {
      "type": "urn:cytoscape:communitydetection:unknown:405"    ,
      "message": "you must use the POST method with this endpoint"    ,
      "link": "https://github.com/cytoscape/communitydetection-rest-server"    ,
      "status": 405
    }
  ]
  }
  ```

  To check that the diffusion service is working either run this curl command:

  ```
  curl https://raw.githubusercontent.com/idekerlab/heat-diffusion/master/my_network.cx -o my_network.cx
  curl -X POST -H "Content-Type: application/json" -d "@my_network.cx" -o "my_network.result.cx" "http://localhost:8180/cd/diffusion/diffusion"
  ```


  OR open [Cytoscape](https://cytoscape.org) and add ``diffusion.url`` property to [cytoscape 3](http://manual.cytoscape.org/en/stable/Cytoscape_Preferences.html#managing-properties) preferences with a value set to the service, for example: ``http://localhost:8180/cd/diffusion/diffusion/`` and then open a network, select a couple nodes and run **Tools > Diffuse**