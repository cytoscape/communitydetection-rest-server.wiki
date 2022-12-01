The **CXMATE_OUTPUT** format is a [JSON](https://json.org) document that contains a network in [CX](CX-format) format:

**NOTE:** For diffusion, attributes are added to the nodes. TODO, need to document this below

```Text
{
  "data": [
           <aspect-fragment 1>,
           ….
           <aspect-fragment N>,
           <post-metadata>
           <status aspect>
          ]
  "errors": []
}
```

Example:

```Text
{
 "data": [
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
        ],
 "errors": []
}
```

An example [JSON](https://json.org/) payload of this data sent to the service:

```Json
{
  "algorithm": "cddiffusion",
  "data": {"data": [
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
                   ],
               "errors": []
          }
}
```

An example [JSON](https://json.org/) result of this data:

```Json
{
  "id":"f0dd918a-0a8e-4cc4-8c8e-d80b66f0feed",
  "status":"complete",
  "message":null,
  "progress":100,
  "wallTime":1365,
  "startTime":1568828290081,
  "result": {"data": [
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
                   ],
               "errors": []
           }
}
```