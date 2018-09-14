1.Escoger la app de heroku donde se desea desplegar 
``` JavaScript
heroku access -a ecommercealinstante
```
1. Ejecutar si es necesario:
``` JavaScript
heroku buildpacks:clear 
```
2. Asociar el buildpack para soportar el despliegue en un subdirectorio en heroku:
 ``` JavaScript
heroku buildpacks:set https://github.com/timanovsky/subdir-heroku-buildpack
```
3. Asociar otros buildpacks como el necesario para ejecutar nodeJS para heroku:
 ``` JavaScript
heroku buildpacks:add heroku/nodejs or whatever buildpack you need for your application
```
4. Configurar la variable de entorno, que indica el directorio raíz del proyecto
 ``` JavaScript
heroku config:set PROJECT_PATH=/backend 
```
5. Agregar el contenido de archivos al índice.
 ``` JavaScript
git add .
```
6. Guardar sus cambios en el repositorio local.
``` JavaScript
git commit -m 'Primer commit'
```
7. Desplegar aplicación en heroku
``` JavaScript
git push heroku master
```