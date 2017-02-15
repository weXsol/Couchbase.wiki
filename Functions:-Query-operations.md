### n1ql

This the the most powerful query type of Couchbase. [Quote](https://blog.couchbase.com/n1ql-samples/):

"N1QL is the first language to combine the flexibility of JSON with power of SQL queries. With N1QL you can run SQL like queries against your CB data without the need to pre-build views. N1QL enables advanced ad-hoc document queries in a familiar query language."

Read here for [the query-language reference](https://developer.couchbase.com/documentation/server/current/n1ql/n1ql-language-reference/index.html), and [here](https://gist.github.com/martinesmann/6eb50d033436decdfe3c#file-n1ql_samples-sql) for a large set of examples.

```xquery
couchbase:n1ql($clusterId as xs:string, $bucket as xs:string?, 
               $n1ql as xs:string) as map(*)*
```

### query

This function executes a map-reduce function (stored in the design document) on a specific view:

```xquery
couchbase:query($clusterId as xs:string, $bucket as xs:string?, 
                $design as xs:string, $view as xs:string, 
                $parameters as map(*)?) as map(*)*
```

Execute a [View Query](http://docs.couchbase.com/admin/admin/Views/views-querying.html) in the database. The supported parameters in the map are defined by the setter methods in the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/view/ViewQuery.html):

Parameter | Value type
----------|-----------
debug | xs:boolean
descending | xs:boolean
development | xs:boolean
endkey | xs:string
endkey_docid | xs:string
group | xs:boolean
group_level | xs:integer
inclusive_end | xs:boolean
key | xs:string
limit | xs:integer
reduce | xs:boolean
skip | xs:integer
startkey | xs:string
startkey_docid | xs:string

### Examples
For some examples see the [unit tests](https://github.com/dizzzz/Couchbase/blob/master/java/test/src/org/exist/couchbase/test/xquery/query.xql)