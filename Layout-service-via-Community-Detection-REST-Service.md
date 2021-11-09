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

To enable Community Detection REST service to run layouts, the ``communitydetectionalgorithms.json`` must be set to the containers built earlier.

    
 1. Replace ``communitydetectionalgorithms.json`` file with contents of this [file](https://raw.githubusercontent.com/cytoscape/communitydetection-rest-server/master/systemdservice/layoutalgorithms.json)


# Step 3 - Test Status

  To check the service is up visit ``http://localhost:8180/cd/communitydetection/v1/status`` endpoint with a **GET** request and output should be similar to this:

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

# Step 4 - Run Layout


To run a [Networkx Spring layout](https://github.com/idekerlab/cdspringlayout) on a small test network invoke the following curl command: 

  ```
  curl -X POST "http://localhost:8180/cd/communitydetection/v1" -H "accept: application/json" -H "Content-Type: application/json" -d "{\"algorithm\":\"networkxspringlayout\",\"data\":[{\"numberVerification\":[{\"longNumber\":281474976710655}]},{\"metaData\":[{\"name\":\"nodeAttributes\",\"version\":\"1.0\"},{\"name\":\"cyGroups\",\"version\":\"1.0\"},{\"name\":\"cyTableColumn\",\"version\":\"1.0\"},{\"name\":\"edges\",\"version\":\"1.0\"},{\"name\":\"cyVisualProperties\",\"version\":\"1.0\"},{\"name\":\"cyHiddenAttributes\",\"version\":\"1.0\"},{\"name\":\"nodes\",\"version\":\"1.0\"},{\"name\":\"cyNetworkRelations\",\"version\":\"1.0\"},{\"name\":\"networkAttributes\",\"version\":\"1.0\"},{\"name\":\"cartesianLayout\",\"version\":\"1.0\"},{\"name\":\"edgeAttributes\",\"version\":\"1.0\"},{\"name\":\"tableVisualProperties\",\"version\":\"1.0\"},{\"name\":\"cySubNetworks\",\"version\":\"1.0\"}]},{\"cyTableColumn\":[{\"applies_to\":\"node_table\",\"n\":\"shared name\"},{\"applies_to\":\"node_table\",\"n\":\"name\"},{\"applies_to\":\"edge_table\",\"n\":\"shared name\"},{\"applies_to\":\"edge_table\",\"n\":\"shared interaction\"},{\"applies_to\":\"edge_table\",\"n\":\"name\"},{\"applies_to\":\"edge_table\",\"n\":\"interaction\"},{\"applies_to\":\"network_table\",\"n\":\"shared name\"},{\"applies_to\":\"network_table\",\"n\":\"name\"},{\"applies_to\":\"network_table\",\"n\":\"__Annotations\",\"d\":\"list_of_string\"}]},{\"networkAttributes\":[{\"n\":\"name\",\"v\":\"Network\"}]},{\"nodes\":[{\"@id\":190,\"n\":\"Node 4\"},{\"@id\":185,\"n\":\"Node 3\"},{\"@id\":180,\"n\":\"Node 2\"},{\"@id\":175,\"n\":\"Node 1\"}]},{\"edges\":[{\"@id\":210,\"s\":190,\"t\":185,\"i\":\"interacts with\"},{\"@id\":205,\"s\":190,\"t\":180,\"i\":\"interacts with\"},{\"@id\":200,\"s\":180,\"t\":185,\"i\":\"interacts with\"},{\"@id\":195,\"s\":175,\"t\":185,\"i\":\"interacts with\"}]},{\"edgeAttributes\":[{\"po\":210,\"n\":\"name\",\"v\":\"Node 4 (interacts with) Node 3\"},{\"po\":205,\"n\":\"name\",\"v\":\"Node 4 (interacts with) Node 2\"},{\"po\":200,\"n\":\"name\",\"v\":\"Node 2 (interacts with) Node 3\"},{\"po\":195,\"n\":\"name\",\"v\":\"Node 1 (interacts with) Node 3\"}]},{\"cartesianLayout\":[{\"node\":175,\"x\":-284,\"y\":-121},{\"node\":180,\"x\":-66,\"y\":-130},{\"node\":185,\"x\":-270,\"y\":-39},{\"node\":190,\"x\":-51,\"y\":-36}]},{\"cyVisualProperties\":[{\"properties_of\":\"network\",\"properties\":{\"NETWORK_ANNOTATION_SELECTION\":\"false\",\"NETWORK_BACKGROUND_PAINT\":\"#FFFFFF\",\"NETWORK_CENTER_X_LOCATION\":\"-1.0\",\"NETWORK_CENTER_Y_LOCATION\":\"0.0\",\"NETWORK_CENTER_Z_LOCATION\":\"0.0\",\"NETWORK_DEPTH\":\"0.0\",\"NETWORK_EDGE_SELECTION\":\"true\",\"NETWORK_FORCE_HIGH_DETAIL\":\"false\",\"NETWORK_HEIGHT\":\"489.0\",\"NETWORK_NODE_LABEL_SELECTION\":\"false\",\"NETWORK_NODE_SELECTION\":\"true\",\"NETWORK_SCALE_FACTOR\":\"1.0\",\"NETWORK_SIZE\":\"550.0\",\"NETWORK_WIDTH\":\"795.0\"}},{\"properties_of\":\"nodes:default\",\"properties\":{\"COMPOUND_NODE_PADDING\":\"10.0\",\"COMPOUND_NODE_SHAPE\":\"ROUND_RECTANGLE\",\"NODE_BORDER_PAINT\":\"#CCCCCC\",\"NODE_BORDER_STROKE\":\"SOLID\",\"NODE_BORDER_TRANSPARENCY\":\"255\",\"NODE_BORDER_WIDTH\":\"0.0\",\"NODE_CUSTOMGRAPHICS_1\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_2\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_3\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_4\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_5\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_6\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_7\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_8\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_9\":\"org.cytoscape.cg.model.NullCustomGraphics,0,[ Remove Graphics ],\",\"NODE_CUSTOMGRAPHICS_POSITION_1\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_2\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_3\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_4\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_5\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_6\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_7\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_8\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_POSITION_9\":\"C,C,c,0.00,0.00\",\"NODE_CUSTOMGRAPHICS_SIZE_1\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_2\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_3\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_4\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_5\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_6\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_7\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_8\":\"50.0\",\"NODE_CUSTOMGRAPHICS_SIZE_9\":\"50.0\",\"NODE_CUSTOMPAINT_1\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_1, name=Node Custom Paint 1)\",\"NODE_CUSTOMPAINT_2\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_2, name=Node Custom Paint 2)\",\"NODE_CUSTOMPAINT_3\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_3, name=Node Custom Paint 3)\",\"NODE_CUSTOMPAINT_4\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_4, name=Node Custom Paint 4)\",\"NODE_CUSTOMPAINT_5\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_5, name=Node Custom Paint 5)\",\"NODE_CUSTOMPAINT_6\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_6, name=Node Custom Paint 6)\",\"NODE_CUSTOMPAINT_7\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_7, name=Node Custom Paint 7)\",\"NODE_CUSTOMPAINT_8\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_8, name=Node Custom Paint 8)\",\"NODE_CUSTOMPAINT_9\":\"DefaultVisualizableVisualProperty(id=NODE_CUSTOMPAINT_9, name=Node Custom Paint 9)\",\"NODE_DEPTH\":\"0.0\",\"NODE_FILL_COLOR\":\"#89D0F5\",\"NODE_HEIGHT\":\"35.0\",\"NODE_LABEL_COLOR\":\"#000000\",\"NODE_LABEL_FONT_FACE\":\"SansSerif,plain,12\",\"NODE_LABEL_FONT_SIZE\":\"12\",\"NODE_LABEL_POSITION\":\"C,C,c,0.00,0.00\",\"NODE_LABEL_ROTATION\":\"0.0\",\"NODE_LABEL_TRANSPARENCY\":\"255\",\"NODE_LABEL_WIDTH\":\"200.0\",\"NODE_NESTED_NETWORK_IMAGE_VISIBLE\":\"true\",\"NODE_PAINT\":\"#1E90FF\",\"NODE_SELECTED\":\"false\",\"NODE_SELECTED_PAINT\":\"#FFFF00\",\"NODE_SHAPE\":\"ROUND_RECTANGLE\",\"NODE_SIZE\":\"35.0\",\"NODE_TRANSPARENCY\":\"255\",\"NODE_VISIBLE\":\"true\",\"NODE_WIDTH\":\"75.0\",\"NODE_X_LOCATION\":\"0.0\",\"NODE_Y_LOCATION\":\"0.0\",\"NODE_Z_LOCATION\":\"0.0\"},\"dependencies\":{\"nodeCustomGraphicsSizeSync\":\"true\",\"nodeSizeLocked\":\"false\"},\"mappings\":{\"NODE_LABEL\":{\"type\":\"PASSTHROUGH\",\"definition\":\"COL=name,T=string\"}}},{\"properties_of\":\"edges:default\",\"properties\":{\"EDGE_CURVED\":\"true\",\"EDGE_LABEL_COLOR\":\"#000000\",\"EDGE_LABEL_FONT_FACE\":\"Dialog,plain,10\",\"EDGE_LABEL_FONT_SIZE\":\"10\",\"EDGE_LABEL_ROTATION\":\"0.0\",\"EDGE_LABEL_TRANSPARENCY\":\"255\",\"EDGE_LABEL_WIDTH\":\"200.0\",\"EDGE_LINE_TYPE\":\"SOLID\",\"EDGE_PAINT\":\"#323232\",\"EDGE_SELECTED\":\"false\",\"EDGE_SELECTED_PAINT\":\"#FF0000\",\"EDGE_SOURCE_ARROW_SELECTED_PAINT\":\"#FFFF00\",\"EDGE_SOURCE_ARROW_SHAPE\":\"NONE\",\"EDGE_SOURCE_ARROW_SIZE\":\"6.0\",\"EDGE_SOURCE_ARROW_UNSELECTED_PAINT\":\"#000000\",\"EDGE_STACKING\":\"AUTO_BEND\",\"EDGE_STACKING_DENSITY\":\"0.5\",\"EDGE_STROKE_SELECTED_PAINT\":\"#FF0000\",\"EDGE_STROKE_UNSELECTED_PAINT\":\"#848484\",\"EDGE_TARGET_ARROW_SELECTED_PAINT\":\"#FFFF00\",\"EDGE_TARGET_ARROW_SHAPE\":\"NONE\",\"EDGE_TARGET_ARROW_SIZE\":\"6.0\",\"EDGE_TARGET_ARROW_UNSELECTED_PAINT\":\"#000000\",\"EDGE_TRANSPARENCY\":\"255\",\"EDGE_UNSELECTED_PAINT\":\"#404040\",\"EDGE_VISIBLE\":\"true\",\"EDGE_WIDTH\":\"2.0\",\"EDGE_Z_ORDER\":\"0.0\"},\"dependencies\":{\"arrowColorMatchesEdge\":\"false\"}}]},{\"metaData\":[{\"name\":\"nodeAttributes\",\"version\":\"1.0\"},{\"name\":\"cyGroups\",\"version\":\"1.0\"},{\"name\":\"cyTableColumn\",\"elementCount\":9,\"version\":\"1.0\"},{\"name\":\"edges\",\"elementCount\":4,\"idCounter\":210,\"version\":\"1.0\"},{\"name\":\"cyVisualProperties\",\"elementCount\":3,\"version\":\"1.0\"},{\"name\":\"cyHiddenAttributes\",\"version\":\"1.0\"},{\"name\":\"nodes\",\"elementCount\":4,\"idCounter\":190,\"version\":\"1.0\"},{\"name\":\"cyNetworkRelations\",\"version\":\"1.0\"},{\"name\":\"networkAttributes\",\"elementCount\":1,\"version\":\"1.0\"},{\"name\":\"cartesianLayout\",\"elementCount\":4,\"version\":\"1.0\"},{\"name\":\"edgeAttributes\",\"elementCount\":4,\"version\":\"1.0\"},{\"name\":\"tableVisualProperties\",\"version\":\"1.0\"},{\"name\":\"cySubNetworks\",\"version\":\"1.0\"}]},{\"status\":[{\"error\":\"\",\"success\":true}]}]}"
  ```

Output should be similar to this:

```
{
  "id": "eb67be02-7c77-407e-a56e-f8da2da3cccd"
}
```

To get results call this until complete status (replace ``eb67be02-7c77-407e-a56e-f8da2da3cccd`` with task id):

```
curl -X GET "http://cytolayouts.ucsd.edu/cd/communitydetection/v1/eb67be02-7c77-407e-a56e-f8da2da3cccd" -H "accept: application/json"
```

The result when complete will look like this:

```
{
  "id": "eb67be02-7c77-407e-a56e-f8da2da3cccd",
  "status": "complete",
  "message": null,
  "progress": 100,
  "wallTime": 1554,
  "startTime": 1636486533529,
  "result": [
    {
      "node": 190,
      "x": -135.21461806922755,
      "y": -32.629141391071194
    },
    {
      "node": 185,
      "x": 403.2768180320518,
      "y": -138.89779587693374
    },
    {
      "node": 180,
      "x": -342.3881360485833,
      "y": -328.4730627319952
    },
    {
      "node": 175,
      "x": 74.32593608575911,
      "y": 500
    }
  ]
}
```
 
The contents of ``result`` can be set as the value for the [cartesianLayout](https://home.ndexbio.org/data-model/#cart_layout) aspect in the [CX](https://home.ndexbio.org/data-model)