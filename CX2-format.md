The **[CX2](https://cytoscape.org/cx/cx2/specification/cytoscape-exchange-format-specification-(version-2)/)** format is a [JSON](http://www.json.org/) format used by [NDEx](https://ndexbio.org) as an exchange format. 

In this case we always put the CX2 network into a list element

**Overall structure**
```Text
[[
  <CX descriptor>,
  <Optional pre-metadata>,
  <aspect data block 1>,
  <aspect data block 2>,
  ...
  <aspect data block N>,
  <Optional post-metadata>,
  <status Aspect>
]]
```


Example of CX2 of a network with two nodes and an edge:

```Json
[[{"CXVersion": "2.0", "hasFragments": false}, 
 {"metaData": [{"elementCount": 1, "name": "attributeDeclarations"}, 
 {"elementCount": 2, "name": "nodes"}, {"elementCount": 1, "name": "edges"}]}, 
 {"attributeDeclarations": [{"nodes": {"name": {"d": "string"}, "age": {"d": "integer"}}, "edges": {"weight": {"d": "double"}}}]}, 
 {"nodes": [{"id": 0, "v": {"name": "node 1", "age": 5}}, {"id": 1, "v": {"name": "node 2", "age": 10}}]}, 
 {"edges": [{"id": 0, "s": 0, "t": 1, "v": {"weight": 0.3}}]}, {"status": [{"error": "", "success": true}]}]]
```

An example [JSON](http://www.json.org/) payload of this data sent to the service:

```Json
{
  "algorithm" : "somealgo",
  "data" : [[{"CXVersion": "2.0", "hasFragments": false}, {"metaData": [{"elementCount": 1, "name": "attributeDeclarations"}, 
            {"elementCount": 2, "name": "nodes"}, {"elementCount": 1, "name": "edges"}]}, {"attributeDeclarations": [{"nodes": {"name": 
            {"d": "string"}, "age": {"d": "integer"}}, "edges": {"weight": {"d": "double"}}}]}, 
            {"nodes": [{"id": 0, "v": {"name": "node 1", "age": 5}}, {"id": 1, "v": {"name": "node 2", "age": 10}}]}, 
            {"edges": [{"id": 0, "s": 0, "t": 1, "v": {"weight": 0.3}}]}, {"status": [{"error": "", "success": true}]}]]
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
  "result": [[{"CXVersion": "2.0", "hasFragments": false}, {"metaData": [{"elementCount": 1, "name": "attributeDeclarations"}, 
            {"elementCount": 2, "name": "nodes"}, {"elementCount": 1, "name": "edges"}]}, {"attributeDeclarations": [{"nodes": {"name": 
            {"d": "string"}, "age": {"d": "integer"}}, "edges": {"weight": {"d": "double"}}}]}, 
            {"nodes": [{"id": 0, "v": {"name": "node 1", "age": 5}}, {"id": 1, "v": {"name": "node 2", "age": 10}}]}, 
            {"edges": [{"id": 0, "s": 0, "t": 1, "v": {"weight": 0.3}}]}, {"status": [{"error": "", "success": true}]}]]
}
```

