1.Escoger la app de heroku donde se desea desplegar 
``` JavaScript
heroku access -a ecommercealinstante
```
2.Cambiar Git de la aplicación remota. 
``` JavaScript
heroku git:remote -a [app name]
```
3. Ejecutar si es necesario:
``` JavaScript
heroku buildpacks:clear 
```
4. Asociar el buildpack para soportar el despliegue en un subdirectorio en heroku:
 ``` JavaScript
heroku buildpacks:set https://github.com/timanovsky/subdir-heroku-buildpack
```
5. Asociar otros buildpacks como el necesario para ejecutar nodeJS para heroku:
 ``` JavaScript
heroku buildpacks:add heroku/nodejs
```
6. Configurar la variable de entorno, que indica el directorio raíz del proyecto
 ``` JavaScript
heroku config:set PROJECT_PATH=/backend 

heroku config:set PROJECT_PATH=/frontend/ecommCommerce
```
7. Agregar el contenido de archivos al índice. (Pararse en el directorio raiz del proyecto GIT)
 ``` JavaScript
git add .
```
8. Guardar sus cambios en el repositorio local.
``` JavaScript
git commit -m 'Primer commit'
```
9. Desplegar aplicación en heroku
``` JavaScript
git push heroku master
para una rama diferente
git push heroku develop:master
```


