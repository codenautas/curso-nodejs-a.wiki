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

## Backup and Recovery

## Misc Features

## GridFS

## Hardware Configurations





