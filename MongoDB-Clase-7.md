# Escalabilidad

## Sharding

Los shards son particiones de los datos.

Se toma una collection y se la divide en shards que contienen un rango de documentos. Cada shard puede tener un replica set.

### Data Distribution
Se distribuye la data en base a una "shard key". 

#### range-based partitioning
Cuando se generan shards utilizando una key con un rango. De Min a Max.

##### Rangos
1 - 1000 Shard00
1001 - 2000 Shard01

Se utiliza range-based partitioning para búsquedas performantes a través de múltiples nodos.
No se busca en todos los servers, solo en el que coincide con la shard key.

Replication With Sharding




 
