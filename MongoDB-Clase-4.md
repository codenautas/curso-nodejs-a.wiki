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





