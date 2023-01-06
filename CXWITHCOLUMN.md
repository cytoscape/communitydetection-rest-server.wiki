The **CXWITHCOLUMN** format is a JSON format that contains a column name and CX document:

```Bash
{ 
 "column": COLUMN_NAME,
 "cx" : CX
}
```

Example column not set:

```Bash
{ 
 "column": "myweightcol",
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

Example with column set:

```Bash
{ 
 "column": "",
 "cx" : [
          {"numberVerification": [{"longNumber": 281474976710655}]},
          {"metaData": [{"name": "nodeAttributes",
                         "elementCount": 1,
                         "version": "1.0"},
                        {"name": "nodes",
                         "elementCount": 1,
                         "idCounter": 1,
                         "version": "1.0",
                         "consistencyGroup": 1,
                         "properties": []}]},
           {"nodes": [{"@id": 0,
                       "n": "node1",
                       "r": "node1"}]},
           {"nodeAttributes": [{"po": 0,
                                "n": "myweightcol",
                                "v": "0.5",
                                "d": "double"}]},
           {"status": [{"error": "", "success": true}]}
         ]
}
```

An example json payload of this data to the service:

```Bash
{
  "algorithm": "cxtoedgelist",
  "data": { 
            "column": "",
            "cx" : [
                    {"numberVerification": [{"longNumber": 281474976710655}]},
                    {"metaData": [{"name": "nodeAttributes",
                                   "elementCount": 1,
                                   "version": "1.0"},
                                  {"name": "nodes",
                                   "elementCount": 1,
                                   "idCounter": 1,
                                   "version": "1.0",
                                   "consistencyGroup": 1,
                                   "properties": []}]},
                    {"nodes": [{"@id": 0,
                                "n": "node1",
                                "r": "node1"}]},
                    {"nodeAttributes": [{"po": 0,
                                         "n": "myweightcol",
                                         "v": "0.5",
                                         "d": "double"}]},
                    {"status": [{"error": "", "success": true}]}
                   ]
          }
}
```