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


 


