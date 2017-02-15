## Beer example

To be able the scripts below, the example data need to be uploaded into the database. This can be done using the [Couchbase web console](http://127.0.0.1:8091/ui/index.html). Please note that the following examples are simplified, e.g. no database connections are closed. The examples can be run by a DBA or anyone in the _couchbase_ group

### Setup Index

Out of the box there are no indices defined for this example. The first step is to create these, this can be done with the following query

```xquery
xquery version "3.1";

import module namespace couchbase = "http://exist-db.org/couchbase/db" 
                at "java:org.exist.couchbase.xquery.CouchbaseModule";
                               
let $clusterId := couchbase:connect("couchbase://localhost")
                               
return couchbase:n1ql($clusterId, "beer-sample", 
       'CREATE PRIMARY INDEX ON `beer-sample` USING GSI;";')
```

### Execute simple query

Now the following query can be executed:

```xquery
xquery version "3.1";

import module namespace couchbase = "http://exist-db.org/couchbase/db" 
                at "java:org.exist.couchbase.xquery.CouchbaseModule";
                              
let $clusterId := couchbase:connect("couchbase://localhost")
                              
return couchbase:n1ql($clusterId, "beer-sample", 
       'SELECT name FROM `beer-sample` WHERE  brewery_id ="mishawaka_brewing";')
```

result:

```json
{
  "name" : "Four Horsemen Ale"
}
{
  "name" : "INDIAna Pale Ale"
}
{
  "name" : "Kolsch"
}
{
  "name" : "Lake Effect Pale Ale"
}
{
  "name" : "Raspberry Wheat Ale"
}
{
  "name" : "Wall Street Wheat Ale"
}
```

example taken from [Running Your First N1QL Query](https://developer.couchbase.com/documentation/server/current/getting-started/first-n1ql-query.html)

### Connection cleanup

```xquery
xquery version "3.1";

import module namespace couchbase = "http://exist-db.org/couchbase/db" 
                at "java:org.exist.couchbase.xquery.CouchbaseModule";
                              
for $clusterId in couchbase:list-cluster-ids()
return
    couchbase:close($clusterId)
```