The **[CX2](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html)** format is a [JSON](http://www.json.org/) format used by [NDEx](https://ndexbio.org) as an exchange format. 

**[Full documentation on CX2 format can be found here](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html)**

The **[CX2](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html)** format follows this structure:

```Text
[
  <CX descriptor>,
  <Optional pre-metadata>,
  <aspect data block 1>,
  <aspect data block 2>,
  ...
  <aspect data block N>,
  <Optional post-metadata>,
  <status Aspect>
]
```

**[Full documentation on CX2 format can be found here](https://cytoscape.org/cx/cx2/specification/2022/12/01/cytoscape-exchange-format-specification-(version-2).html))**

Example of CX2 of a network with single node:

```Json
[
  {
    "CXVersion": "2.0",
    "hasFragments": false
  },
  {
    "metaData": [
      {
        "name": "attributeDeclarations",
        "elementCount": 1
      },
      {
        "name": "nodes",
        "elementCount": 1
      }
    ]
  },
  {
    "attributeDeclarations": [
      {
        "nodes": {
          "represents": {
            "a": "r",
            "d": "string"
          },
          "name": {
            "a": "n",
            "d": "string"
          }
        }
      }
    ]
  },
  {
    "nodes": [
      {
        "id": 0,
        "v": {
          "n": "node1",
          "r": "node1"
        }
      }
    ]
  },
  {
    "status": [
      {
        "success": true
      }
    ]
  }
]
```

An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Json
{
  "algorithm" : "somealgo",
  "data" : {
             cx2: 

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
  "result": [
            {"numberVerification": [{"longNumber": 281474976710655}]},
            {"metaData": [{"name": "nodes",
                           "elementCount": 1,
                           "idCounter": 1,
                           "version": "1.0",
                           "consistencyGroup": 1,
                           "properties": []}]},
            {"nodes": [{"@id": 0,
                        "n": "node1",
                        "r": "node1"}]},
            {"status": [{"error": "", "success": true}]}
           ]
}
```

