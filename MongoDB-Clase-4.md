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
