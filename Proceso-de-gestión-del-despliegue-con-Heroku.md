## ¿Qué es Heroku?
Para realizar el despliegue en la nube, de manera automática al realizar actualizaciones en nuestro repositorio de GitHub, y tras haber pasado los test de travis. Hemos decidido utilizar la herramienta Heroku.

Con esta herramienta seremos capaces de desplegar nuestra aplicación de una forma sencilla y automática, para hacerla accesible para todos a través de Internet.

Para más información sobre Heroku se puede consultar su web: https://devcenter.heroku.com/

## Cómo configurar Heroku en nuestro repositorio

En el módulo de Decide-Ganímedes-Autenticación nos hemos encargado de automatizar todo el despliegue de la aplicación con Heroku. A continuación explicaremos los pasos a seguir hasta obtener el resultado que esperábamos de la herramienta.

### Paso 1: Crear una aplicación en Heroku
Para crear una aplicación en Heroku deberemos registrarnos previamente.

Una vez en el menú principal de Heroku, podremos seleccionar la opción "new" -> "create new app" tal como mostramos en la imagen 1.

_Imagen 1 - Crear una aplicación nueva en Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50692501-6b891300-1034-11e9-83ba-8479256115fe.png)

Sólo deberemos rellenar el nombre (comprobando que esté disponible) y seleccionar Europa como región, podemos fijarnos en la imagen 2. No es necesario crear un pipeline en este caso, ya que nuestro despliegue es básico.

_Imagen 2 - Nombre de la aplicación de Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50692566-a5f2b000-1034-11e9-9a66-85a695bc60b6.png)

### Paso 2: Configurar el despliegue
Hay diversas formas de realizar el despliegue, por ejemplo, a través de Travis, o directamente enlazando GitHub con Heroku. En nuestro caso utilizaremos la segunda forma.

Para ello, como se muestra en la imagen 3, en la pestaña de deploy (dentro de la nueva aplicación que hemos creado) seleccionaremos GitHub como método de despliegue.

_Imagen 3 - Método de despliegue_    
![image](https://user-images.githubusercontent.com/14946011/50692748-27e2d900-1035-11e9-9edc-111ec20a057f.png)

Automáticamente, debajo, nos permitirá buscar los repositorios que tengamos para enlazar a la aplicación de Heroku. No obstante, en nuestro caso, se trata de una organización, por lo que deberemos dar permisos para acceder a ella. Para ello pulsaremos en donde dice "Ensure Heroku Dashboard has team access.", ver imagen 4.

_Imagen 4 - Proporcionar permisos para organizaciones en GitHub_    
![image](https://user-images.githubusercontent.com/14946011/50692806-5d87c200-1035-11e9-8f09-9dba18d52ef2.png)

En esa página nos saldrán todas las organizaciones a las que pertenezcas, y los permisos que tiene Heroku sobre ellas. Cabe destacar que si no eres administrador de la aplicación sólo podrás hacer una petición de permisos ("Request"), pero si eres administrador entonces podrás garantizarlos directamente ("Grant") como podemos observar en la imagen 5.

_Imagen 5 - Listado de organizaciones_    
![image](https://user-images.githubusercontent.com/14946011/50692924-c40ce000-1035-11e9-98b8-88c06eb4ed95.png)

En este caso, ya hay dos organizaciones con permisos, otras dos en las que no tendríamos permisos de administrador, y una última (creada para esta explicación) en la que podríamos garantizar los permisos.

Una vez tengamos los permisos en Heroku, volveremos a la pestaña de despliegue, donde ya podremos seleccionar la organización y el respositorio sobre el que queremos realizar el despliegue, tal como mostramos en la imagen 6.

_Imagen 6 - Conexión al repositorio de GitHub desde Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50693050-2239c300-1036-11e9-8b92-08a10b116044.png)

Para poder automatizar el despliegue podremos elegir, en esta misma sección, sobre qué rama queremos realizarlo, e incluso (en el caso de que estemos utilizando Travis CI para la integración contínua) pedirle que sólo realice el despliegue si se ha pasado correctamente Travis.

En nuestro caso, como se muestra en la imagen 7, forzaremos esa opción, ya que disponemos de integración continua.

_Imagen 7 - Activación del despliegue automático de Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50693309-ddfaf280-1036-11e9-8582-33eb606bddb4.png)

### Paso 3: Crear variables de entorno
Estas variables son opcionales y dependen de la metodología de trabajo que se esté usando.

En nuestro caso tenemos una organización padre (con su repositorio) y varios repositorios que extienden del padre, los cuales se alojan, o no, en distintas organizaciones. Es por esto, que con tanta variedad entre equipos hemos tenido que recurrir a la creación de algunas variables para personalizar mediante ellas todo el proceso.

Para crear una variable debemos ir a la pestaña "settings" dentro de nuestra aplicación de Heroku, ver imagen 8.

_Imagen 8 - Configuración de variables_    
![image](https://user-images.githubusercontent.com/14946011/50693556-9a54b880-1037-11e9-8fb5-b5d2f4c1a79b.png)

Las variables que hemos creado son dos:
- HEROKU: Esta variable la usaremos en el archivo "settings.py" del proyecto para especificar que queremos una configuración concreta si se está desplegando en Heroku (se ha creado algo similar tanto con travis como con la configuración local de nuestra máquina).
- REPO_NAME: Esta variable contendrá únicamente el nombre de la aplicación de Heroku. Esto se ha realizado para que, al tener compartido el mismo archivo local en todos los repositorios, cada uno pueda desplegarse con una aplicación distinta.

En la siguiente imagen (imagen 9) mostramos la configuración realizada en el archivo "settings.py", en la cuál se pueden apreciar las dos variables.

_Imagen 9 - Settings.py donde se usan las variables_    
![image](https://user-images.githubusercontent.com/14946011/50693762-3979b000-1038-11e9-8d13-23d3b6bd5140.png)

En concreto, la segunda variable se utiliza del modo anteriormente explicado debido a que Heroku siempre se despliega con una URL concreta formada por el patrón que se muestra en esa imagen. Aun así, podéis consultar la ruta de despliegue de vuestra aplicación en la pestaña "settings" de la aplicación de Heroku. En nuestro caso podemos ver nuestra ruta en la imagen 10.

_Imagen 10 - URL de despliegue de nuestra aplicación_    
![image](https://user-images.githubusercontent.com/14946011/50693931-c6246e00-1038-11e9-8c07-65f550f76b3d.png)

Donde se puede observar que la parte subrayada es el nombre que pusimos a la aplicación de Heroku.

Y por lo tanto nuestras variables quedarían tal y como se muestran en la imagen 11.

_Imagen 11 - Variables definidas en la aplicación de Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50693984-ed7b3b00-1038-11e9-9bc8-0177f319975f.png)

### Paso 4: Crear los archivos de configuración en nuestro repositorio de GitHub
Para nuestra configuración, tal como hemos ido explicando aquí, necesitaríamos crear tres archivos nuevos ("Procfile", "runtime.txt" y "local_settings_heroku.py") y modificar otros dos ("requirements.txt" y "settings.py").

**Nota: tener cuidado con las mayúsculas y las minúsculas en el nombre del archivo, ya que si no coinciden no funcionará.**

#### **Procfile**
Se encarga de ejecutar ciertos comandos que permitan la ejecución posterior de la aplicación a la hora de desplegar.

```
% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py makemigrations && python manage.py migrate && echo "from django.contrib.auth import get_user_model; User = get_user_model();\nif not User.objects.filter(email='"'"'admin@decide.com'"'"').exists(): User.objects.create_superuser('"'"'admin@decide.com'"'"', '"'"'practica'"'"')" | python3 ./manage.py shell'
% especifica el comando para lanzar Decide
web: sh -c 'cd decide &&  python manage.py makemessages -l es && python manage.py makemessages -l ca && python manage.py compilemessages -l es && python manage.py compilemessages -l ca && gunicorn decide.wsgi --log-file -'
```

Adicionalmente, hemos descubierto que si se añade la orden "makemigrations" desde este archivo puede dar problemas más adelante a la hora de crear un superusuario para la base de datos. Por eso se ha incluido la creación de un superusuario automáticamente.

El superusuario creado por defecto es:
- User: admin@decide.com
- Password: practica

En el **[Paso 6](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-del-despliegue-con-Heroku#paso-6-creaci%C3%B3n-de-superusuario-en-heroku)** se explicará como crear nuevos superusuarios.

Para que funcione la orden "compilemessages" es necesario tener instalado el paquete"gettext". Puesto que en Heroku no es posible instalar dicho paquete, tendremos que añadir un buildpack.

Accedemos a nuestra aplicación de Heroku, y dentro de "settings", en el apartado buildpack, añadimos la siguiente URL:
https://github.com/grauwoelfchen/heroku-buildpack-gettext.git

Nos debe quedar igual que en la imagen 12:

_Imagen 12 - Buildpacks en Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50972389-d039e700-14e6-11e9-865f-f0a83b11d1c9.png)

Este cambio tendrá lugar la siguiente vez que despleguemos Heroku (es probable que tarde bastante), y lo que conseguiremos con esto será obtener las traducciones de la página mediante la compilación de los mismos.

#### **runtime.txt**
En este caso sólo especificaremos la versión de python que se usará, mostrada en la imagen 13.

_Imagen 13 - Archivo runtime.txt_    
![image](https://user-images.githubusercontent.com/14946011/50694529-65963080-103a-11e9-98b4-dce182811b48.png)

#### **local_settings_heroku.py**
En este archivo incluiremos la configuración local personalizada para Heroku con el contenido mostrado en la imagen 14.

_Imagen 14 - Archivo local_settings_heroku.py_    
![image](https://user-images.githubusercontent.com/14946011/50694617-abeb8f80-103a-11e9-89cd-63ea6d9e53ae.png)

Lo más importante en este caso es la inclusión de la línea: "APIS = {}"

#### **requirements.txt**
Tan sólo deberemos añadir las dos líneas que se muestran en la imagen 15.

_Imagen 15 - Archivo requirements.txt_    
![image](https://user-images.githubusercontent.com/14946011/50694717-ed7c3a80-103a-11e9-9639-08ea87d4beff.png)

#### **settings.py**
Tal y como mostramos en el paso 3 (ver imagen 16).

_Imagen 16 - Código parcial del archivo settings.py_    
![image](https://user-images.githubusercontent.com/14946011/50694799-261c1400-103b-11e9-89d4-6ccd0ec8c813.png)

### Paso 5: Comprobar que todo funciona
Para la comprobación final, tendremos que realizar un push a la rama que hayamos seleccionado en el paso 2. En nuestro caso es a la rama master.

Una vez realizado el push esperaremos a que pase Travis (si tenemos marcada la casilla de integración continua). En el caso de que no estuviese marcada el despliegue comenzará al momento.

Para visualizarlo podremos ir a nuestra aplicación de Heroku, y en la página principal nos aparecerá un mensaje avisando que se está desplegando donde podremos ver el log.

Una vez haya terminado el primer despliegue podremos ver en la imagen 17 como se ha generado la base de datos y se ha desplegado correctamente:

_Imagen 17 - Despliegue de Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50695103-020d0280-103c-11e9-9ab1-003d890fc21c.png)

Debemos saber que existe una opción desde GitHub que nos permite ver dicho despliegue automáticamente. Para ello debemos ir a nuestro repositorio, y aparecerá la opción "enviroments" (ver imagen 18).

_Imagen 18 - Enviroments en repositorio de GitHub_    
![image](https://user-images.githubusercontent.com/14946011/50695250-79db2d00-103c-11e9-8ada-a0a4cea95755.png)

Si accedemos a ella podremos ver todos los sistemas, enlazados, que estamos utilizando para desplegar nuestra aplicación de GitHub.

_Imagen 19 - Acceso desde GitHub al despliegue de Heroku_    
![image](https://user-images.githubusercontent.com/14946011/50695394-cfafd500-103c-11e9-935e-aaefa268cc04.png)

En la imagen 19, si pulsamos en "View deployment" podremos ver nuestra aplicación funcionando.

### Paso 6: Creación de Superusuario en Heroku
Para poder acceder al panel de administración de django, en nuestra aplicación de Heroku, debemos crear un superusuario.

En el Paso 4 creamos un superusuario por defecto (mediante el archivo Procfile). Por lo que con dicho usuario ya podríamos acceder al panel de administración.

No obstante, se pueden crear más cuentas de superusuario. Para ello deberemos ejecutar algunos comandos 'adicionales' debido a que las migraciones no quedan guardadas en el repositorio y por lo tanto no podríamos llamar al método 'createsuperuser' sin más.

Para ello utilizaremos el **cliente de Heroku**.

Instalaremos el cliente de Heroku. Recomendamos utilizar el entorno virtual para realizar dicha instalación.
`$ sudo snap install --classic heroku`

Una vez instalado, iniciamos sesión en heroku.
`$ heroku login`

Si tuviesemos las migraciones directamente en el repositorio podríamos usar el siguiente comando para crear el superusuario en la base de datos de la aplicación de Heroku.
`$ heroku run -a decide-autenticacion "sh -c 'cd decide && python manage.py createsuperuser'"`

Pero en nuestro caso, deberemos crear las migraciones antes, ya que no persisten en la aplicación de Heroku, y no las hemos incluido en el repositorio para evitar posibles conflictos.

Por lo tanto ejecutaremos los siguientes comandos:
```
$ heroku run -a decide-ganimedes bash
$ ./decide/manage makemigrations
$ ./decide/manage migrate
$ ./decide/manage createsuperuser
```
Donde "decide-autenticacion" corresponderá al nombre de la aplicación que hayamos creado en Heroku.

En la imagen 20 mostramos como deberemos rellenar los campos de registro del superusuario tal y como se haría en local (en nuestro caso, email y contraseña).

_Imagen 20 - Registro de superusuario_    
![image](https://user-images.githubusercontent.com/14946011/50711358-4618fb00-106e-11e9-899a-7011484683d0.png)

Para finalizar, tal y como se muestran en las imágenes 21 y 22, si accedemos a la url donde está desplegada la aplicación. Podremos acceder al panel de control con el usuario que acabamos de crear.

_Imagen 21 - Inicio de sesión del panel de administración de django_    
![image](https://user-images.githubusercontent.com/14946011/50711515-c17aac80-106e-11e9-9c88-8e0a8fd83a7b.png)

_Imagen 22 - Panel de administración de django_    
![image](https://user-images.githubusercontent.com/14946011/50711540-d0615f00-106e-11e9-8c49-f1c7c73ef5d8.png)

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-del-despliegue-con-Docker)**