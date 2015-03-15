# Implemented functions 20150303

## Query

```xquery
couchbase:query($clusterId as xs:string, $bucket as xs:string?, 
$design as xs:string, $view as xs:string, $parameters as map?) 
as xs:string*
```
Execute a [View Query](http://docs.couchbase.com/admin/admin/Views/views-querying.html) in the database. The supported parameters in the map are defined by the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/view/ViewQuery.html):

```
 "debug":          boolean
 "descending":     boolean
 "development":    boolean
 "endkey":         string
 "endkey_docid":   string
 "group":          boolean
 "group_level":    int
 "inclusive_end":  boolean
 "key":            string
 "limit":          int
 "reduce":         boolean
 "skip":           int
 "startkey":       string
 "startkey_docid": string
```