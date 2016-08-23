Modify RUNALL.sh script to fetch each co-author network from Pubmed as well as Pubmed Central. 

```
#! /usr/bin/env bash
set -u
set -e

# Output file here
$OUTFILE
[[ -d $OUTFILE ]] || mkdir "$OUTFILE"

# Terms here
arr="igraph graphlab neo4j graphviz gephi visant cytoscape pathway+studio IPA+Ingenuity+Pathway+Analysis"
...
```