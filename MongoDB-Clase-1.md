1. Introducción MongoDB
2. JSON Types
3. BSON (http://bsonspec.org/) - Date Type,Binary Data, ObjectId. En mongodb se guarda en bson
4. Dynamic Schema - Schemaless
5. MongoDB shell
   * mongod
   * mongo
   * show dbs
   * use
   * help
   * db.help()
   * show collections
6. Basic Query Language
   * show dbs
   * show collections
   * db.collection.find()
   * db.collection.count()
   * db.collection.findOne()
   * db.collection.find().limit(10)
   * db.collection.find().skip(10).limit(10)
   * db.collection.find(query,projection)
7. Cursors
   * it
   * ObjectId y _id
   * db.collection.find().toArray() // Carga todo el resultado
   * db.collection.find().limit(100).toArray()
   * unObj = db.collection.findOne()
   * cursor hasNext() y next()
8. Queries
   * db.collection.find() // especificar que es cada una
   * db.collection.find( {price: {$gte:123} } ) //operators por querying
   * $gte
   * $lte
   * $gt
   * $lt
   * $or
   * $and
   * $in
   * $exists
   * dot notation
9. Sorting
   * db.collection.find({}).sort({date:-1})
   * Multipes sorting


Práctica
Crear un dataset de personas con la siguiente herramienta 
[http://beta.json-generator.com/](http://beta.json-generator.com/)

Ejecutar el siguiente comando y luego realizar todas las consultas
```shell
mongoimport --db test --collection people --file people.json
```

1. Consultar todas las personas con género masculino.
```javascript
db.personas.find({gender:"male"})
```
2. Contar todas las personas con género masculino.
3. Consultar todas las personas que tengan número de teléfono ($exists)
4. Consultar todas las personas que trabajan
5. Consultar todas las personas que estudian	
6. Consultar todas las personas que trabajan y estudian
```javascript
db.personas.find({worker:true,student:true})
```
7. Consultar todas las personas mayores de 18 años.
8. Consultar todas las personas de genero femenino.
9. Consultar todas las personas mayores de 18 años y de género femenino. ($gte)
```javascript
db.personas.find({age: {$gte:18} , gender:"female"})
```
10. Consultar todas las personas mayores de 18 años y de género masculino, devolver sólo su nombre.
11. Consultar todas las personas que vivan en California
12. Consultar todas las personas que vivan en California o en New York, solo devolver el salario.
```javascript
db.personas.find( {$or: [{state:"California"}, {state:"New York" } ]  })
```
13. Contar cuantas personas hay entre 20 y 30 años.Ordernar las por edad
```javascript
db.personas.find({ $and: [{ age:{ $gte:20 } },{ age:{ $lte:30 } }] }).sort({ age:-1 })
```
14. Contar cuantas personas hay que trabajan y estudian entre 20 y 30 años. Ordernar por edad
15. Contar cuantas personas mayores de 50 años estudian. traer solo 3.
16. Contar cuantas personas mayores de 50 años estudian y trabajan, ordenar por salary.
```javascript
db.personas.find( {age: {$gt:50} , worker:true, student:true },{salary:1}).sort({salary:-1})
```
