## Bulk Operations

[Bulk Write Operations Documentación](https://docs.mongodb.org/manual/core/bulk-write-operations/)

[Bulk Operations Mongojs](https://github.com/mafintosh/mongojs#bulk)

[MongoDB Blog Examples](http://blog.mongodb.org/post/84922794768/mongodbs-new-bulk-api)


***


[MongoDB Collection Methods v3.2](https://docs.mongodb.org/manual/reference/method/js-collection/)
[MongoDB Explain Results](https://docs.mongodb.org/manual/reference/explain-results/)
```javascript
db.hotels.find().explain({queryPlanner:"executtionStats"})
```
[Indexes](https://docs.mongodb.org/manual/reference/method/db.collection.createIndex/#db.collection.createIndex)
```javascript
db.hotels.createIndex({date: -1})
```
