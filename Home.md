# Implemented functions 20150303

## Manage connections

> For the following functions a user must be **DBA** or member of the group **couchebase**.

```xquery
couchbase:connect($connection as xs:string) as xs:string
```
Connect to Couchbase server. Returns the identifier **clusterId** of the cluster connection, to be used in subsequent calls.

For performance reasons, the class `CouchbaseEnvironment` is used, as recommended in the [documentation](http://docs.couchbase.com/developer/java-2.1/managing-connections.html) (paragraph _Sharing Resources_).

The `connection string` URL has the format of `couchbase://<hostname>:<portnr?param1=value1&param2=value2`

The other supported URL schemes are `couchbase`, `couchbases` (SSL secured connections) and `http`.

> The documentation is unclear about supported parameters etc. To be continued.

```xquery
couchbase:close($clusterId as xs:string) as empty()
```
Close and shutdown the Couchbase connection.

```xquery
couchbase:list-cluster-ids() as xs:string*
```
Get all Couchbase clusterIds.

## Bucket operations

```xquery
couchbase:insert-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string, $parameters as map?) 
as xs:boolean
```
Create new bucket in database. The supported parameters in the map are defined in the [Java Driver](http://docs.couchbase.com/sdk-api/couchbase-java-client-2.1.1/com/couchbase/client/java/cluster/BucketSettings.html):

```
"enableFlush":   boolean
"indexReplicas": boolean
"password":      string
"port":          int
"quota":         int
"replicas":      int
"type":          string "couchbase" or "memcached"
```

```xquery
couchbase:remove-bucket($clusterId as xs:string, $bucket as xs:string?, 
$username as xs:string, $password as xs:string) as xs:boolean
```
Remove bucket from database.

```xquery
couchbase:list-buckets($clusterId as xs:string, $username as xs:string, 
$password as xs:string) as xs:string*
```
Get names of all buckets.

## Document operations

```xquery
couchbase:get($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Retrieve document from bucket.

```xquery
couchbase:insert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Insert JSON formatted document into bucket.

```xquery
couchbase:remove($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Remove document from bucket.

```xquery
couchbase:upsert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Update document or Insert document when not existent yet in bucket.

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