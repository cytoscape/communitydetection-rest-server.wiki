The **MAPPEDTERMJSON** format is a [JSON](https://json.org/) formatted text containing a mapping of a [GENELIST](GENELIST-format) to a Term. 


**NOTE:** **term_size** may not exist everywhere yet.
**NOTE:** **jaccard** may not exist everywhere yet.

Format:

```Text
{"name":"<TERM NAME>",
 "sourceDatabase": "<IS THE NAME OF THE DATASOURCE>",
 "sourceTermId": "<IS THE ID FOR THE ENRICHED TERM/FUNCTIONAL CATEGORY IN ITS NATIVE NAMESPACE>",        
 "p_value":<PVALUE>,
 "jaccard":<JACCARD OR OVERLAP FOR TERM>,
 "description":"<DESCRIPTION, IF ANY, FOR TERM>",
 "term_size":<NUMBER OF GENES ASSOCIATED WITH TERM>,
 "intersections":["<LIST OF GENES USED TO GET TERM>"]}
```

Example:

```Json
{
 "name": "beta-mannosidosis",
 "sourceDatabase": "Jensen_DISEASES",
 "sourceTermId": "GO:12345",
 "p_value": 1.0,
 "jaccard": 0.5,
 "description": "",
 "term_size": 4,
 "intersections": ["BCL2"]
}
```

An example [JSON](https://json.org/) payload of this data sent to the service:

```Json
{
  "algorithm": "somealgo",
  "data": {
           "name": "beta-mannosidosis",
           "sourceDatabase": "Jensen_DISEASES",
           "sourceTermId": "GO:12345",
           "p_value": 1.0,
           "jaccard": 0.1,
           "description": "",
           "term_size": 3,
           "intersections": ["BCL2"]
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
  "result": {
             "name": "beta-mannosidosis",
             "sourceDatabase": "Jensen_DISEASES",
             "sourceTermId": "GO:12345",
             "p_value": 1.0,
             "jaccard": 0.2,
             "description": "",
             "term_size": 6,
             "intersections": ["BCL2"]
            }
}
```
