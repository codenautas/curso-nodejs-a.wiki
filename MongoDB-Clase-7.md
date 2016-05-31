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

En Windows creo un archivo run.bat con cualquier editor de texto

En Linux o Mac, creo un archivo run.sh 
```bash
vim run.sh
```

Colocamos el siguiente script

```bash
mkdir -p a0
mkdir -p a1
mkdir -p a2
mkdir -p b0
mkdir -p b1
mkdir -p b2
mkdir -p c0
mkdir -p c1
mkdir -p c2
mkdir -p d0
mkdir -p d1
mkdir -p d2

mkdir -p cfg0
mkdir -p cfg1
mkdir -p cfg2

# Config Servers - Ports [26050 - 26052]
mongod --configsvr --replSet configReplSet --port 26050 --dbpath cfg0 --fork --logappend --smallfiles --oplogSize 50 --logpath cfg0.log
mongod --configsvr --replSet configReplSet --port 26051 --dbpath cfg1 --fork --logappend --smallfiles --oplogSize 50 --logpath cfg1.log
mongod --configsvr --replSet configReplSet --port 26052 --dbpath cfg2 --fork --logappend --smallfiles --oplogSize 50 --logpath cfg2.log

# Shard Servers ( --smallfiles y --oplogSize son para localhost, en prod quitarlos)

# ReplicaSet a - Ports [27000 - 27002]
mongod --shardsvr --replSet a --dbpath a0 --logpath a0.log --port 27000 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet a --dbpath a1 --logpath a1.log --port 27001 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet a --dbpath a2 --logpath a2.log --port 27002 --fork --logappend --smallfiles --oplogSize 50

# ReplicaSet b - Ports [27100 - 27102]
mongod --shardsvr --replSet b --dbpath b0 --logpath b0.log --port 27100 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet b --dbpath b1 --logpath b1.log --port 27101 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet b --dbpath b2 --logpath b2.log --port 27102 --fork --logappend --smallfiles --oplogSize 50

# ReplicaSet c - Ports [27200 - 27202]
mongod --shardsvr --replSet c --dbpath c0 --logpath c0.log --port 27200 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet c --dbpath c1 --logpath c1.log --port 27201 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet c --dbpath c2 --logpath c2.log --port 27202 --fork --logappend --smallfiles --oplogSize 50

# ReplicaSet d - Ports [27300 - 27302]
mongod --shardsvr --replSet d --dbpath d0 --logpath d0.log --port 27300 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet d --dbpath d1 --logpath d1.log --port 27301 --fork --logappend --smallfiles --oplogSize 50
mongod --shardsvr --replSet d --dbpath d2 --logpath d2.log --port 27302 --fork --logappend --smallfiles --oplogSize 50


```

Le damos permisos de ejecución (Linux o Mac)

```bash
chmod +x run.sh
```

Si estamos en Linux o Mac, podemos agregar un tail para cada log y también mostrar los procesos corriendo

```bash
## Solo en Linux o Mac

echo ps -A | grep mongod

echo
tail -n 1 cfg0.log
tail -n 1 cfg1.log
tail -n 1 cfg2.log

echo 
tail -n 1 a0.log
tail -n 1 a0.log
tail -n 1 a0.log

tail -n 1 b0.log
tail -n 1 b1.log
tail -n 1 b2.log

tail -n 1 c0.log
tail -n 1 c1.log
tail -n 1 c2.log

tail -n 1 d0.log
tail -n 1 d1.log
tail -n 1 d2.log



```

Los procesos están iniciados pero todavía no está configurado el replica set del config srv y de las db.

Para el config server

```javascript
rs.initiate( {
   _id: "configReplSet",
   configsvr: true,
   members: [
      { _id: 0, host: "Oscars-MacBook-Pro.local:26050" },
      { _id: 1, host: "Oscars-MacBook-Pro.local:26051" },
      { _id: 2, host: "Oscars-MacBook-Pro.local:26052" }
   ]
} )
```
Luego de configurar los configsvr se incian los mongos processes

```bash
# Mongos processes (No usar localhost, usar un nombre como configsrv.misservers.com)
mongos --configdb configReplSet/Oscars-MacBook-Pro.local:26050,Oscars-MacBook-Pro.local:26051,Oscars-MacBook-Pro.local:26052 --fork --logappend --logpath mongos0.log #puerto default 27017
mongos --configdb configReplSet/Oscars-MacBook-Pro.local:26050,Oscars-MacBook-Pro.local:26051,Oscars-MacBook-Pro.local:26052 --fork --logappend --logpath mongos1.log --port 26061
mongos --configdb configReplSet/Oscars-MacBook-Pro.local:26050,Oscars-MacBook-Pro.local:26051,Oscars-MacBook-Pro.local:26052 --fork --logappend --logpath mongos2.log --port 26062
mongos --configdb configReplSet/Oscars-MacBook-Pro.local:26050,Oscars-MacBook-Pro.local:26051,Oscars-MacBook-Pro.local:26052 --fork --logappend --logpath mongos3.log --port 26063
```

Veamos los metadatos de los config server
```bash
mongo
use config
show collections

actionlog
chunks
lockpings
locks
mongos
settings
shards
tags
version
```

### Configurando el Cluster

Todos los procesos tienen que estar corriente

Para iniciar los shards, primero hay que crear los replica set y luego agregar el shard con sh.addShard() desde el mongos

Me conecto al primer mongod (27000 en el ejemplo) e inicio la replica.
```bash
mongod --port 27000
```

```javascript
rs.initiate()
rs.status()
rs.add("Oscars-MacBook-Pro.local:27001")
rs.add("Oscars-MacBook-Pro.local:27002")
rs.conf()
rs.status()
```

Luego me conecto al mongos
```javascript
mongo
sh.help()
```
Agrego el shard

```javascript
sh.addShard("a/Oscars-MacBook-Pro.local:27000")
sh.status()
```

Repetir esto por cada replica set (4 total)
```bash
mongod --port 27100
```
```javascript
rs.initiate()
rs.add("Oscars-MacBook-Pro.local:27101")
rs.add("Oscars-MacBook-Pro.local:27102")
rs.status()
```
```javascript
sh.addShard("b/Oscars-MacBook-Pro.local:27100")
sh.status()
```

```bash
mongod --port 27200
```
```javascript
rs.initiate()
rs.add("Oscars-MacBook-Pro.local:27201")
rs.add("Oscars-MacBook-Pro.local:27202")
rs.status()
```
```javascript
sh.addShard("c/Oscars-MacBook-Pro.local:27200")
sh.status()
```
```bash
mongod --port 27300
```
```javascript
rs.initiate()
rs.add("Oscars-MacBook-Pro.local:27301")
rs.add("Oscars-MacBook-Pro.local:27302")
rs.status()
```
```javascript
sh.addShard("d/Oscars-MacBook-Pro.local:27300")
sh.status()
```

Me conecto a mongos

```bash
mongo

use config
db.shards.find().pretty()
```

### Habilitar la shard collection
Por default no hay seteada una shard key.
Hay que elegir una de forma correcta para la división que queramos.

Hay que agregar una base de datos a alguna replica (a en nuestro caso),usar mongorestore o mongoimport.

Luego ingresar al mongos y ejecutar
```javascript
sh.enableSharding("unadb")

sh.status() //partioning = true
```

```javascript
sh.shardCollection("unadb.unacollection",{_id:1},true) //namespace collection, shard key, true o false si es unique

sh.status()
```

Se pueden ver los chunks en cada shard. Para que existan varios chunks es necesario crear la suficiente data como para pasar 60MB.

```javascript
for(var i =0; i< 100000;i++){
   db.unacoll.insert({x:i,y:3,z:"test                    bigger"})
}
db.unacoll.stats()
```
Con las stats puedo ver los nchunks y los shards.





https://docs.mongodb.com/manual/tutorial/deploy-shard-cluster/
https://docs.mongodb.com/manual/core/sharding-chunk-migration/#chunk-migration-procedure
https://docs.mongodb.com/manual/core/sharding-balancing/

Ejercicio

Levantar 2 shards con 2 replicas
Crear una sharded collection de personas (100 mil personas)
Ver las stats(cuantos chunks se crearon?)

hacer queries a los shards (buscar personas por la shard key)

Ver los indices de la collection
Crear un indice por salario y ver los indices

Ver con explain las execution stats de la query
```javascript
db.personas.find({_id:"un _id"}) //Targeted Query. Ver shard index
```
Ver con explain las execution stats de la query por algo que no está indexado

```javascript
exp = db.personas.explain("executionStats")
exp.find({salary:{$gt:1000}}) //Ver shard Merge
```
Puede que se consulte el shard pero no tenga el documento (scatter / gatter query ). No usa la shard key

### Pre-splitting
Cuando cargo data inicialmente, lo hago en una replica y luego se migra automáticamente. Para evitar esto, se puede hacer un pre-splitting, que es generar los rangos antes de hacer la carga de los datos.

Este código es conceptual, no funciona ya que name es texto y no nro.
```javascript
sh.shardCollection("geo.cities",{name:1},true)

for(var i = 0; i < 100; i++){
   sh.splitAt("geo.cities",{name: 1000000 * i / 100});
}

db.chunks.find({ns:/geo/}).pretty()
```

### Elección de la Shard Key
Supongamos que estamos haciendo un email server y tenemos la siguiente collection

messages
--------
{_id:<message_id>, mailbox_id:___, 
 sender_id:___, subject:___, date:___, 
 body:___, read:<bool>, ...
}
Tenemos millones de usuarios (email addresses / mailboxes), entonces queremos hacer un shard. Cual de todas las properties es una buena shard key?
Es mailbox_id, si busco por mailbox_id podría acceder a todos los mensajes de una casilla directamente. Si eligiera el mensaje, tendría que buscar por número de message_id y no agrupo información. 

## Sharding Tips
* Solo hacer shards de grandes collections
* Elegir la shard key cuidadosamente
* Tener en cuenta pre-splitting
* Monitorear el aumento de shard keys en inserts
* Es fácil agregar un shard, pero hay que tener en cuenta el tiempo de migración
* Conectarse siempre al mongos a menos que sea una tarea administrativa (mongos en default port)
* Usar un logical name para los config servers (config.myreplica.com)
* Usar réplicas para los config server y no mirroring






 
