## Replication

El sistema de Replicas de mongodb sirve para obtener mayor durabilidad de los datos, poder manejar situaciones de Disaster recovery y tener alta disponibilidad(HA).

Se trata de tener copias redundantes de las bases de datos a través de múltiples equipos(físicos o virtuales). Al momento de insertar, actualizar o eliminar un documento, esta operación se replica en todos los miembros del replica set.

#### Modelo de Replica Set
![MongoDB Replica Set](https://docs.mongodb.com/v3.0/_images/replica-set-read-write-operations-primary.png)

En mongdb la replicación es asincrónica, cuando se hace un write sobre una instancia Master de mongodb.