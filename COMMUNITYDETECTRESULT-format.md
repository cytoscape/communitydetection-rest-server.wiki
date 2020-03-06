The **COMMUNITYDETECTRESULT** format is an output format that is a simple comma and semi-colon delimited format as follows:

```Bash
SOURCE1,TARGET1,NODETYPE;SOURCE2,TARGET2,NODETYPE;...
```

Example:

```Bash
6,5,c-c;5,4,c-m;\n
```


An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Bash
{
  "algorithm": "louvain",
  "data": "6,5,c-c;5,4,c-m;\n"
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
  "result":"6,5,c-c;5,4,c-m;\n"
}
```

### Breakdown of result

```Bash
SOURCE,TARGET,NODETYPE
```

* **SOURCE** ID of a node and matches the id from input [EDGELIST](EDGELIST-format)
* **TARGET** ID of a node and matches the id from input [EDGELIST](EDGELIST-format)
* **NODETYPE** Describes how **SOURCE** and **TARGET** relate
  * **X-Y** The first value **X** corresponds to **SOURCE** and **Y** corresponds to **TARGET**
  * `c` means the node is a community (aka a cluster)
  * `m` means the node is a member and is only ever set in **Y** and should be read as the **TARGET** is a member of **SOURCE**


