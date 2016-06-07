## Security

[Security Documentation](https://docs.mongodb.com/manual/administration/security-checklist/)

[MongoDB Security Architecture](https://s3.amazonaws.com/info-mongodb-com/MongoDB_Security_Architecture_WP.pdf)

   * Trusted Enviroment
   * --auth option
   * -keyFile - (intra cluster Security)
   * Se puede habilitar ssl (hay que compilar mongodb con --ssl)

Hay dos versiones de MongoDB, la Community Edition y la Enterprise Edition

[MongoDB Enterprise Edition](https://www.mongodb.com/products/mongodb-enterprise-advanced)

Con la enterprise se puede conectar al LDAP, utilizar SSL, y otros parámetros de configuración

Para habilitar mongodb security en community edition

```bash 
mongod --auth
mongos --auth
```
O en el mongod.conf file buscar auth section.

Luego cambio a la DB admin que contiene users y roles

```bash
use admin
```
Creo un objeto user en la consola de mongo
```javascript
var me = { user:"dba" ,pwd: "anitalavalatina", roles: ["userAdminAnyDatabase"] }
```
Como se ve se le asigna un rol

Ver todos los [Roles](https://docs.mongodb.com/manual/core/security-built-in-roles/)

Luego
```javascript
db.createUser(me)
```
Una vez ejecutado esto ya no puedo ejecutar mas operaciones hasta que inicie sesión con mi cuenta.

Me deslogueo de mongo e ingreso de la siguiente forma

```javascript
mongo localhost/admin -u dba -p
```
Luego ingreso la contraseña y chequeo las bases de datos

Cuando creo al usuario, lo creo solo para esa base.

```javascript
show dbs
db
use admin
show collections
```

No puedo ejecutar show collections porque el rol que tengo no me alcanza para leer y escribir

Vamos a crear otro usuario
```javascript
var me = { user:"developer" ,pwd: "mongo", roles: ["readWriteAnyDatabase"] }
```

```bash
mongo localhost/admin -u developer -p
```
```bash
show collections
db.system.users.find()
```
Solo lo puede manipular el userAdminAnyDatabase

Ahora vamos a crear un usuario con permisos readWrite para una sola base de datos, utilizando el usuario dba
```javascript
use sales
var me = { user:"salesManager" ,pwd: "sales", roles: ["readWrite"] }
db.createUser(me)
```
Cuando quiera utilizar el usuario sales, solo me puedo conectar a la sales database

Otra forma de crear un usuario es
```javascript
use unadb
db.createUser("username","unapassword")
db.auth("username","unapassword")
```

Hay admin users y regular users. Los admin tienen acceso a todas las db.

### Cluster Authentication
Se puede autenticar entre clusters usando un keyFile. Los datos no viajan encriptados, solo es la autenticación, si quiero encriptar, hay que compilar mongodb con la opción ssl.


## Backup and Recovery

Backups para replica sets o indivual servers

* Mongodump
* Filesystem snapshot
* Backup from Secondaries (que se puede bajar)

#### mongodump
mongodump --host --db --collection --oplog
mongorestore {folder} --oplogReplay

#### Filesystem snapshotting
* LVN
* Amazon EBS

Permite hot up and running.
Se necesita habiltar el journal, si no se habilita, pueden haber inconsistencias.

#### Backup Sharded Cluster
Se backupea cada shard por separado y el config server también.

El primer paso es parar el balancer (porque mueve data entre shards)
```javascript
ssh.stopBalancer()
```
El 2do paso es hacer backup de la config database (usar mongodump)
El 3er paso es hacer backup de cada replica set
El 4to paso es habilitar nuevamente el balancer (sh.startBalancer())




## Misc Features
[Capped Collections](https://docs.mongodb.com/manual/core/capped-collections/)
Son de tamaño fijo, no se pueden borrar elementos, se utiliza en el oplog, sirve para performance

[TTL Collections](https://docs.mongodb.com/manual/tutorial/expire-data/)
Sirve para expirar un objeto creando un indice.

## [GridFS](https://docs.mongodb.com/manual/core/gridfs/)
El límite de un archivo BSON es 16MB, si quiero guardar un binario grande puedo utilizar GridFS.
Utilitario: [mongofiles](https://docs.mongodb.com/manual/reference/program/mongofiles/)

GridFS toma un archivo y utiliza 2 collections para representarlo. Una llamada files que contiene el nombre del archivo y su metadata y otra llamada chunks que contiene objetos BSON de 16MB con cada uno de los pedazitos del archivo.

```javascript

// A simple example showing how to write a file to Gridstore using file location path.

//Documentación Node.js Driver
//http://mongodb.github.io/node-mongodb-native/2.1/api/GridStore.html#writeFile
var MongoClient = require('mongodb').MongoClient,
  GridStore = require('mongodb').GridStore,
  ObjectID = require('mongodb').ObjectID,
  fs = require("fs"),
  test = require('assert');


var file = "/Users/oscar/thriller.mp4";

MongoClient.connect('mongodb://localhost:27017/videos', function(err, db) {
  // Our file ID
  var fileId = new ObjectID();

  // Open a new file
  var gridStore = new GridStore(db, fileId, 'w');

  // Read the filesize of file on disk (provide your own)
  var fileSize = fs.statSync(file).size;
  // Read the buffered data for comparision reasons
  var data = fs.readFileSync(file);

  // Open the new file
  gridStore.open(function(err, gridStore) {

    // Write the file to gridFS
    gridStore.writeFile(file, function(err, doc) {

      // Read back all the written content and verify the correctness
      GridStore.read(db, fileId, function(err, fileData) {
        test.equal(data.toString('base64'), fileData.toString('base64'))
        test.equal(fileSize, fileData.length);
        
        //Fin
        db.close();
      });
    });
  });
});
```






