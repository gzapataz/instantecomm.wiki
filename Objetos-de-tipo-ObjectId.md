La clase ObjectId es la clave primaria predeterminada para un documento MongoDB y generalmente se encuentra en el campo _id en un documento creado.

Ejemplo:

``` JavaScript
{
    "_id": ObjectId("54759eb3c090d83494e2d804")
}
```
Un ObjectId es un tipo de BSON binario de 12 bytes que contiene los 12 bytes que desee. Para ser útil en la generación de ObjectIds, los controladores MongoDB y el servidor los generará utilizando un Algoritmo predeterminado. Los 12 bytes de un ObjectId contendrán lo siguiente:

| tamaño | Descripción |
| ------------- |-------------|
|4 bytes|	un valor de 4 bytes que representa los segundos desde la época de Unix|
|3 bytes|	un identificador de máquina de 3 bytes|
|2 bytes|	ID de proceso de 2 bytes|
|3 bytes|	Contador de 3 bytes, comenzando con un valor aleatorio|

Se puede generar un objeto de este tipo, simplemente creando una nueva instancia de este objeto:
``` JavaScript
var ObjectId = require('mongodb').ObjectID
var id = new ObjectId();
```