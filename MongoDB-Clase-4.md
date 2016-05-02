Aggregation Framework

Aggregation Framework permite hacer operaciones similares al GROUP BY en las base de datos relacionales.

Por ejemplo

Hay una collection phones que posee objetos como este
```bson
{
	"_id" : ObjectId("57279581293b3094d0bb3c70"),
	"price" : "3786.97",
	"manufacturer" : "Apple",
	"category" : "Tablets",
	"name" : "iphone 6s"
}
```
y nosotros queremos obtener la cantidad de productos por cada manufacturer, ejecutamos la siguiente aggregation query.

```javascript
use phones
db.phones.aggregate([
	{
		$group: {
			_id:"$manufacturer",
			num:{ $sum :1 }
		}
	}
]);
```

Lo que vamos a obtener es un resultado como este
```json
{ "_id" : "Google", "num" : 52 }
{ "_id" : "Apple", "num" : 48 }
```

La query que nos trajo este resultado funciona de la siguiente manera.

Cada aggregation query tiene un pipeline por el cual atraviesa la data de la query. En este caso el pipeline tiene una sola etapa con el operador $group. Se pueden agregar diferentes etapas con diferentes operadores.

$group es la key de un objeto que contiene 2 propiedades _id y num. Al hacer estás definiendo una nueva collection en memoria donde el _id ahora va a ser el manufacturer y num el resultado de una operación. Con $manufacturer accedo a la variable de la collection phones y $sum es un operador, si recibe 1 hace un count y si recibe $price por ejemplo suma montos.

El pipeline puede tener diferentes stages, repetirse n veces y en cualquier orden. Por ejemplo

```javascript
db.phones.aggregate([
	{
		$group: {}
	},
	{
		$match:{}
	},
	{
		$sort:{}
	},
	{
		$project:{}
	}
])
```

### $project
Modifica documentos, les da la forma que necesitamos para pasos posteriores.

### $match 
Filtra los documentos del pipeline

### $group
Permite agrupar y usar funciones de agrupación como $sum $avg

### $sort
Permite ordernar los elementos del pipeline

### skip
Salta n elementos
### limit
Limita n elementos

### [$unwind](https://docs.mongodb.org/manual/reference/operator/aggregation/unwind/)
Explota un array para convertir cada elemento en un objeto para luego poder procesarlos con otras etapas

### $out
Coloca todo lo que está en el pipeline a ese momento en una nueva colleciton


## Expresiones $group

* $sum Suma o contador de una key
* $avg Promedio de una key
* $min Mínimo valor de una key
* $max Máximo valor de una key
* $push Agrega un elemento a un array
* $addToSet Agrega un elemento a un array si este no existe
* $first Toma el primer objeto de los objetos, solo tiene sentido si están ordenados
* $last Toma el último objeto de los objetos


### Ejemplo $addToSet 

Si quiero saber que categorias vende cada fábrica puedo usar addToSet
```javascript
db.phones.aggregate([
	{
		$group:{
			_id: "$manufacturer",
			categories: { $addToSet: "$category"}
		}
	}
])
```

El output es el siguiente
```bson
{ "_id" : "Google", "categories" : [ "Phones", "Tablets" ] }
{ "_id" : "Apple", "categories" : [ "Phones", "Tablets" ] }
```
También puedo hacer que el _id sea un objeto, la única condición es que sea único.
```javascript

db.phones.aggregate([
	{
		$group:{
			_id: { maker: "$manufacturer" },
			categories: { $addToSet: "$category"}
		}
	}
])
```

```json
{ "_id" : { "maker" : "Google" }, "categories" : [ "Phones", "Tablets" ] }
{ "_id" : { "maker" : "Apple" }, "categories" : [ "Phones", "Tablets" ] }
```

### Ejemplo $max
Si quiero el precio más alto de cada fábrica.

```javascript
db.phones.aggregate([
	{
		$group:{
			_id: { maker: "$manufacturer" },
			max_price: { $max: "$price"}
		}
	}
])
```

```bson
{ "_id" : { "maker" : "Google" }, "max_price" : "3988.63" }
{ "_id" : { "maker" : "Apple" }, "max_price" : "3981.35" }
```

## $project

* Sirve para modelar objetos
* Agregar Keys
* Eliminar Keys
* Cambiar los objetos
* Aplicar funciones a las keys ($toUpper, $toLower, $add, $multiply)

Por ejemplo

```javascript
db.phones.aggregate([
	{
		$project: {
			_id: 0,
			maker: { $toUpper: '$manufacturer'},
			details: {
				category :'$category',
				price: { $multiply : ['$price',10]}
			},
			item: '$name'
		}
	}
]);
```
y el output es por ejemplo

```bson
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 37580.700000000004 }, "item" : "s6" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 35818.1 }, "item" : "iphone 6s" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 23306.100000000002 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 10620.699999999999 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 20129.8 }, "item" : "s6" }
{ "maker" : "APPLE", "details" : { "category" : "Phones", "price" : 13888.599999999999 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 16517 }, "item" : "iphone 6s" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 17054.100000000002 }, "item" : "s6" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 30174.6 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 14172.8 }, "item" : "iphone 6s" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 21451.5 }, "item" : "iphone 6s" }
{ "maker" : "APPLE", "details" : { "category" : "Phones", "price" : 35287.399999999994 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 34850.100000000006 }, "item" : "s6" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 35095.5 }, "item" : "s6" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 20186 }, "item" : "iphone 6s" }
{ "maker" : "APPLE", "details" : { "category" : "Tablets", "price" : 17806.8 }, "item" : "s6" }
{ "maker" : "GOOGLE", "details" : { "category" : "Phones", "price" : 19328.5 }, "item" : "s6" }
{ "maker" : "APPLE", "details" : { "category" : "Phones", "price" : 29412.7 }, "item" : "iphone 6s" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 12795.8 }, "item" : "s6" }
{ "maker" : "GOOGLE", "details" : { "category" : "Tablets", "price" : 37869.7 }, "item" : "iphone 6s" }
```

## $match

Filtra como si fuera el find 
```javascript
db.phones.aggregate([
	{
		$match: {
			"manufacturer" : "Apple"
		}
	}
]);
```

## $sort
Se ordena con 1 ASC y -1 para DESC
```javascript
db.phones.aggregate([
	{
		"$sort":{
	            "price":1
	        }

	}
])
```

## Ejemplo $unwind

```javascript
db.phones.aggregate([
	{
		"$unwind": "$category"
	},
	{
		"$group": {
			_id:"$category",
			cant: {$sum : 1}
		}
	}
])
```
Cuenta cuantas tables y telefonos hay.
```bson
{ "_id" : "Phones", "cant" : 34 }
{ "_id" : "Tablets", "cant" : 66 }
```

Si agregamos $sort

```javascript
db.phones.aggregate([
... {
... "$unwind": "$category"
... },
... {
... "$group": {
... _id:"$category",
... cant: {$sum : 1}
... }
... },
... { 
... "$sort":{ cant: -1}
... }
... ])
```

```bson
{ "_id" : "Tablets", "cant" : 66 }
{ "_id" : "Phones", "cant" : 34 }
```

Con $project podemos darle forma

```javascript 
db.phones.aggregate([
	{
		"$unwind": "$category"
	},
	{
		"$group": {
			_id:"$category",
			cant: {$sum : 1}
		}
	},
	{ 
		"$sort":{ cant: -1}
	},
	{
		"$project":{
			_id:0,
			category: "$_id",
			cant:1
		}
	}
])

```

```bson
{ "cant" : 66, "category" : "Tablets" }
{ "cant" : 34, "category" : "Phones" }
```


## [Mapeo entre SQL y Aggregation Framework](https://docs.mongodb.org/manual/reference/sql-aggregation-comparison/)


