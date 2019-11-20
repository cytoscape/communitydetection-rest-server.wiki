The **TREEGENELIST** format is in the following JSON format:

```Text
[ {"id": <ID OF NODE>, 
   "parentId": <ID OF PARENT NODE>,
   "geneList": [ "<GENE 1 NAME>","<GENE 2 NAME>"]
  },...
]
```

Example:

```Text
[ {
   "id": 1, 
   "parentId": 0,
   "geneList": [ "APAF1","BLC2","BIRC2","BIRC3"]
  },{
   "id": 2, 
   "parentId": 0,
   "geneList": [ "AKT1","TP53"]
  }
]
```

An example [JSON](https://json.org/) payload of this data sent to the service:

```Json
{
  "algorithm": "somealgo",
  "data": [ {
             "id": 1, 
             "parentId": 0,
             "geneList": [ "APAF1","BLC2","BIRC2","BIRC3"]
            },{
             "id": 2, 
             "parentId": 0,
             "geneList": [ "AKT1","TP53"]
           }
          ]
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
  "result":[ {
             "id": 1, 
             "parentId": 0,
             "geneList": [ "APAF1","BLC2","BIRC2","BIRC3"]
            },{
             "id": 2, 
             "parentId": 0,
             "geneList": [ "AKT1","TP53"]
           }
          ]
}
```