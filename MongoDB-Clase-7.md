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
Tener en cuenta que se múltiplica la cantidad de documentos que almacenamos.

Chunks y Operaciones
La data que está contenida en un rango se llama "chunk". Por default, está configurado 100MB cada chunk.

El sistema ejecuta dos operaciones automáticas.

* Split
* Migrate

#### Split (operación simple)
Divide el rango actual, creando otro.
jane - joe
joe - kyle

Pasa a dividirse en:
jane - joe
joe - kate
kate - kyle

#### Migrate (operación costosa)
Balancea los shards,(busca las diferencias). Es costosa por la transmisión de datos a través de la red a los demás shards.

Supongamos que el Shard00 tiene un montón de data. Se puede migrar un chunk del Shard00 al Shard01. Los datos siguen disponibles mientras se hace la migración.

### Processes

Cada Shard tiene un mongod como mínimo. Si hay replica set, cant de replicas = mongod.
Tiene que haber al menos 1 config server. (3 en producción por recomendación). Son mongod almacenando metadata acerca del sharding(chunks)
mongos. Brinda el acceso a los clientes y coordina los llamados entre los config servers y los mongod's

mongos no tiene datafiles, funciona como un load balancer.

Si se cae un config server, no se puede escribir más metadata(no se pueden hacer migraciones) pero se puede seguir leyendo, por lo que el cluster sigue disponible.

Cluster Setup
* ¿Cuántos shards? En el ejemplo 4
* ¿Cuántas replicas voy a crear? 3 (1 primary, 1 secondary y 1 árbitro)

Total de procesos
1 mongos process (puedo levantar los que quiero, son stateless)
3 config server (1 para localhost, conviene 3 para prod)
12 mongod (4 shards * 3 replicas)

Creando el cluster

Crear un archivo run.sh
```bash
vim run.sh
```

```bash


```

```javascript

```






 
