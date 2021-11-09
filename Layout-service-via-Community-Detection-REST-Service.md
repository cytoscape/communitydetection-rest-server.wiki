[java]: https://www.oracle.com/java/index.html
[docker]: https://www.docker.com/

This page describes how to setup the Community Detection REST Service to run a Layout service. These instructions may contain errors and omissions. Please follow at your own risk.

**NOTE:** This service is experimental and may change at any time.

# Prerequisites

 * A running Community Detection REST Service. For help setting up a service see one of the following documents:
 
     * [Running Community Detection REST Service locally](Running-Community-Detection-REST-Service-locally)

     * [Running Community Detection REST Service on Rocky Linux](Running-Community-Detection-REST-Service-on-Rocky-Linux)


# Step 1 - Build Layout [Docker](docker) containers

The following containers take [CX](https://home.ndexbio.org/data-model/) as input and output a layout in [cartesianLayout](https://home.ndexbio.org/data-model/#cart_layout) format to standard out. Once built save these containers via ``docker save <CONTAINER NAME> -o xxx.tar``, copy to the service running the service and then run ``docker load -i xxx.tar``

 * [Cytoscape.js layouts](https://github.com/idekerlab/cdcytojslayout)

 * [IGraph layouts](https://github.com/idekerlab/cdigraphlayout)

 * [Networkx Spring layout](https://github.com/idekerlab/cdspringlayout)



# Step 2 - Configuration changes

To enable Community Detection REST service to mimic the Diffusion service, there needs to be a small configuration change to ``communitydetection.conf`` and the diffusion algorithm needs to be set in ``communitydetectionalgorithms.json``. This can be done by

 1. Uncomment or add ``communitydetection.diffusion.algorithm = networkheatdiffusion`` property to ``communitydetection.conf`` file
    
 1. Replace ``communitydetectionalgorithms.json`` file contents of this [file](https://raw.githubusercontent.com/cytoscape/communitydetection-rest-server/master/systemdservice/diffusionalgorithm.json)


# Step 3 - Test

  To check the service is looking for diffusion requests visit ``http://localhost:8180/cd/communitydetection/v1/status`` endpoint with a **GET** request and output should be similar to this:

  ``` 
  {
   "status":"ok",
   "pcDiskFull":1,
   "load":[0.0,-1.0,-1.0],
   "queuedTasks":0,
   "completedTasks":11,
   "canceledTasks":0,
   "restVersion":"0.8.1-SNAPSHOT"
  }
  ```

  To check that the diffusion service is working either run this curl command:

  ```
  # TODO FIX THIS
  # curl https://raw.githubusercontent.com/idekerlab/heat-diffusion/master/my_network.cx -o my_network.cx
  # curl -X POST -H "Content-Type: application/json" -H "accept: application/json" -d "@my_network.cx" -o "my_network.result.cx" "http://localhost:8180/cd/diffusion/diffusion"
  ```


 