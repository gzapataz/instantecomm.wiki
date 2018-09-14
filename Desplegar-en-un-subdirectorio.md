1.Escoger la app de heroku donde se desea desplegar 
``` JavaScript
heroku access -a ecommercealinstante
```
2. Ejecutar si es necesario:
``` JavaScript
heroku buildpacks:clear 
```
3. Asociar el buildpack para soportar el despliegue en un subdirectorio en heroku:
 ``` JavaScript
heroku buildpacks:set https://github.com/timanovsky/subdir-heroku-buildpack
```
4. Asociar otros buildpacks como el necesario para ejecutar nodeJS para heroku:
 ``` JavaScript
heroku buildpacks:add heroku/nodejs or whatever buildpack you need for your application
```
5. Configurar la variable de entorno, que indica el directorio raíz del proyecto
 ``` JavaScript
heroku config:set PROJECT_PATH=/backend 
```
6. Agregar el contenido de archivos al índice.
 ``` JavaScript
git add .
```
7. Guardar sus cambios en el repositorio local.
``` JavaScript
git commit -m 'Primer commit'
```
8. Desplegar aplicación en heroku
``` JavaScript
git push heroku master
```