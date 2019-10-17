The **[CX](https://home.ndexbio.org/data-model/)** format is a [JSON](http://www.json.org/) format used by [NDEx](https://ndexbio.org) as an exchange format. 

**[Full documentation on CX format can be found here](https://home.ndexbio.org/data-model/)**

The **[CX](https://home.ndexbio.org/data-model/)** format follows this structure:

```Text
[
<aspect-fragment 1>,
….
<aspect-fragment N>,
<post-metadata>
<status aspect>
]
```

**[Full documentation on CX format can be found here](https://home.ndexbio.org/data-model/)**

Example of CX of a network with single node:

```Json
[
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
```

An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Json
{
  "algorithm" : "somealgo",
  "data" : [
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

An example [JSON](http://www.json.org/) payload of this data sent to the service:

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

