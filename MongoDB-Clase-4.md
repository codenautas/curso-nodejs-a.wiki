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



