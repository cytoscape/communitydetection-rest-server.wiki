[HCX format](https://docs.google.com/document/d/1zRWZW8F0zBvV5r_7JsgKfjN6-yH0GWwVWh7XuytmoNQ/edit#heading=h.979nwc8qpa9r) is an expansion of [CX2](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html) format to support hierarchies. 

**WARNING:** This example may contain errors

**Partial** example [JSON](http://www.json.org/) payload of this data sent to the service:

```Json
{
  "algorithm" : "somealgo",
  "data" : { [{"CXVersion": "2.0", "hasFragments": false },
              {"metaData": [{"name": "attributeDeclarations", "elementCount": 1},
                            {"name": "nodes", "elementCount": 1 },
                            {"name": "networkAttributes","elementCount":1}]},
              {"attributeDeclarations": [{"nodes": {"represents": {"a": "r", "d": "string"},
                                                    "name": {"a": "n", "d": "string" },
                                                    "ndexHierarchy::isRoot":{"d":"boolean"},
                                                    "ndexHierarchy::memberEdges":{"d":"list_of_long"}},
                                          "networkAttributes":{"ndexSchema":{"d":"string"},
                                                               "ndexHierarchy::modelFileCount":{"d":"integer"},
                                                               "ndexHierarchy::interactionNetworkUUID":{"d":"string"},
                                                               "ndexHierarchy::interactionNetworkHost":{"d":"string"}}]},
              {"networkAttributes": [{"ndexSchema":"hierarchy_v0.1",
                                      "ndexHierarchy::modelFileCount":"2",
                                      "ndexHierarchy::interactionNetworkUUID":"41b3d77e-c8c4-465b-9aa6-ba2465e2ade5",
                                      "ndexHierarchy::interactionNetworkHost":"ndexbio.org"}]}
              {"nodes": [{"id": 0, "v": {"n": "node1", "r": "node1",
                                         "ndexHierarchy::isRoot": "true",
                                         "ndexHierarchy::memberEdges": ["1","2","5"]}}]},
              {"status": [{"success": true}]}]
           }
}
```

An example [JSON](http://www.json.org/) result of this data:

```Json
{
  "id":"f0dd918a-0a8e-4cc4-8c8e-d80b66f0feed",
  "status":"complete",
  "message":null,
  "progress":100,
  "wallTime":1365,
  "startTime":1568828290081,
  "result": { [{"CXVersion": "2.0", "hasFragments": false },
              {"metaData": [{"name": "attributeDeclarations", "elementCount": 1},
                            {"name": "nodes", "elementCount": 1 },
                            {"name": "networkAttributes","elementCount":1}]},
              {"attributeDeclarations": [{"nodes": {"represents": {"a": "r", "d": "string"},
                                                    "name": {"a": "n", "d": "string" },
                                                    "ndexHierarchy::isRoot":{"d":"boolean"},
                                                    "ndexHierarchy::memberEdges":{"d":"list_of_long"}},
                                          "networkAttributes":{"ndexSchema":{"d":"string"},
                                                               "ndexHierarchy::modelFileCount":{"d":"integer"},
                                                               "ndexHierarchy::interactionNetworkUUID":{"d":"string"},
                                                               "ndexHierarchy::interactionNetworkHost":{"d":"string"}}]},
              {"networkAttributes": [{"ndexSchema":"hierarchy_v0.1",
                                      "ndexHierarchy::modelFileCount":"2",
                                      "ndexHierarchy::interactionNetworkUUID":"41b3d77e-c8c4-465b-9aa6-ba2465e2ade5",
                                      "ndexHierarchy::interactionNetworkHost":"ndexbio.org"}]}
              {"nodes": [{"id": 0, "v": {"n": "node1", "r": "node1",
                                         "ndexHierarchy::isRoot": "true",
                                         "ndexHierarchy::memberEdges": ["1","2","5"]}}]},
              {"status": [{"success": true}]}]

           }
}
```

**[Full documentation on HCX format can be found here](https://docs.google.com/document/d/1zRWZW8F0zBvV5r_7JsgKfjN6-yH0GWwVWh7XuytmoNQ/edit#heading=h.979nwc8qpa9r)**

