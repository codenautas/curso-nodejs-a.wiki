## Replication

El sistema de Replicas de mongodb sirve para obtener mayor durabilidad de los datos, poder manejar situaciones de Disaster recovery y tener alta disponibilidad(HA).

Se trata de tener copias redundantes de las bases de datos a través de múltiples equipos(físicos o virtuales). Al momento de insertar, actualizar o eliminar un documento, esta operación se replica en todos los miembros del replica set.

#### Modelo de Replica Set
![MongoDB Replica Set](https://docs.mongodb.com/v3.0/_images/replica-set-read-write-operations-primary.png)

Como se ve en la imagen, una configuración base de un replica set contiene como mínimo 3 instancias de mongod, una como primary y dos instancias como secondary. Los writes solo se hacen contra un primary y se puede leer de cualquiera de las instancias. En mongodb la replicación es asincrónica, es decir que se puede consultar contra un secundario y aún tener data antigua.

Solo puede haber un primary en un replica set y siempre tiene que haber 3 o mas procesos miembros de un replica set.

![Comunicación entre primary y secondaries](https://docs.mongodb.com/v3.0/_images/replica-set-primary-with-two-secondaries.png)

Las instancias hacen un heartbeat contra las demás para saber si está disponible el primary, en caso de que no haya respuesta, se genera una elección para definir un nuevo primary.

Cuando se hace una operación de writes, el primary no envía una copia de la data sino que registra la operación en una collection llamada oplog. El primary envía la operación a los secondaries y estos la ejecutan obteniendo el mismo dataset.

## Arbiter
En el caso de que queramos tener 2 servers que almacenen el dataset en el replica set, se puede utilizar un servidor que solo sirve para votar cuando hay una elección, pero este no puede ser primary ni almacenar datos. Este servidor se llama Arbitro.

[https://docs.mongodb.com/v3.0/_images/replica-set-primary-with-secondary-and-arbiter.png](Arbiter)

## Failover Automático
Cuando se cae un servidor secondary, y vuelve a activarse, se resincroniza con el primary.
Cuando se cae un servidor primary, los servidores secundarios lo ven en el monitor y se realiza una votación para determinar un nuevo servidor primary.
Cuando hay una partición de red (las instancias están arriba pero no se ven entre ellas) hay que tener en cuenta a donde el apunta el cliente, ya que pueden haber inconsistencias.
En todos los casos donde hay una votación se tiene que tener en cuenta el concepto de consenso o mayoría, siempre tiene que haber 2/3 votos.

![Failover](https://docs.mongodb.com/v3.0/_images/replica-set-trigger-election.png)

Los drivers tienen que tener la lista de todos los miembros del replica set para poder conectarse al primary correspondiente.

El failover toma un pequeño tiempo, aproximadamente ~10 segundos.

## Recovery
Si un primary que se cayó vuelve a ser visible (volvió de un corte de luz, o se ve en la red), lo que hace mongodb si se quedó pendiente de enviar writes a los secundarios, se crea una carpeta rollback para sincronizarse con el nuevo primary, de esta manera podemos ver las diferencias y decidir como dba si queremos insertar esos objetos o no.

## Replica Set Status
Puedo ver los miembros del replica set con sus respectivos hosts, estados, nombres, optime(que tan actualizado al oplog está), que tipo de instancia es (Primary, Secondary, Arbiter)
```javascript
rs.status()
```
## Replica Sets Comands
```javascript
rs.conf //Para ver a donde accede para la conf
rs.conf()
rs.status() //Para ver el estado actual del replica set.

rs.initiate(config)//inicia un replica set

rs.reconfig(config)//si hay un cambio en los miembros, se carga nuevamente el config generando una nueva versión
rs.help()//Ayuda del replica set
db.isMaster()//Se ve los hosts secundarios.

rs.add()//Agrega un nuevo host member
rs.stepDown(n)//baja una instancia de la replica por x tiempo

rs.slaveOk() //Sirve para cuando ingresamos a una instancia de tipo secondary y queremos hacer consultas, por default no mongodb no nos deja. 

use local 
show collections
//Se pueden ver todas las collections asociadas a la replica
```

### Generar un failover
```bash
ps -aux | grep mongod
# buscar el pid que tiene el primary(usar el puerto)
kill {pid}
```
Luego en la consola de mongodb
```javascript
rs.status()//Se van a poder ver los cambios del replica set.
```
Se puede ver el log con los cambios de secondary a primary por la elección. También se puede ver cuando la instancia crashea.
Para ver el log, se puede acceder al archivo directamente o desde la consola de mongodb
```bash
show log 
```
### Read preference

Si siempre consulto al primary voy a obtener la data actualizada siempre. Pero puede que haya casos donde puedo evitar consultar siempre al primary. Hay buenas razones para leer de un secondary, por ejemplo para separar los reportes de ciertos datos, para tener alta disponibilidad durante el fail over, para disminuir la latencia (se lee del mas cercano).
Para hacer esto hay que especificar la propiedad readPreference y activar el slaveOk.

## Read Preference Options
   * primary (default) Conviene en realtime apps, cuando necesito 100% de data actualizada
   * primaryPreferred (intenta usar el primary si no puede, va al secondary) 
   * secondary (siempre usa el secondary) Para análisis y reportes.
   * secondaryPreferred (usa el secondary, si no está disponible usa el primary)
   * nearest (usa el mas cercano en termino de latency-ping) //Cuando da lo mismo quien resuelve, prefiero que se resuelva lo más rápido posible.

## Write Concern
Se puede definir cuando se considera completa una operación de escritura. Para esto existe el Write Concern. 
Puedo considera que una operación está completa si está solo en el primary o si está en al menos 2 servers, o en la mayoría de servers. Hasta que no se cumpla este write concern, no se considera finalizada la operación.

#### Opciones de Write Concern

   1. no call to getLastError
   2. w:1
   3. w:'majority'
   4. w: 3 (all members)

### Ejercicios
* Crear un replica set llamado personasRS con 3 miembros, 1 primary, 1 secundario y 1 arbitro.
* Crear una API con express.js y mongojs que contenga una librería Persona que obtenga los datos del replica set.
* Crear 3 métricas acerca de la collection persona y colocarlas en un monitor que se ejecute cada 10 segundos.

* Crear un script que agregue cada 5 segundos una persona random.

Con el driver de mongojs seteado como secondary

Probar los siguientes escenarios
  * Bajar un secundario ( rs.stepDown(10) ), esperar 10 segundos y luego levantarlo. Cómo funciona?
  * Bajar el primary, esperar 2 segundos, como funciona, luego subir el primary. Tienen las misma data todos?
  * Dejar solo 1 miembro de los 3 activo. Hay algún primary? Revisar el log de cada instancia de mongodb.
 
Probar los escenarios anteriores pero con el driver seteado como primary.

Para crear un replica set
https://docs.mongodb.com/v3.0/tutorial/deploy-replica-set/

Introducción a los replica set
https://docs.mongodb.com/v3.0/core/replication-introduction/

Otro tutorial para crear un replica set
http://www.tutorialspoint.com/mongodb/mongodb_replication.htm

Write Concern Concepts
https://docs.mongodb.com/v3.0/reference/write-concern/


### Iniciar un replica set
Es necesario crear una carpeta por cada uno de las instancias de mongodb. El nombre de la replica debe ser el mismo

```bash
mongod --replSet "repl" --dbpath=rs1 --port 27030
mongod --replSet "repl" --dbpath=rs2 --port 27031
mongod --replSet "repl" --dbpath=rs3 --port 27032
```

```javascript
rs.initiate({
   "_id" : "repl",
   "version" : 1,
   "members" : [
      {
         "_id" : 0,
         "host" : "127.0.0.1:27030"
      },
      {
         "_id" : 1,
         "host" : "127.0.0.1:27031"
      },
      {
      	"_id" : 2,
         "host" : "127.0.0.1:27032"

      }
   ]
})
```

#### Opciones que se pueden setear en un config object de la replica set

```javascript
{ _id: "repl", version: 1, protocolVersion: 1, 
members: [ 
{ _id: 0,
 host: "127.0.0.1:27030",
  arbiterOnly: false, 
  buildIndexes: true,
  hidden: false,
  priority: 1.0,
  tags: {},
  slaveDelay: 0,
  votes: 1 
} ]
, settings: { 
   chainingAllowed: true,
   heartbeatIntervalMillis: 2000, 
   heartbeatTimeoutSecs: 10, 
   electionTimeoutMillis: 10000, 
   getLastErrorModes: {}, 
   getLastErrorDefaults: { w: 1, wtimeout: 0 }
 }
}
```

#### MongoDB string connection para replica set
```javascript
const db = mongojs('host:puerto,otrohost:puerto,untercerhost:puerto/unaDB?slaveOk=true', ['mycollection'])
```

