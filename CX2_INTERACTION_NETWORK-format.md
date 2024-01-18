This format is [JSON](http://www.json.org/) with [JSON Object](https://www.w3schools.com/js/js_json_objects.asp) named **interactionNetwork** and a list named **cx2** 

* **cx2** contains a network in **[CX2 format](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html)** 

* **interactionNetwork** contains a single [JSON](http://www.json.org/) string named **uuid**

**WARNING:** This example may contain errors

An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Json
{
  "algorithm" : "somealgo",
  "data" : {
             "cx2": [{"CXVersion": "2.0", "hasFragments": false },
                     {"metaData": [{"name": "attributeDeclarations", "elementCount": 1},
                     {"name": "nodes", "elementCount": 1 }]},
                     {"attributeDeclarations": [{"nodes": {"represents": {"a": "r", "d": "string"},
                                                 "name": {"a": "n", "d": "string" }}}]},
                     {"nodes": [{"id": 0, "v": {"n": "node1", "r": "node1"}}]},
                     {"status": [{"success": true}]}],
             "interactionNetworkUUID": { "uuid": "604cd18d-7eaa-44df-939e-a0360a59ea58"}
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
  "result": {
             "cx2": [{"CXVersion": "2.0", "hasFragments": false },
                     {"metaData": [{"name": "attributeDeclarations", "elementCount": 1},
                     {"name": "nodes", "elementCount": 1 }]},
                     {"attributeDeclarations": [{"nodes": {"represents": {"a": "r", "d": "string"},
                                                 "name": {"a": "n", "d": "string" }}}]},
                     {"nodes": [{"id": 0, "v": {"n": "node1", "r": "node1"}}]},
                     {"status": [{"success": true}]}],
             "interactionNetworkUUID": { "uuid": "604cd18d-7eaa-44df-939e-a0360a59ea58"}
           }
}
```

**[Full documentation on CX2 format can be found here](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html)**

