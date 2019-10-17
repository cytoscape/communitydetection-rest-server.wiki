The **[CX](https://home.ndexbio.org/data-model/)** format is a JSON format used by [NDEx](https://ndexbio.org) as an exchange format. 

```Text
[
<aspect-fragment 1>,
….
<aspect-fragment N>,
<post-metadata>
<status aspect>
]
```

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