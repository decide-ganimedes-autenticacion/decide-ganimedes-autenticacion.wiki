El proceso de gestión de entregas del proyecto vendrá marcado por una serie de "milestones", cuyas fechas son públicas en la [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/index.php/Proyecto_-_18/19). Dichas fechas serían las siguientes:
- _"M0: Inscripción de los grupos"_
  - _"V 26 Oct (G1 y G2)"_
- _"M1: Sistema funcionando con incremento"_
  - _"M 27 Nov (G1 y G2)"_
- _"M2: Taller de automatización"_
  - _"Semana del 17 de Diciembre (G1 Y G2 en horarios de teoría y laboratorios)"_
- _"M3: Entrega y defensa de poyectos"_
  - _"Semana del 14 de Enero (G1 Y G2 en horarios de teoría  laboratorios)"_
- _"M4: Mejoras"_
  - _"31 Enero (G1 y G2) en horario oficial"_

Al finalizar dichos "milestones", el equipo deberá tener el código del proyecto hasta ese momento disponible en el [repositorio del proyecto](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion), para que sea evaluado por los profesores en las distintas defensas asociadas a dichos "milestones". Aparte del código del proyecto, los profesores se encargarán de evaluar si se han seguido las diferentes gestiones explicadas en los apartados anteriores, todas ellas disponibles en el [repositorio del proyecto](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion). Además, para los "milestones" tres y cuatro, el equipo deberá realizar la entrega a través de un [formulario](https://forms.office.com/Pages/ResponsePage.aspx?id=TmhK77WBHEmpjsezG-bEaQKkCykoczJPnsNJZMMkCNlUQVJTWEYwOUxWSEIzMVhMV083UzNZMVBENy4u) habilitado para ello. Esos dos "milestones", incluirán como entregables, además del [repositorio del proyecto](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion), un documento del proyecto, el entorno de despliegue, y el diario del equipo, como mínimo.

Por otro lado, se ha definido un proceso de gestión de liberaciones, para que el código del proyecto esté disponible en el apartado de "releases" de GitHub (implementado tras acabar el M2). Para ello, cada vez que se añada una nueva funcionalidad (o lo que es lo mismo, aceptar un pull request de nuestra rama `develop` a nuestra rama `master`, según lo visto en la [Gestión del código fuente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente)), se creará una nueva "release" en GitHub. Para aprovechar el potencial de automatización de Travis CI (veáse [Gestión de la construcción e integración continua](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua)), dichas "releases" se realizan automáticamente siempre que Travis CI pase los tests y realice una "build" correcta de la rama `master` del proyecto. Cabe destacar, como veremos en [uno de los apartados de la explicación siguiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-de-liberaciones-y-entregas/#paso-13-a%C3%B1adir-el-apartado-deploy), que es posible configurar Travis CI para que no realice la "release" de un pull request concreto, para los casos en los que el equipo vea conveniente que los cambios incluidos en dicho pull request no son suficientes para crear una nueva "release". La licencia de software elegida entonces para nuestro proyecto se definirá en [el último apartado de este documento](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-de-liberaciones-y-entregas/#licencia-de-software-del-proyecto).

Por tanto, se procede a realizar una explicación de la configuración realizada en Travis CI para la automatización de las "releases" en GitHub de nuestro proyecto, diferenciando los casos de si queremos una configuración para un módulo que no pretenda integrarse con el resto de módulos de su subgrupos de prácticas, o el caso de que sí se desee una integración con algunos o todos los demás módulos. Para esta explicación, se partirá de un script ".travis.yml" de Travis CI bien configurado y funcionando correctamente, según lo visto en la [Gestión de la construcción e integración continua](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua).

## Configuración para un único módulo sin necesidad de integrarse
### Paso 1: Cambiar el script ".travis.yml"
Lo primero que necesitaremos es realizar una serie de cambios en el script ".travis.yml" para que Travis CI realice la "release" en GitHub después de pasar los tests correspondientes. Para ello partiremos del script de la Imagen 1.

_Imagen 1 - Script .travis.yml inicial_    
![image](https://user-images.githubusercontent.com/34518143/50725854-dc97fb80-1104-11e9-9cc8-9f46071b3f9a.png)

#### Paso 1.1: Cambiar el apartado "script"
El primer cambio en dicho script será la inclusión de un comando de git para exportar a un archivo .zip el código del proyecto. Dicho archivo será necesario para realizar la "release" más adelante. Cabe destacar que el archivo se creará en el flujo de trabajo de Travis CI, por lo que se borrara del directorio una vez Travis CI termine, al igual que la base de datos que utilice. Este comando para crear el .zip, el cual se puede observar en la Imagen 2, habrá que escribirlo en el apartado "script" dentro de ".travis.yml".

_Imagen 2 - Código del apartado "script" del ".travis.yml"_    
![image](https://user-images.githubusercontent.com/34518143/50725905-ad35be80-1105-11e9-8219-68ef32f863ed.png)

Podemos observar que al comando en cuestión, `git archive --format zip --output ./decide.zip master` hay que pasarle tres variables: el formato del archivo (en nuestro caso será zip), el nombre del archivo a generar (en nuestro caso es decide.zip y se creará en el directorio actual), y la rama de la cual se exportará el codigo (en nuestro caso será master).

Por otro lado, este comando se encuentra dentro de una condición if. La primera parte de dicha condición (`$TRAVIS_BRANCH == master`) comprueba que Travis CI esté realizando la build en la rama master para exportar el .zip. Esto está configurado de esta manera, ya que nosotros queremos que las releases se hagan desde la rama master (observemos que al .zip le exportamos el código de la misma rama que pongamos en esta condición, sino el comando devolverá error), pero la rama puede ser cualquiera. La segunda parte de la condición (`$DEPLOY_TRAVIS == "1"`), comprueba que una variable de entorno creada en la web de Travis, llamada "DEPLOY_TRAVIS", tenga su valor en 1. Esta comprobación se usa para que, cuando no queramos realizar releases en la rama especificada por cualquier razón, cambiemos su valor a 0 (ya veremos más adelante como se configuran las variables de entorno en la web de Travis).

Despúes del comando, se encuentra un "echo" de un mensaje, utilizado para comprobar en el log de una build de Travis CI si el .zip se ha creado o no, ya que el comando (como se pueden ver en la Imagen 3 y la Imagen 4) siempre devuelve un 0, tanto si entra dentro del if como si no:

_Imagen 3 - Caso en el que no ha entrado dentro del if (push a la rama develop)_    
![image](https://user-images.githubusercontent.com/34518143/50726039-a3ad5600-1107-11e9-9f53-bcbf62943e5a.png)

_Imagen 4 - Caso en el que sí ha entrado dentro del if (push a master)_    
![image](https://user-images.githubusercontent.com/34518143/50726061-e111e380-1107-11e9-9a56-afff62a07ee0.png)

#### Paso 1.2: Añadir el apartado "before_deploy"
El segundo cambio será la inclusión de un apartado "before_deploy", el cual utilizaremos para crear la tag correspondiente a la release que se va a generar. El código de dicho apartado se puede ver en la Imagen 5, el cual explicaremos a continuación.

_Imagen 5 - Código del apartado "before_deploy" del ".travis.yml"_    
![image](https://user-images.githubusercontent.com/34518143/50726091-6e553800-1108-11e9-9dc2-7a91b6b2e6ca.png)

Los dos primeros comandos de la Imagen 5 se usarán para indicar a GitHub nuestro nombre y email utilizados para subir la tag, igual que tenemos que configurarlo cuando nos bajamos el repositorio a nuestra máquina. En nuestro caso, hemos puesto el nombre de usuario de GitHub y el email asociado de nuestro coordinador.

El tercer comando, crea una variable llamada "YEAR" con el año actual, la cual se usa para introducir el año en la tag de la "release". Este comando es algo opcional nuestro, ya que queremos que nuestras tags sean de la forma v2.0.0-2019.

El cuarto comando, guarda en una variable la tag que queremos añadir a la "release". En nuestro caso, dicha tag será de la forma v2.0.0-2019, donde el primer número vendrá de una variable de entorno llamada "MILESTONE_TRAVIS" (más adelante explicaremos como se crean), el siguiente número es un 0, el siguiente proviene de una variable de entorno por defecto de Travis, la cual es el número de la build actual ("TRAVIS_BUILD_NUMBER), y finaliza con el año, obtenido de la variable creada en el comando anterior. Se pueden consultar todas las variables de entorno por defecto que tiene Travis en el siguiente enlace a su web: https://docs.travis-ci.com/user/environment-variables/. Estas variables nos pueden servir de ayuda para construir una tag personalizada, según los parámetros que queramos incluir en ella. Para más información sobre el versionado elegido, consultar [el apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-de-liberaciones-y-entregas/#pol%C3%ADtica-de-nombrado-e-identificaci%C3%B3n-de-los-entregables).

Por último, hay que añadir dicha tag a GitHub. Al último comando se le pasa la variable con la tag creada anteriormente, y se le añade un mensaje (esto es opcional).

#### Paso 1.3: Añadir el apartado "deploy"
El último cambio en ".travis.yml" será la inclusión del apartado "deploy", el cual será el encargado de crear la release. El código de dicho apartado se puede ver en la Imagen 6, y pasaremos a ver a continuación.

_Imagen 6 - Código del apartado "deploy" del ".travis.yml"_    
![image](https://user-images.githubusercontent.com/34518143/50726195-d6584e00-1109-11e9-9d11-79f596863335.png)

En este apartado, lo primero que hay que hacer es indicar que dicho deploy es para hacer una "release". Para esto es `provider: releases`.

Después, tenemos que introducir un token de GitHub, el cual usará Travis CI para autenticarse en nuestro repositorio, y poder añadir la release. Este token, deberá ir encriptado, ya que sino GitHub tiene mecanismos de protección que solo permite usar el token públicamente como tal una vez. Por ello, tras `api-key:` debemos indicar que el token va encriptado con `secure`. Explicaremos cómo crear este token en el siguiente paso.

Luego, debemos indicar el archivo con el código del proyecto. Aquí deberemos escribir el nombre del fichero .zip que hemos generado en el apartado "script".

Para eliminar todos los cambios realizados en el repositorio durante el deploy, usamos `skip_cleanup: true`.

Por último, tenemos que incluir una serie de condiciones en el `on:`:
- La rama en la que queremos realizar la release, en nuestro caso, será en la rama master (`branch: master`).
- Usaremos la variable usada al exportar el .zip, "DEPLOY_TRAVIS", para que solo se realice la release si ésta tiene valor 1, para así evitar que se hagan releases si no queremos (`condition: $DEPLOY_TRAVIS = 1`).
- Para que Travis CI no nos pregunte por la tag que queremos añadir, y así utilice la creada en el apartado "before_deploy"), pondremos `tags: false`.
Cabe destacar, que estas condiciones también afectan a los comandos del apartado "before_deploy", es decir, Travis CI no realizará dichos comandos si está realizando la build en una rama diferente a la que hemos especificado (master en nuestro caso, ver Imagen 7), o si la variable "DEPLOY_TRAVIS" está a 0. Es por esta razón, que no hemos comprobado estas dos condiciones con un if en el apartado "before_deploy", como sí hicimos en el apartado "script" para el comando que exportaba al .zip.

_Imagen 7- Mensaje al realizar Travis CI una build en la rama develop_    
![image](https://user-images.githubusercontent.com/34518143/50727066-baf34000-1115-11e9-8213-a5556677a1fe.png)

Otro aspecto importante a recalcar es que, por defecto, los releases no se realizarán al crear un pull request a la rama especificada (ver Imagen 8), solo se creará cuando dicho pull request es aceptado y realizado el "merge".

_Imagen 8 - Mensaje al realizar Travis CI una build de un pull request_    
![image](https://user-images.githubusercontent.com/34518143/50727073-cb0b1f80-1115-11e9-911e-76e6418d2bd3.png)

### Paso 2: Creación del "Personal access token"
Debido a que las organizaciones no tienen un "Personal access token" deberemos crear uno desde la cuenta de GitHub de algunos de los propietarios de dicha organización. Para ello, nos vamos al apartado "Settings" de nuestro perfil, luego a "Developer settings", y ahí entramos en "Personal access tokens". Para crear un nuevo token, pulsamos en el botón de "Generate new token", y nos llevará a una vista como la de la Imagen 9.

_Imagen 9 - Vista de creación de un "personal access token"_    
![image](https://user-images.githubusercontent.com/34518143/50726388-a65e7a00-110c-11e9-9fec-b064202fcf09.png)

En ella, escribimos una descripción del token en el apartado "Token description", seleccionamos todos los permisos de "repo" en el apartado "Select scopes", y le damos a "Generate token". Esto nos devolverá a la vista anterior, y habrá aparecido el número del nuevo token creado.

El siguiente paso, será encriptarlo con los algoritmos de Travis para poder usarlo en ".travis.yml". Para ello, tendremos que instalar Travis CLI:

     gem install travis

Una vez instalado, ejecutaremos el siguiente comando, al cual hay que añadirle el número del token donde pone "token_git" (quitando las comillas):

     travis encrypt "token_git"

Este comando nos devolverá el token encriptado (un conjunto bastante extenso de número, letras y símbolos), el cual deberemos añadir en el apartado "deploy" de ".travis.yml", concretamente en `api-key: secure:`.

### Paso 3: Configuración de las variables de entorno en la web de Travis
Para configurar las variables de entorno que hemos ido nombrando a lo largo de la explicación, deberemos entrar en la web de [Travis](https://travis-ci.org/), acceder al repositorio de nuestro proyecto, y entrar en "Settings". En esta vista, encontraremos un apartado de "Environment Variables" como el de la Imagen 10.

_Imagen 10 - Apartado de "Environment Variables" de Travis_    
![image](https://user-images.githubusercontent.com/34518143/50726516-b9724980-110e-11e9-9d0b-73354ce6f461.png)

En dicho apartado, tendremos que ir introduciendo el nombre de la variable de entorno que queramos crear en el apartado "Name", y el valor que tendrá, en el apartado "Value". El selector de "Display value in build log" lo pondremos a true solo cuando queramos que el valor de esa variable se muestre el log de la build de Travis CI. Esto no es recomendable cuando creemos variables con contenido privado, como veremos posteriormente. Además, el valor de la variable no podrá ser visualizado si dicho selector está en false. Cabe destacar que, una vez creada la variable de entorno, no podremos editarla, teniendo que borrarla y crearla de nuevo.

Las variables de entorno que tendremos que crear para que nuestra configuración funcione adecuadamente, según lo visto en esta explicación, son las siguientes:
- **DEPLOY_TRAVIS**: cuyo valor será 1 si queremos que se realice la release, u otro si no queremos que se realice.
- **MILESTONE_TRAVIS**: cuyo valor será el milestone actual del release. Esta variable de entorno es opcional, según como quieras nombrar las tags.

Aparte de estas dos variables de entornos, se pueden crear cualquier otra que ayude a nombrar las tags de las releases. Al final, nuestro apartado de "Environment Variables" debe quedar de una forma parecida a los que se ve en la Imagen 11.

_Imagen 11 - "Environment Variables" configuradas_    
![image](https://user-images.githubusercontent.com/34518143/50726675-c728ce80-1110-11e9-9e48-6eb2b6dc1f11.png)

---

## Configuración compartida para subir a un repositorio padre
En el caso de que los módulos se hayan distribuidos en distintos repositorios, los cuales tengan un padre común para integrarse todos ellos, y se quiera compartir la configuración de las "releases" automáticas con Travis CI (como es el caso de Decide-Ganímedes), habrá que crear algunas variables de entorno extras y hacer unos pequeños cambios en ".travis.yml".

### Paso 1: Modificaciones en ".travis.yml"
A lo largo de la configuración realizada en este script para la automatización de las releases, hemos ido introduciendo información como el token, el usuario y el email de GitHub, o el nombre del fichero .zip, los cuales no van a ser los mismos para todos los repositorios. Además, el token es algo que debemos mantener guardado, ya que le hemos dado todos los permisos de "repo", con lo que cualquiera con dicho token puede acceder y modificar nuestros repositorios.

#### Paso 1.1: Modificaciones en el apartado "script"
En este apartado, realizaremos dos modificaciones: una para que cada repositorio pueda realizar las releases en la rama que prefiera, y otra para que cada repositorio escoja el nombre del fichero .zip que prefiera.

_Imagen 12 - Apartado "script de ".travis.yml" modificado_    
![image](https://user-images.githubusercontent.com/34518143/50726805-51256700-1112-11e9-9f55-90f0ac947379.png)

Como podemos observar en la Imagen 12, hemos introducidos dos variables de entorno nuevas:
- **RAMA_TRAVIS**, la cual tendrá como valor el nombre de la rama en la que se quiera realizar las releases.
- **NOMBRE_ZIP**, la cual tendrá como valor el nombre del fichero .zip que contendrá el código del repositorio.

#### Paso 1.2: Modificaciones en el apartado "before_deploy"
En este apartado, deberemos introducir tres variables, una para el usuario de GitHub, otra para el email (para que cada repositorio introduzca el usuario y el email con el que van a subir las tags a GitHub), y otra para la forma de la tag que se va a asociar a la release.

_Imagen 13 - Apartado "before_deploy" de ".travis.yml" modificado_    
![image](https://user-images.githubusercontent.com/34518143/50728743-45946900-112f-11e9-9534-1eb2a2c95334.png)

Nótese en la Imagen 13 que ya no es necesario los comandos para crear la variable "GIT_TAG", ya que ésta pasa a ser una variable de entorno y se creará en la web de Travis. Las tres variables serían:
- **USER_TRAVIS**, la cual tendrá como valor el usuario de GitHub para subir las tags.
- **EMAIL_TRAVIS**,  la cual tendrá como valor el email para subir las tags.
- **GIT_TAG**, la cual tendrá como valor el formato para la tag que prefiramos, pudiéndosele añadir a este formato otras variables de entorno, como en la configuración anterior.

#### Paso 1.3: Modificaciones en el apartado "deploy"
En este apartado, tendremos que incluir tres variables de entorno, dos nombradas anteriormente para el nombre del .zip y la rama de releases, y otra para el token.

_Imagen 14 - Apartado "deploy" de ".travis.yml" modificado_    
![image](https://user-images.githubusercontent.com/34518143/50726893-72d31e00-1113-11e9-828c-b7f0cc29fc1f.png)

Las tres variables, a ver en la Imagen 14, serían las siguientes:
- **TOKEN_TRAVIS**, la cual tendrá como valor el número del "Personal access token" creado en GitHub **SIN** pasarlo por el comando `travis encrypt`, es decir, el número del token se copia directamente en la web de Travis para crear dicha variable. Importante mantener en false el selector de "Display value in build log", para que el token no se muestre.
- **NOMBRE_ZIP**, la cual tendrá como valor el nombre del fichero .zip que contendrá el código del repositorio.
- **RAMA_TRAVIS**, la cual tendrá como valor el nombre de la rama en la que se quiera realizar las releases.

### Paso 2: Creación de las variables de entorno en la web de Travis
Después de modificar el script correctamente, el siguiente paso será añadir todas las variables de entorno que hemos nombrado en él, en la web de Travis. Cada repositorio de cada módulo añadirá todas las variables de entorno con el valor que ellos prefieran, pudiendo así tener cada repositorio unos valores distintos. Esto es muy importante sobre todo para el token de GitHub que, como es lógico, cada repositorio debe tener el suyo propio, así como el nombre de usuario de GitHub y el email. 

Como resultado, nuestro apartado "Environment Variables" de nuestro repositorio en la web de Travis tendría que tener un parecido como el de la Imagen 15.

_Imagen 15 - "Environment Variables" modificadas en la web de Travis_    
![image](https://user-images.githubusercontent.com/34518143/50728820-2b0ebf80-1130-11e9-94eb-5b572f962a62.png)

---

## Uso del script para realizar "releases" automáticas
Una vez seguido los pasos anteriores, ya sea para una configuración única de nuestro repositorio o una configuración compartida con los demás módulos, deberíamos tener nuestro ".travis.yml" como el de la Imagen 16 o como el de la Imagen 17.

_Imagen 16 - Script para configuración única_    
![image](https://user-images.githubusercontent.com/34518143/50726966-9185e480-1114-11e9-9e78-d2f0be84cd75.png)

_Imagen 17 - Script para configuración compartida_    
![image](https://user-images.githubusercontent.com/34518143/50728785-cd7a7300-112f-11e9-9dad-be544a9ad098.png)

Con todo configurado correctamente, ahora se realizará una nueva "release" en GitHub cada vez que aceptemos un pull request a nuestra rama `master`, siempre y cuando definamos la variable "DEPLOY_TRAVIS" a 1. En el log de Travis CI de la build correspondiente al "merge" posterior al pull request, aparecerá un mensaje de que se ha realizado un deploy (ver Imagen 18), que en nuestro caso corresponde al de realizar la "release" en GitHub.

_Imagen 18 - Log de Travis CI indicando que se ha realizado un "deploy"_    
![image](https://user-images.githubusercontent.com/34518143/50727003-12dd7700-1115-11e9-836b-52bb92d3c35e.png)

Tras esto, en [el apartado "releases" de nuestro repositorio](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/releases) (al lado del apartado "commits"), deberá aparecer la "release" que acabamos de subir (ver Imagen 19), con el fichero .zip con el nombre elegido, y con la tag con el formato que hemos generado, el cual pasaremos a explicar en [el siguiente apartado](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-de-liberaciones-y-entregas#pol%C3%ADtica-de-nombrado-e-identificaci%C3%B3n-de-los-entregables).

_Imagen 19 - Release realizada en nuestro repositorio_    
![image](https://user-images.githubusercontent.com/34518143/50727024-47e9c980-1115-11e9-8605-8cc47af01515.png)

Cabe destacar que el mensaje que aparece después de la tag ("Merge pull request #65 from decide-ganimedes-autenticacion/develop"), aparece siempre si la "release" se realiza al aceptar un pull request, no así si la "release" se realiza después de un push, sin pasar por el pull request. Esto es así debido a que si el push lo hace GitHub (el caso del "merge" tras aceptar un pull request), siempre crea una tag con un mensaje, y dicho mensaje será el del "merge" en cuestión.

---

## Política de nombrado e identificación de los entregables
El versionado propuesto y utilizado por los distintos módulos de Decide-Ganímedes para nombrar a las "releases" creadas en GitHub vendría dado por "vA.B.CCC-YYYY", siguiendo el modelo de la "release" heredada del repositorio padre, "v1.0.0-2018", donde:

- **A** corresponderá al "milestone" al que pertenece la "release". De tal forma, tras la defensa del "milestone" 2, se realizó una "release" con versionado "v2.0.0-2019", y dicho número permaneció valiendo "2" hasta la versión que se tuvo que entregar en el "milestone" 3, que será la "v3.0.0-2019".
- **B**, en un principio, se pensó para ir incrementándolo por cada funcionalidad o Issue que completemos. Pero, tras un debate con un profesor, se llegó a la conclusión que sería ilógico respecto al primer número, ya que si antes del "milestone" 3 tenemos la versión "v2.4.120-2019" y tras el "milestone" 3 las próximas versiones son la "v3.0.0-2019" y la "v3.5.130-2019", por ejemplo, parecería que nos hemos saltado las versiones "v3.1", "v3.2", etc. Por tanto, se decidió dejarlo como "0".
- **CCC** corresponderá al "BUILD_NUMBER" de la build de Travis CI correspondiente a la "release" en cuestión.
- **YYYY** corresponderá al año en el que se hizo la "release".

Cabe destacar que, como se ha visto anteriormente, este versionado se genera automáticamente en el script de Travis CI, creando una tag de Git, la cual se asocia con la "release" correspondiente en esa build; siempre y cuando se acepte un pull requeste a la rama `master` de nuestro proyecto, y la variable de entorno de Travis "DEPLOY_TRAVIS" valga 1.

---

## Licencia de software del proyecto

La licencia de software de este proyecto es la "GNU Affero General Public License v3.0", la cual viene heredada del [repositorio del proyecto inicial](https://github.com/wadobo/decide), es decir, el creado por Wadobo. Actualmente, debido a nuestras limitaciones de estar en un marco educacional y no ser un proyecto real, nos es imposible obtener una licencia más restrictiva que la actual (la cual es una licencia "Copyleft"). Por tanto, como no sería necesario cambiar a una licencia menos restrictiva que la actual, el proyecto mantiene la licencia heredada del proyecto inicial de Wadobo. Se puede consultar la licencia en [el archivo "LICENSE"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/blob/master/LICENSE) del proyecto.

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-del-despliegue-con-Heroku)**