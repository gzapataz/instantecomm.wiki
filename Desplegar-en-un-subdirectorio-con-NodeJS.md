
1. Ejecutar si es necesario:
 ``` JavaScript
heroku buildpacks:clear 
```
2. Asociar el buildpack para soportar el despliegue en un subdirectorio en heroku:
 ``` JavaScript
heroku buildpacks:set https://github.com/timanovsky/subdir-heroku-buildpack
```
3. Asociar el buildpack de nodeJS para heroku:
 ``` JavaScript
heroku buildpacks:add heroku/nodejs or whatever buildpack you need for your application
```
4. heroku config:set PROJECT_PATH=projects/nodejs/frontend pointing to what you want to be a project root.
5. Deploy your project to Heroku.