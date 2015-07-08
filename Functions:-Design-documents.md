```xquery
couchbase:list-design-documents($clusterId as xs:string, 
  $bucketname as xs:string?) as xs:string*
```

```xquery
couchbase:get-design-document($clusterId as xs:string, 
  $bucketname as xs:string?, $design-document-name  as xs:string) as xs:string
```

```xquery
couchbase:delete-design-document($clusterId as xs:string, 
  $bucketname as xs:string?, $design-document-name  as xs:string) as xs:boolean
```

```xquery
couchbase:upsert-design-document($clusterId as xs:string, 
  $bucketname as xs:string?, $design-document-name  as xs:string, 
  $designdoc as xs:string) as xs:string
```

```xquery
couchbase:insert-design-document($clusterId as xs:string, 
  $bucketname as xs:string?, $design-document-name  as xs:string, 
  $designdoc as xs:string) as xs:string
```

example design document:
```json
{
 "views": {
 "byloc": {
 "map": "function (doc, meta) { if (meta.type == \"json\") { emit(doc.city, doc.sales);  } else { emit([\"blob\"]);  } }"
 } } }
```

### Example
For an example see the [unit tests](https://github.com/dizzzz/Couchbase/blob/master/java/test/src/org/exist/couchbase/test/xquery/designdocuments.xql)