The **EDGELIST** format is a simple tab delimited format as follows:

```Bash
SOURCE1\tTARGET1\t(OPTIONAL WEIGHT)\nSOURCE2\tTARGET2\t(OPTIONAL WEIGHT)\n...
```

Example no weight:

```Bash
1\t2\n1\t3\n2\t4\n
```

Example with weights:

```Bash
1\t2\t0.5\n1\t3\t0.4\n2\t4\t0.6\n
```

An example json payload of this data to the service:

```Bash
{
  "algorithm": "louvain",
  "data": "1\t2\n1\t3\n2\t4\n"
}
```