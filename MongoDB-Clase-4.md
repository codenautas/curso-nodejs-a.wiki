Aggregation Framework

Aggregation Framework permite hacer operaciones similares al GROUP BY en las base de datos relacionales.

Por ejemplo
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



