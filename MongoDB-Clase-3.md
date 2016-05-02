## Bulk Operations

[Bulk Write Operations Documentación](https://docs.mongodb.org/manual/core/bulk-write-operations/)

[Bulk Operations Mongojs](https://github.com/mafintosh/mongojs#bulk)

[MongoDB Blog Examples](http://blog.mongodb.org/post/84922794768/mongodbs-new-bulk-api)


***


[MongoDB Collection Methods v3.2](https://docs.mongodb.org/manual/reference/method/js-collection/)

[MongoDB Explain Results](https://docs.mongodb.org/manual/reference/explain-results/)

```javascript
db.hotels.find().explain({queryPlanner:"executionStats"})
```
[Indexes](https://docs.mongodb.org/manual/reference/method/db.collection.createIndex/#db.collection.createIndex)
```javascript
db.sales.createIndex({date: -1})
```


## Ejercicios
#### Hacer los ejercicios de la clase 2 (insert, update, remove) con Bulk Operations desde un script con node.js. Tener en cuenta si amerita una serie ordenada o desordenada de operaciones.

#### Analizar la performance de la siguientes query, ver que indice utilza y mejorar la performance utilizando indices. Describir cuanto millis mejora con indices.
```javascript
db.personas.find({salary: {$lt:2000})
db.personas.find({}).sort({age:-1})
db.personas.find({ $and: [{age: {$lt: 30} }, {age: {$gt:20} } ]}).sort({age:-1,salary:1})
db.personas.find({_id: ObjectId("cualquierID")})
```










