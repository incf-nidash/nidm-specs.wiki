### Virtuoso servers

1. http://computor.mit.edu:8890/sparql

### Example Queries

1. Return named graphs in a virtuoso server

```
SELECT DISTINCT ?namedgraph ?label
WHERE {
  GRAPH ?namedgraph { ?s ?p ?o }
  OPTIONAL { ?namedgraph rdfs:label ?label }
}
ORDER BY ?namedgraph
```

