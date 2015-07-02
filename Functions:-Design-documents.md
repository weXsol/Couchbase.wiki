### under development

```xquery
couchbase:list-design-documents($clusterId as xs:string, 
  $bucketname as xs:string?) as xs:string*
```

```xquery
couchbase:get-design-document($clusterId as xs:string, 
  $bucketname as xs:string?, $design-document-name  as xs:string) as xs:string
```