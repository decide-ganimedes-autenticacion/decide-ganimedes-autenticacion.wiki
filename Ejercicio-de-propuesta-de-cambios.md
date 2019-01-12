### Ejercicio de propuesta de cambio

Para la realización de este ejercicio se parte de un entorno de desarrollo preparado para trabajar tal y como se expone en el apartado [Entorno de desarrollo](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Entorno-de-desarrollo)

Este caso se ha creado explícitamente para mostrar todo el proceso de cambio que seguimos dentro del equipo mediante un ejemplo simple y sencillo, por ello se asume que la solución al problema presentado a continuación no tiene por qué ser real.

**Ejercicio propuesto**

Uno de los miembros del equipo ha encontrado un error en ciertas traducciones al realizar el despliegue de la aplicación en Heroku.
Considera que puede ser un error leve pero que debe ser solucionado cuanto antes.
Además, puesto que es algo que podría tocar cualquier módulo, deberá ponerse en contacto con el resto de grupos para coordinarse y que no trabaje más de un módulo en el mismo error.

**Paso 1: Abrir una incidencia (Issue)**

Para comenzar el proceso de cambio, debemos abrir una incidencia.

![image](https://user-images.githubusercontent.com/14946011/51061625-31031580-15f4-11e9-865d-0a47fcd0548d.png)

En este caso elegimos la primera opción "Informe de bug para replicar".
Automáticamente se nos generará una incidencia con una plantilla (a rellenar), todos los miembros de la organización asignados por defecto, así como las etiquetas "bug" y "para replicar".

![image](https://user-images.githubusercontent.com/14946011/51061966-69efba00-15f5-11e9-8241-c566b1698ab3.png)

Añadimos la etiqueta "prioridad:media" para indicar el grado de urgencia que tiene la incidencia.

![image](https://user-images.githubusercontent.com/14946011/51062022-9b688580-15f5-11e9-992b-3c3e16be3686.png)

Asignamos la incidencia al proyecto actual, de esta forma, como veremos más adelante, podremos gestionar todas las incidencias que se han asignado a un proyecto concreto. Así como ver el estado del proyecto de un vistazo general.

![image](https://user-images.githubusercontent.com/14946011/51062101-e2ef1180-15f5-11e9-8d03-02d35c0412fe.png)

Además, enlazamos la incidencia con el Milestone en el que queremos que se desarrolle su solución. En nuestro caso es el M3.

![image](https://user-images.githubusercontent.com/14946011/51062200-54c75b00-15f6-11e9-9b0b-8965263e76a8.png)

A continuación escribimos un título descriptivo del problema y rellenamos toda la plantilla con la información necesaria.

![image](https://user-images.githubusercontent.com/14946011/51062919-fea7e700-15f8-11e9-8b3c-ea60fb32cf9c.png)

**Paso 2: Aceptar y comenzar la incidencia**

Como hemos mencionado en el paso 1, podemos acceder a la sección de incidencias de un proyecto, para organizarlas, e incluso automatizar sus acciones.
En este caso, aceptaremos la incidencia que acaba de crearse en nuestro repositorio moviéndola a la columna de la derecha.

![image](https://user-images.githubusercontent.com/14946011/51063145-fd2aee80-15f9-11e9-9c31-6995282b6bb7.png)

Una vez se haya aceptado, cualquier persona podrá optar por empezar a trabajar en la incidencia si la tiene asignada y ésta aun no se ha comenzado.
Para ello, tendrá que mover la incidencia a la columna "Comenzado" de la misma forma que antes.

![image](https://user-images.githubusercontent.com/14946011/51063320-c73a3a00-15fa-11e9-9359-89f3e527ad3d.png)

**Paso 3: Replicar incidencia al repositorio padre**

El jefe de proyecto debe replicar la incidencia al repositorio padre. Para poner en conocimiento a todos los módulos del fallo que hay en estos momentos en el repositorio, y evitar que más de un módulo se ponga a trabajar en ello.
Es por eso, que además de replicar la incidencia la marcará como aceptada y comenzada, al igual que se ha hecho en nuestro repositorio, para hacer ver a todos que ya estamos trabajando en ese fallo.

![image](https://user-images.githubusercontent.com/14946011/51064050-0fa72700-15fe-11e9-88a3-d6a9fd59e718.png)

Además, el jefe de proyecto avisará a su vez de que ésta ha sido replicada, para poder comenzar a trabajar sobre ella sin problemas.

![image](https://user-images.githubusercontent.com/14946011/51064030-fa31fd00-15fd-11e9-8b2b-4804c43326a7.png)

**Paso 4: Corrección y revisión del problema**

Para la realización de este paso, se deben realizar las siguientes tareas:
- Crear una rama nueva:

Creamos una rama a partir de la rama actualizada "develop". Para ello utilizaremos los siguientes comandos:
```
$ git pull origin develop
$ git checkout -b errorTraduccionesHeroku
```

![image](https://user-images.githubusercontent.com/14946011/51064342-7b3dc400-15ff-11e9-8514-3389903d0988.png)

Con esto tenemos una rama nueva y actualizada en la que podremos experimentar, probar y corregir todos los cambios necesarios.

- Cambiar el código necesario:

Para cambiar el código, utilizamos la herramienta Visual Studio Code.
En este caso concreto, hemos descubierto que el error se encuentra en el archivo Procfile

![image](https://user-images.githubusercontent.com/14946011/51064640-fc498b00-1600-11e9-9b6b-12eb6b65148c.png)

Más concretamente a la hora de compilar los mensajes, ya que solamente se encuentra la compilación de los mensajes en Español. Para arreglar el problema, generalizamos el comando para que ejecute la compilación de todos los idiomas disponibles.

![image](https://user-images.githubusercontent.com/14946011/51064692-42065380-1601-11e9-8289-72f85857aabe.png)

- Comprobar que el problema se ha solucionado:

Para la comprobación del problema, tenemos que ejecutar los mismos pasos descritos en la incidencia, y verificar que efectivamente obtenemos el resultado esperado.
Puesto que, en este caso, el problema se encuentra al realizar un despliegue de Heroku, tendremos que subir el código nuevo al repositorio antes de comprobarlo.

Para ello utilizamos los siguientes comandos:

```
$ git add Procfile
$ git commit
$ git push origin errorTraduccionesHeroku
```

![image](https://user-images.githubusercontent.com/14946011/51065067-2ac86580-1603-11e9-8fd2-1b2b4445f7c2.png)

Donde, al realizar el commit, escribiremos en la primera línea un título descriptivo, luego dejaremos una línea en blanco y comenzaremos la descripción donde detallaremos un poco más los cambios agregados y referenciaremos la incidencia.

![image](https://user-images.githubusercontent.com/14946011/51065019-fd7bb780-1602-11e9-8348-f738c5b01f81.png)

Una vez que todo el código se ha subido, podremos observar como el commit realizado queda referenciado en la incidencia.

![image](https://user-images.githubusercontent.com/14946011/51065494-5ea48a80-1605-11e9-8436-a192a5d0de70.png)

A continuación, tendremos que ejecutar un despliegue manual de Heroku (ya que por defecto tenemos configurado para que se despliegue únicamente al actualizarse la rama master).

Para ello accedemos a la aplicación de Heroku, y en la pestaña deploy (al final) podremos seleccionar la rama sobre la que queremos forzar el despliegue.
Una vez finalizado el despliegue podremos acceder a la página de la aplicación donde realizaremos las pruebas antes mencionadas.

![image](https://user-images.githubusercontent.com/14946011/51065234-1afd5100-1604-11e9-802a-dcdaf08fd8dd.png)

En nuestro caso, tras ejecutar los pasos explícitos de la incidencia, comprobamos que se muestra correctamente el catalán traducido:

![image](https://user-images.githubusercontent.com/14946011/51065277-5566ee00-1604-11e9-8dad-4eac6156e134.png)

**Paso 5: Comentar la incidencia y su resolución**

Puesto que ya se ha solucionado el problema, debemos redactar la solución que hemos encontrado para, que si en un futuro hiciera falta, pudiésemos consultar toda la información sobre la incidencia, sabiendo el procedimiento que se siguió hasta resolverse.

Es por esto, que vamos a comentar la incidencia con la solución obtenida.
Y una vez comentada, actualizaremos su estado

![image](https://user-images.githubusercontent.com/14946011/51065653-50a33980-1606-11e9-9b95-406d3084a799.png)

**Paso 6: Petición de cambio en la incidencia**

Hemos recibido una nueva petición de cambio en la misma incidencia.

![image](https://user-images.githubusercontent.com/14946011/51065925-c4921180-1607-11e9-9f7a-eb248573f50a.png)

Puesto que aún no hemos integrado todos los cambios con el repositorio padre, vamos a corregir ambos errores a la vez. Por lo que lo primero será volver a poner el estado de la incidencia en "comenzado" y repetir el "Paso 4".

En este caso se corrige el error que se menciona en el comentario.

![image](https://user-images.githubusercontent.com/14946011/51066145-d9bb7000-1608-11e9-8a84-41dd29baa0e2.png)

Se sube al repositorio y se comprueba que el mensaje se muestra.

_Mensaje del commit_
![image](https://user-images.githubusercontent.com/14946011/51066285-96153600-1609-11e9-8451-271980ef1e7a.png)

_Comandos utilizados para subir el código al repositorio_
![image](https://user-images.githubusercontent.com/14946011/51066307-ae855080-1609-11e9-81a2-91404026f611.png)

_Comprobación en la aplicación de Heroku_
![image](https://user-images.githubusercontent.com/14946011/51066396-379c8780-160a-11e9-81bd-c51082e0e95d.png)

Y seguidamente volvemos a proceder con el "paso 5".

_Comentando incidencia y cambiando estado_
![image](https://user-images.githubusercontent.com/14946011/51066478-a11c9600-160a-11e9-8d6f-c6f86ef45e3d.png)

**Paso 7: Integrar los cambios en develop**

Este paso consiste en actualizar la rama "develop" con los cambios que hemos realizado en la otra rama.
Esto lo realizamos así, ya que la rama master tan sólo la podemos actualizar mediante un "pull reques". Y dichos "pull request" los creamos únicamente desde develop. Por lo que, la últimas comprobaciones, antes de subir los cambios a master, se comprueban en develop integrando todas las funcionalidades de la aplicación.

En este caso, no se han producido más cambios (aparte del que hemos realizado nosotros), pero si hubiese más cambios, al unir ambas ramas podría dar conflictos, los cuales tan sólo tendrían que arreglarse y comprobar que las funcionalidades siguen funcionando correctamente.

Por lo tanto, ejecutaremos los siguientes comandos:

```
$ git checkout develop
$ git pull origin develop
$ git merge errorTraduccionesHeroku
$ git push origin develop
```

Y así se vería en la consola:

![image](https://user-images.githubusercontent.com/14946011/51066633-a4fce800-160b-11e9-8ba0-5fe95fd49ebf.png)

**Paso 8: Integración contínua con Travis**

Una vez finalizados los comandos ya habremos integrado ambas ramas.
Para comprobar que la aplicación sigue funcionando con normalidad utilizaremos la herramienta Travis.

En [esta build](https://travis-ci.org/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/builds/478607817) de Travis podemos ver que se ha efectuado correctamente, por lo que seguiremos adelante en el proceso.

**Paso 9: Pull Request a master**

Para crear el pull request a master utilizaremos GitHub directamente desde la web.
Para ello, dentro de nuestro repositorio, seleccionaremos la opción "new pull request", elegiremos pasar los cambios de "develop" a "master" y pulsaremos en "create pull request".

![image](https://user-images.githubusercontent.com/14946011/51067226-746b7d00-1610-11e9-80c0-a362cffec933.png)

Se nos abrirá la plantilla personalizada para la creación de Pull Request.

![image](https://user-images.githubusercontent.com/14946011/51067293-27d47180-1611-11e9-9fdb-76b88605be33.png)

Una vez creado el pull request será necesaria la aprobación de dos o más miembros del equipo (distintos al creador) para poder aceptarlo.
Además, si los test de Travis tampoco pasan, se impediría la aceptación del Pull Request como medida de precaución.

![image](https://user-images.githubusercontent.com/14946011/51067571-b8ac4c80-1613-11e9-974d-0a9b3d5e9678.png)

**Paso 10: Test de travis, release y despliegue en Heroku**

Cuando se acepta un pull request a nuestra rama master comienzan a pasarse automáticamente los test de travis de manera automática.

Además, puesto que se ha realizado un cambio a la rama master, tenemos configurada la automatización de la release.

Por último, tras la creación de la release, travis pasará automáticamente de nuevo sus test sobre ésta y sólo, en el caso de que todos los test anteriores desde la aceptación del pull request hayan pasado satisfactoriamente, comenzará de manera automática el despliegue de Heroku.

Podemos consultar los test de travis y el despliegue de Heroku de este cambio en los siguientes enlaces:

- [Comprobación de travis tras la aceptación del pull request](https://travis-ci.org/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/builds/478715590)
- [Comprobación de travis sobre la nueva release creada](https://travis-ci.org/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/builds/478716554)
- [Build de Heroku](https://dashboard.heroku.com/apps/ganimedes-authentication/activity/builds/e3ddc76d-11f7-4ab6-ad0b-d416cad88813)
- [Despliegue de Heroku](https://dashboard.heroku.com/apps/ganimedes-authentication/activity/releases/d520d72a-4317-4cd5-8bd4-36acf3841f82)

**Paso 11: Integrar cambios en masterPR**

"masterPR" es una rama creada únicamente con la finalidad de enviar nuestros cambios a la rama del repositorio padre.
Es por esto, que al integrar nuestros cambios en dicha rama, tendremos que asegurarnos de que los archivos de configuración personalizados para nuestro repositorio se cambian y se dejan tal y como deben aparecer en el repositorio padre.

Lo primero que haremos será actualizar nuestra rama master en local (ya que el pull request se ha aceptado).

```
$ git checkout master
$ git pull origin master
```

Una vez actualizada nos movemos a la rama masterPR, la actualizamos e integramos los nuevos cambios en ella.

```
$ git checkout masterPR
$ git pull origin masterPR
$ git merge master
```

![image](https://user-images.githubusercontent.com/14946011/51074021-cb596c80-1679-11e9-99c6-aec1b766f0c8.png)

**Paso 12: Excluir cambios personalizados**

Como podremos observar en la imagen anterior, se han agregado muchos archivos nuevos, aparte de los archivos que hemos añadido nosotros.
Muchos de ellos son configuraciones personalizadas para nuestro repositorio, por lo que habrá que modificarlos como explicaremos a continuación. Pero hay otros archivos que se han modificado en otros módulos. Esto se debe a que el jefe de proyecto va actualizando la rama develop continuamente con los cambios que llegan al repositorio padre. Por lo tanto, en un pull request anterior al nuestro, se integró nuestro repositorio con el del padre, pero no se llegó a actualizar la rama masterPR debido a que no era necesario subir al repositorio padre ninguna funcionalidad nueva. Más adelante, cuando vayamos a crear el pull request al repositorio padre, podremos observar como todas las modificaciones que se han producido en masterPR desaparecen y quedarán únicamente las nuevas que hemos incluido nosotros para la corrección de la incidencia.

Por lo tanto, procedemos a la modificación de los archivos personalizados de nuestro repositorio.

Primero modificaremos el archivo pull_request_template.md.

_Izquierda el personalizado, derecha el del repositorio padre._
![image](https://user-images.githubusercontent.com/14946011/51074292-cd252f00-167d-11e9-9351-aa1cfd2d84bd.png)

Eliminaremos la carpeta ISSUE_TEMPLATE.

`$ rm -rf .github/ISSUE_TEMPLATE/`

Añadiremos el archivo local_settings.py al gitignore.

![image](https://user-images.githubusercontent.com/14946011/51074372-aadfe100-167e-11e9-8ee8-967775ba08ef.png)

Añadimos el tag (que se encuentra modificado en nuestro repositorio) dentro del archivo travis.yml.

![image](https://user-images.githubusercontent.com/14946011/51074398-fbefd500-167e-11e9-8c1d-1d3db7330283.png)

En el archivo README.md eliminaremos una pequeña información adicional que damos en nuestro repositorio.

_Hay que eliminar las frases seleccionadas_
![image](https://user-images.githubusercontent.com/14946011/51074437-6e60b500-167f-11e9-9926-9e8a5ef1da91.png)
![image](https://user-images.githubusercontent.com/14946011/51074427-5721c780-167f-11e9-9b42-c986b3c1a21d.png)

Borraremos el archivo "local_settings.py".

`$ rm ./decide/local_settings.py`

En el archivo Dockerfile sustituiremos la ruta de nuestro repositorio por la del repositorio padre.

![image](https://user-images.githubusercontent.com/14946011/51074488-1fffe600-1680-11e9-87ec-8d40819f6c1a.png)

Y por último borraremos la carpeta scripts (ya que es de uso personalizado para nuestro equipo).

`$ rm -rf ./scripts/`

_Nota: todos los comandos de este paso se han realizado desde la raíz del repositorio._

Una vez finalicemos todos los cambios, los deberemos subir al repositorio para posteriormente enviar al repositorio padre.

```
$ git add .
$ git commit
$ git push origin masterPR
```

_Visualizando los comandos_
![image](https://user-images.githubusercontent.com/14946011/51074601-66097980-1681-11e9-9e27-d63f643d6b00.png)

_Contenido del commit_
![image](https://user-images.githubusercontent.com/14946011/51074563-e2e82380-1680-11e9-9957-e5b8ddd6f04f.png)

**Paso 13: El jefe de equipo creará pull request al padre**

Llegados a este punto, el jefe de equipo deberá crear un pull request al padre con toda la información posible que incluya los nuevos cambios realizados en la rama masterPR.

![image](https://user-images.githubusercontent.com/14946011/51074819-05c80700-1684-11e9-9492-4a3ea6df7463.png)

Una vez que se haya creado, tendrán que pasar los test de travis para que pueda ser aceptado.
En nuestro repositorio padre hemos definido que para aceptar un pull request debe haberlo revisado previamente otra persona distinta. Por lo que, en este caso, se ha avisado al módulo de cabina, los cuales se han ofrecido para revisar nuestro pull request con rapidez.

![image](https://user-images.githubusercontent.com/14946011/51075027-68220700-1686-11e9-971c-f8f9a6347851.png)

**Paso 14: Verificación de la incidencia**

Lo que deberemos hacer a continuación será actualizar la incidencia.
Primero comprobaremos que todo está funcionando correctamente una vez más, y en caso positivo actualizaremos el estado de la incidencia a "verificado", puesto que ya se encuentra funcionando en el repositorio padre.

_Comprobación de la incidencia en el repositorio padre_
![image](https://user-images.githubusercontent.com/14946011/51075148-209c7a80-1688-11e9-81bf-8be1440c0f71.png)
_Comprobación de la segunda parte de la incidencia en el repositorio padre_
![image](https://user-images.githubusercontent.com/14946011/51075155-3873fe80-1688-11e9-83f6-27b775a6c498.png)

**Paso 15: Cierre de la incidencia**

Una vez que ya estemos en el estado verificado, procederemos a cerrar la incidencia.
Para ello, escribiremos un breve comentario y pulsaremos en comentar y cerrar la incidencia.

A su vez, procederemos de igual manera a cerrar la incidencia del repositorio padre, referenciando nuevamente, en el comentario final, la incidencia de nuestro repositorio y la solución que se ha obtenido.

Con el cierre de la incidencia se daría por finalizado el problema. Si por algún motivo, el problema persistiese o se generase nuevamente en un futuro, se debería reabrir la incidencia y explicar el motivo por el que se reabre.

_Cierre de la incidencia en nuestro repositorio_
![image](https://user-images.githubusercontent.com/14946011/51075204-e5e71200-1688-11e9-9ebf-c07cb70ec24f.png)

_Cierre de la incidencia en el repositorio padre_
![image](https://user-images.githubusercontent.com/14946011/51075227-0616d100-1689-11e9-82d8-2176f9a76a2e.png)

[Se puede acceder a esta incidencia pulsando aquí.](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/93)

## Enlaces de interés (borrar si no son necesarios)


**[^^ Ir arriba](./Ejercicio-de-propuesta-de-cambios#ejercicio-de-propuesta-de-cambio)** 
**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**