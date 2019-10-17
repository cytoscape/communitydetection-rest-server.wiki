The **GENELIST** format is a simple comma delimited format:

```Text
GENE1,GENE2,GENE3,GENE4
```

Example:

```Text
APAF1,BCL2,BID,BIRC2,BIRC3
```

An example [JSON](https://json.org/) payload of this data sent to the service:

```Json
{
  "algorithm": "cdenrichrgenestoterm",
  "data": "APAF1,BCL2,BID,BIRC2,BIRC3"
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
  "result":"APAF1,BCL2,BID,BIRC2,BIRC3"
}
```