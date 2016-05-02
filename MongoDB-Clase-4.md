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


