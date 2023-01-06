The **CXWITHCOMMUNITYDETECTRESULTV2** format is a JSON format that CX and COMMUNITYDETECTRESULTV2:

```Bash
{ 
 "communityDetectResultV2": { 
                             "communityDetectionResult": "SOURCE1,TARGET1,NODETYPE;SOURCE2,TARGET2,NODETYPE;...",
                             "nodeAttributesAsCX2": {
                                                     "attributeDeclarations": {},
                                                     "nodes": []}
                            }
 "cx" : CX
}
```

Example column not set:

```Bash
{ 
 "communityDetectResultV2": TODO...,
 "cx" : [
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



An example json payload of this data to the service:

```Bash
{
  "algorithm": "cxtoedgelist",
  "data": { 
            "communityDetectResultV2": TODO...,
            "cx" : [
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
}
```