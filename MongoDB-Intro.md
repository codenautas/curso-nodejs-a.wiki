# MongoDB
Mongodb es una base de datos orientada a documentos, con esquemas dinámicos que almacena objetos. La misma utilizar el mismo motor de javascript que utiliza node.js para procesar las operaciones(Queries, inserts, updates,deletes). Almacena objetos en formato BSON [Binary JSON](http://bsonspec.org/). 

La base de datos está en la capa mas baja de una aplicación y es muy importante elgiir bien el tipo de base de datos según la aplicacíon antes de ponerse a instalar o codear algo.

Mongodb sirve para aplicaciones real time, aplicaciones donde no hay un esquema/modelo fijo y donde queremos mantener un solo lenguaje en todas las capas (javascript).

Mongodb no es [ACID](https://es.wikipedia.org/wiki/ACID), solo tiene atomicidad al momento de impactar datos en un solo documento. Por ejemplo, mongodb no está preparado por default para manejar multiples transacciones sobre una misma cuenta bancaria como una DB SQL. Si se pueden crear sistemas de transacciones propios, pero esto ya lo resuelve una DB SQL.

Las 2 principales características de mongodb son:
* Es Schema less (Permite tener objetos dentro de una misma collection(conjunto de datos) con diferentes características.
* Permite guardar objetos JSON como están.

Las ventajas del primer punto son las siguientes:
En aplicaciones donde se toma datos de un servicio que puede cambiar generalmente, y se realiza sin avisos, la base de datos va a soportar los cambios y guardará los objetos tal cual vienen de la API. 
Por ejemplo, nosotros no podemos controlar twitter o facebook, pero si podemos consumir sus API’s, pero si no estamos al día con ellos puede que no nos enteremos de algún cambio y nuestra aplicación al no estar actualizada se rompa. Si tuvieramos una db SQL y el objeto no conicide con el schema(columnas de la tabla), este dato no puede ser insertado y por ende se pierde. En cambio en el schema less, no importa si viene una propiedad de mas o de menos. Se guarda igual y luego se consulta sobre las propiedades que existen. 

La segunda ventaja es que permite guardar objetos JSON como están, como vienen de la capa de negocio, haciendo que sea mas fácil tomar los datos y utilizarlos. Es como natural. También es muy fácil realizar consultas dado que el query language de mongodb son objetos javascript.

Mongodb tiene dos pilares en una aplicación web. Una es el server y el otro es el driver. Este último es el que nos permite conectarnos al server con algun lenguaje en particular. Según la madurez del desarrollo del driver puede ser mejor o peor. En nodejs hay diferentes drivers, como por ejemplo mongojs, mongo-core y tambien una herramienta llamada mongoose que es un ODM(Object Document Mapper).

Mongodb funciona en Windows, Linux y Mac. Recomiendo instalarlo en linux si quieren hacer un servidor y tiene un límite de 2gb de base de datos si instalan un version de 32 bits. 

Hay dos tipos de herramientas para utilizar mongodb, una es la terminal y la otra es un entorno gráfico como por ejemplo: [MongoDB Cloud Manager](https://www.mongodb.com/cloud/) (oficial de mongodb),  [http://robomongo.org/](http://rockmongo.com/) , http://rockmongo.com/, [VER LISTA COMPLETA](https://docs.mongodb.org/ecosystem/tools/administration-interfaces/)

Para aprender mongodb hay diferentes herramientas y caminos.
La [documentación](https://docs.mongodb.org/manual/), [Mongo University(gratis oficial de mongodb)](https://university.mongodb.com/), cursos, prueba y error.

### Conclusión:
Mongodb es una gran herramienta que permite hacer aplicaciones con modelos de datos dinámicos y realizar aplicaciones en tiempo real. Funciona en windows, mac, linux y tiene drivers para múltiples lenguajes. En el caso de nodejs, el driver se asimila mucho a las queries del REPL (mongodb en la terminal).
 Para empezar es necesario bajarse mongodb y ejecutar el proceso mongod como standalone o servicio (tener encuenta la carpeta /data/db). Luego una vez levantado el server, se puede ingresar con un cliente, el caso de la terminal se llama mongo. Por default, el server, escucha en el puerto 27017. 

### Para bajar MongoDB:
https://www.mongodb.org/downloads#production