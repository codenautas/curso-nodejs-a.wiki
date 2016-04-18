# MongoDB Clase 2

1. Update Operators
  * $set
  * $unset
  * multi update
  * upsert
  * $push
  * $pop
  * $addToSet
1. Remove
1. Insert
1. Schema-less
  * One To One
  * One To Many
  * Many To Many
1. Conexión driver nodejs (mongojs)
  * string connection


## Ejercicios

1. Agregar la propiedad materiasAprobadas para los estudiantes.
1. Agregar la propiedad tools como array y guardar las herramientas(office,outlook,webstorm,eclipse, etc), que utiliza la persona en el trabajo(ojo solo con las personas que trabajan).
1. Agregar una propiedad desempleado a las personas que no trabajen ni estudien.
1. Guardar en un archivo el resultado de todas las personas que son desempleadas.
1. Crear un campo pagaGananacias (boolean) si el empleado gana mas de 2000.
1. Eliminar los campos relacionados al trabajo si la persona solo estudia.
1. Eliminar todas las personas menores a 18 años.
1. Eliminar todas las personas que no trabajen y estudien.
1. Eliminar todas las personas de genero masculino.
1. Contar cuantas personas quedan.

## Ejercicios Parte 2(Mongodb + Node.js);
Volver a generar la DB.
use test
db.people.drop() 

1. Crear un script que se conecte a mongodb y agregue una propiedad fullName a todas las personas utilizando nombre y apellido. (findAndModify)
1. Crear un script que se conecte a mongodb y cree una nueva collection mujeres, en ella almacenar todas las mujeres de la collection personas.
1. Crear un script que se conecte a mongodb y crear una collection hombres y guardar todos los hombres de la collection personas.
1. Crear un script que almacene en una collection children todas las personas menores de 18.
1. Crear un script que borre todas las personas(collection personas) que no trabajan y estudian.
1. Crear un script que borre todas las personas(collection personas) que tienen menos de 18 años.

## Ejercicios Parte 3(Mongodb + Expess.js)

### Crear una Libreria con los siguientes métodos. (Person Lib)
1. getPersonById
1. getPersonByAge
1. getPersonByGender
1. getPersonWhoWork
1. getPersonWhoStudy
1. getPersonWhoWorkAndStudy
1. countPersonsInCity(city)
1. countPersonsInCity(state)

1. updatePerson
1. setAge(person_id,age)
1. setGender(person_id,gender)
1. removePersonById