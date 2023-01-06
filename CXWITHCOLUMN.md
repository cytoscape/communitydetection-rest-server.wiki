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
 "column": "",
 "cx" : CX
}
```

Example with column set:

```Bash
{ 
 "column": "",
 "cx" : CX
}
```

An example json payload of this data to the service:

```Bash
{
  "algorithm": "louvain",
  "data": { 
            "column": "",
            "cx" : CX
           }
}
```