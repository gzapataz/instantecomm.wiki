La clase ObjectId es la clave primaria predeterminada para un documento MongoDB y generalmente se encuentra en el campo _id en un documento creado.

Ejemplo:

``` JavaScript
{
    "_id": ObjectId("54759eb3c090d83494e2d804")
}
```
Un ObjectId es un tipo de BSON binario de 12 bytes que contiene los 12 bytes que desee. Para ser útil en la generación de ObjectIds, los controladores MongoDB y el servidor los generará utilizando un Algoritmo predeterminado. Los 12 bytes de un ObjectId contendrán lo siguiente: