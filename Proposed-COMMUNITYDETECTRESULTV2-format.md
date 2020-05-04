The **COMMUNITYDETECTRESULTV2** format is a JSON output format that puts the original [COMMUNITYDETECTRESULT](COMMUNITYDETECTRESULTV-format) format into a string pointed to by the key: ``communityDetectionResult`` and includes another JSON document that is a CX2.0 fragment named ``nodeAttributesAsCX2`` that holds additional attributes to annotate the nodes of the cluster.

```Bash
{ 
  "communityDetectionResult": "SOURCE1,TARGET1,NODETYPE;SOURCE2,TARGET2,NODETYPE;...",
  "nodeAttributesAsCX2": {
                          "attributeDeclarations": {},
                          "nodes": [],
  }
}
```

Example:

```Bash
6,5,c-c;5,4,c-m;\nNODECOLUMNS,Rank===Integer,PValue===Double;6,1,0.3;5,2,0.003\n
```


An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Bash
{
  "algorithm": "louvain",
  "data": "6,5,c-c;5,4,c-m;\nNODECOLUMNS,Rank===Integer,PValue===Double;6,1,0.3;5,2,0.003\n"
}
```

An example [JSON](http://www.json.org/) result of this data:

```Bash
{
  "id":"f0dd918a-0a8e-4cc4-8c8e-d80b66f0feed",
  "status":"complete",
  "message":null,
  "progress":100,
  "wallTime":1365,
  "startTime":1568828290081,
  "result":"6,5,c-c;5,4,c-m;\nNODECOLUMNS,Rank===Integer,PValue===Double;6,1,0.3;5,2,0.003\n"
}
```

## Breakdown of result data

This section describes the data in the **result** output above.

```Bash
SOURCE,TARGET,NODETYPE;...\nNODECOLUMNS,COL===COLTYPE;SOURCE,COLVAL;...\n
```

* **SOURCE** ID of a node and matches the id from input [EDGELIST](EDGELIST-format)
* **TARGET** ID of a node and matches the id from input [EDGELIST](EDGELIST-format)
* **NODETYPE** Describes how **SOURCE** and **TARGET** relate
  * **X-Y** The first value **X** corresponds to **SOURCE** and **Y** corresponds to **TARGET**
  * `c` means the node is a community (aka a cluster). If `c` is in **Y** it means that the **TARGET** node is a child community of **SOURCE**
  * `m` means the node is a member and is only ever set in **Y** and should be read as the **TARGET** is a member of **SOURCE**

**For example:**

```Bash
6,4,c-c;4,3,c-m\nNODECOLUMNS,Rank===Integer,PValue===Double;6,1,0.3;5,2,0.003\n
```

The above **result** says there are two communities `node 6 and node 4` and that `node 4` is a child community of `node 6` and that `node 3` is a member of `node 4` community.

Graph of example above:

![Graph of example community above](images/simplecommunity.png)

