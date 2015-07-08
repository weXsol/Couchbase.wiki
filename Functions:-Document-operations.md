### get 

> the functions on this page can use the bucket password when this password is set on the `connect` function.

```xquery
couchbase:get($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Retrieve document from bucket.

### insert

```xquery
couchbase:insert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Insert JSON formatted document into bucket.

### remove

```xquery
couchbase:remove($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string) as xs:string?
```
Remove document from bucket.

### upsert

```xquery
couchbase:upsert($clusterId as xs:string, $bucket as xs:string?, 
$documentName as xs:string, $payload as xs:string) as empty()
```
Update existing document or insert as new document when not existent yet in bucket.


### Example
For some examples see the [unit tests](https://github.com/dizzzz/Couchbase/blob/master/java/test/src/org/exist/couchbase/test/xquery/upsert.xql)