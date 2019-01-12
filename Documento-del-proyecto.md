# Documentación del equipo Decide Ganímedes Autentificación
Basada en la documentación común del grupo Ganímedes, para intentar homogeneizar en la medida de lo posible el Proyecto, con algunas adecuaciones.
## DESCRIPCCIÓN DEL SISTEMA
El sistema se trata de un plataforma de votación realizada en Django  2.0 y Python 3. 
Se ha comenzado desde un proyecto en Django alojado en GitHub ya empezado al que se le ha ido implementando diferentes funcionalidades y corrigiendo todos los bugs que se han reportado como incidencias. El resultado ha sido una plataforma dividida en dos roles Administrador y usuario.

Para comenzar, en cuanto entramos en la web, lo primero que nos encontramos es una página de inicio. 

Página de inicio: La página de inicio cuenta con un enlace al formulario de registro de usuario, al inicio de sesión como usuario y a iniciar sesión mediante redes sociales.
Pagina de inicio: 

![image](https://user-images.githubusercontent.com/28593750/51073670-ef667f00-1674-11e9-9f50-97cdf49d4ca2.png)

Formulario de registro de usuario:

![image](https://user-images.githubusercontent.com/28593750/51074397-f7c3b780-167e-11e9-96a6-5049f7161111.png)
![image](https://user-images.githubusercontent.com/28593750/51074402-07db9700-167f-11e9-99b1-1fa4f46fb63f.png)

Inicio de sesión:

![image](https://user-images.githubusercontent.com/28593750/51074410-22157500-167f-11e9-9bad-9fa5677bfe2f.png)

Para el inicio de sesión como administrador se accede mediante la url  /admin.
![image](https://user-images.githubusercontent.com/28593750/51073662-d78efb00-1674-11e9-9de5-a8ac25a9ed96.png)

 Si iniciamos sesión como administrador contaremos con un panel mediante el cual puede controlar toda la aplicación en cuanto al registro y edición de usuarios y la creación de votaciones, censos, etc. Asi como la iniciación y el cierre de estas.
![image](https://user-images.githubusercontent.com/28593750/51073765-2be6aa80-1676-11e9-98f5-a075868fcbc4.png)
![image](https://user-images.githubusercontent.com/28593750/51073774-3e60e400-1676-11e9-8ee1-9f9b05cc1296.png)

Para iniciar una votación será necesario crear un censo, unas preguntas con opciones, añadir las url en "Auths" y finamente comenzar la votación´
1: Crear censo: Se añadirá el id del votante a la votación.
![image](https://user-images.githubusercontent.com/28593750/51073956-62bdc000-1678-11e9-8442-84ae3ffe824e.png)
2: Crear la votación:
![image](https://user-images.githubusercontent.com/28593750/51074005-69990280-1679-11e9-9c44-fc23dc755e4d.png)

3.Añadir las url en Auths:
![image](https://user-images.githubusercontent.com/28593750/51073943-2ab67d00-1678-11e9-8446-79230abbc6cb.png)
4. Añadir las preguntas a la votación:
![image](https://user-images.githubusercontent.com/28593750/51073985-132bc400-1679-11e9-865a-8c65d6785d6c.png)
![image](https://user-images.githubusercontent.com/28593750/51073990-2dfe3880-1679-11e9-970c-4ffc1ace3920.png)
5. Se comenzará la votación:
![image](https://user-images.githubusercontent.com/28593750/51074287-ba125f00-167d-11e9-84a8-4a0a57f0f9b2.png)

**Ahora comienza la funcionalidad del Usuario:**
Una vez registrados, iniciaremos sesión, bien desde inicio de sesión o desde las redes sociales.
Si hemos sido añadido al censo de una de las votaciones abiertas, en el apartado de "Votaciones abiertas" podremos ver a las votaciones a las cuales podremos acceder a votar.

![image](https://user-images.githubusercontent.com/28593750/51074503-3ad25a80-1680-11e9-9d8b-2e7b3e2a5156.png)

Para acceder a votar solo tendremos que hacer click en "Acceder a cabina" y nos saldrán las preguntas añadidas por el administrador a esa votación.
![image](https://user-images.githubusercontent.com/28593750/51074524-779e5180-1680-11e9-8640-43b0c39b7dec.png).

Una vez que se quiera cerrar la votación, el administrador desde su panel de votación la finalizará.
![image](https://user-images.githubusercontent.com/28593750/51074644-c13b6c00-1681-11e9-889f-8865ad0796aa.png)

Entonces el usuario podrá ver desde en enlace de "Votaciones cerradas" de la página de inicio las votaciones que ya han sido cerradas.
![image](https://user-images.githubusercontent.com/28593750/51074716-871e9a00-1682-11e9-90eb-49735d527c74.png)

Una vez que esté cerrada la votación, el administrador podrá hacer el cómputo de las respuestas en el panes de votaciones.

![image](https://user-images.githubusercontent.com/28593750/51074760-23e13780-1683-11e9-97a8-d6762f1c116c.png)


 


 Los datos se encuentran el una base de datos creada en PostgreSQL. 

## Gestión del cambio, incidencias y depuración
Detallamos cómo deben de interactuar los varios colaboradores con este repositorio. 

### Proceso de gestión de incidencias
El primer paso para realizar cualquier cambio o mejora en el proyecto, o informar de algún bug encontrado, será crear una nueva incidencia para ello. Si dicha incidencia abarca demasiado trabajo, se podrán crear nuevas incidencias que referencien a la incidencia “padre”, y a las que llamaremos tareas (se les asignará una etiqueta para diferenciarlas).

#### Replicación de incidencias
Para coordinarse con el resto de módulos de Decide-Ganímedes se diferenciarán dos casos distintos, respecto a las incidencias:
1. Si se crea una incidencia en el repositorio padre de Decide-Ganímedes, que implique a nuestro módulo de Autenticación (será nombrado en la descripción de la incidencia y se le asignará la incidencia a nuestro coordinador, davigldom), el coordinador será el encargado de replicar dicha incidencia al repositorio de Autenticación. Además, deberá añadir en la descripción de dicha incidencia replicada la siguiente frase en itálica: Incidencia replicada desde el repositorio principal de Decide-Ganímedes.
2. Si se crea una incidencia en el repositorio de Autenticación, que implique a otros módulos del proyecto (serán nombrados los distintos módulos que se implican en la descripción de la incidencia), el coordinador (davigldom) será el encargado de replicar dicha incidencia al repositorio padre de Decide-Ganímedes, añadiendo la siguiente frase en itálica en la incidencia replicada: Incidencia replicada desde el módulo de Autenticación. Además, en la incidencia en el repositorio de Autenticación, se comentará: Incidencia replicada al repositorio principal de Decide-Ganímedes, y asignada al coordinador/es de [añadir módulos implicados].

#### Formato
El formato de las incidencias que se creen en el repositorio, diferenciando según sean cambios/mejoras, tareas o bug, será el siguiente:
* Título: deberá ser lo más claro y conciso posible, con pocos caracteres, dejando la explicación de la incidencia para la descripción.
* Descripción (CORREGIR)
  * Para cambios/mejoras:
    * Describir qué es lo que se tiene actualmente y se quiere cambiar/mejorar
    * Describir cómo se quiere cambiar/mejorar y cuál es el motivo
    * Describir cuál es el resultado que se espera después de cambiarlo/mejorarlo
  * Para tareas:
    * Referenciar a la tarea padre
    * Describir qué y cómo se quiere cambiar/mejorar
    * Describir cuál es el resultado que se espera después de esta tarea y qué faltaría por hacer para completar la incidencia padre
  * Para bugs:
    * Información sobre el/los sistema/s operativo/s en los que se conoce que se da el bug (incluyendo si es en máquina virtual o no)
    * Información sobre las versiones de los distintos softwares que implican el bug (en nuestro caso, será sobre todo la versión de Python, de Visual Code y de Django o Docker)
    * Describir los pasos para replicar el bug
    * Describir qué es lo que se esperaba
    * Incluir el código de error o el resultado que se ha obtenido (en formato de código)
    * Opcional: Información adicional, como una descripción más exhaustiva del error

#### Asignación de responsables
En el momento de creación de la incidencia, será asignada a todos los integrantes del equipo, para que todos tengan conocimiento de ella. Posteriormente, se decidirá en una reunión o por el grupo de Telegram del equipo el reparto de tareas, dejando asignados únicamente a los responsables de dicha incidencia.

#### Etiquetas: prioridades y tipos
Se establecerán diferentes tipos de etiquetas con el objetivo de categorizar las incidencias y tener un acceso más rápido y ordenado a las mismas. 
Dependiendo del ámbito al que la etiqueta haga referencia, diferenciaremos dos clases:

* __Etiquetas de prioridad__: Designan la importancia o precedencia de una incidencia respecto a otra:
  * `prioridad:crítica`: Debe solucionarse de inmediato
  * `prioridad:alta`: Debe solucionarse cuanto antes
  * `prioridad:media`: Debe solucionarse cuando sea posible
  * `prioridad:baja`: Debe solucionarse en algún momento

* __Etiquetas de tipología de incidencia__: Clasifican la incidencia según el contenido principal de la misma:
  * `bug`: Algo no funciona
  * `ayuda`: Se necesita ayuda para solucionarse
  * `mejora`: Nueva característica
  * `cambio`: Solicitud de cambio
  * `tarea`: Incidencia hija de una incidencia de mayor envergadura
  * `duplicado`: La incidencia ya existe
  * `inválido`: Esto parece no tener sentido
  * `wontfix`: No se resolverá, funciona como debería
  * `pregunta`: Información necesaria
  * `documentacion`: Implica la realización de documentos
  * `código`: Implica la realización de código
  * `investigacion`: Implica la realización de investigación

Para la gestión de incidencias se usará la [herramienta de tracking](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues) que provee la plataforma GitHub.

#### Asignación a un Proyecto: Estado
Durante el proyecto las incidencias evolucionarán a través de una serie de estados, que nos indicarán en la situación en la que estas se encuentran. Esto se asignará en el apartado de asignar proyecto en cada incidencia. Una incidencia podrá pasar de un estado a otro si cumple con los requisitos y sigue el presente modelo. Muchos de los estados poseen reglas de automatización en la plataforma, por lo que en contadas ocasiones no será necesario gestionar las incidencias manualmente. Independientemente de esto, es siempre recomendable comprobar el estado de las incidencias, y alterarlo si fuese necesario, manualmente.

A continuación, se muestran los estados en los que una incidencia puede encontrarse:

* _Nuevo_: Por defecto las incidencias recién creadas se añadirán a este estado.
* _Aceptado_: En él se encuentran las incidencias en estado _'Nuevo'_ que tras una revisión han sido aprobadas, pero siguen estando pendiente de ser ejecutadas.
* _Comenzado_: Las incidencias sobre las que actualmente se está trabajando. También se encuentran en él aquellas incidencias cerradas que vuelvan a ser abiertas.
* _Arreglado_: Se encuentran las incidencias que recientemente acaban de ser terminadas y esperan la revisión para pasar al status de _'Verificado'_.
* _Verificado_: Estado al que pasan aquellas incidencias que han recibido una revisión satisfactoria *.
* _Cerrado_: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión. Para cerrar una incidencia, se recomienda que ésta sea referenciada en el pull request correspondiente (ver su [apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Documento-del-proyecto#pull-request-en-correcci%C3%B3n))

\* Un miembro del equipo (diferente al creador de la incidencia) la revisa y decide si esta queda finalizada o vuelve a ser mandada a _'Comenzado'_.

Para la gestión del estado de las incidencias se usará la [herramienta de gestión de proyectos](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/projects/1) que provee la plataforma GitHub.

#### Asignación de un milestone
Habrán cuatro milestones disponibles a lo largo del desarrollo del proyecto, cada uno con una fecha de finalización concreta:
* Milestone 1 – Sistema funcionando con incremento: 27 de noviembre de 2018
* Milestone 2 – Taller de automatización: 18 y 21 de diciembre de 2018
* Milestone 3 – Entrega y defensa de proyectos: 15 y 18 de enero de 2019
* Mileston 4 – Mejoras: 31 de enero de 2019

#### Otras consideraciones
* Se pueden usar los comentarios de las incidencias para cualquier necesidad, ya sea contacto con los demás miembros asignados a la incidencia, tener un historial de avance de la incidencia, o comentar sobre los estados de la misma.
* El coordinador del módulo debe ser el encargado de revisar cada incidencia, la tenga asignada o no, para comprobar que se cumplen las normas, avisar al responsable en caso contrario, o cerrar la incidencia en caso de que se considere necesario.

### Gestión del código fuente
#### Ramas y flujo de trabajo
La organización de las distintas ramas está basada en Git Flow, pero adecuada a nuestro proyecto de menor envergadura, por lo que tiene menos tipos de ramas. En resumen, habrá tres tipos de ramas distintas:
1. Master: será la rama principal del repositorio, en la cual solo puede haber una versión totalmente funcional y estable del proyecto. A esta rama solo se podrá acceder mediante un pull request desde la rama Develop. Desde esta rama, se creará un pull request a la rama Master del repositorio padre de Decide-Ganímedes, cuando sea necesario coordinarse con los demás módulos, y para la entrega final.
2. Develop: será una rama única en la que se encuentre una versión del proyecto que está sufriendo distintos cambios. Una vez que se tenga una modificación funcional del proyecto, totalmente probada y en funcionamiento, se realizará un pull request a la rama Master.
3. Ramas de tareas: se deberá crear una rama para cada incidencia de tipo tarea. El nombre de dicha rama, será el nombre de la tarea acortado. Una vez se implemente la funcionalidad indicada en la tarea, se hará un merge a la rama Develop.

#### Commits
* Un commit debe contener tan solo cambios referentes a una única incidencia. Esto no quiere decir que solo pueda cambiarse una sola línea, ni nada por el estilo. Más bien, se tiene que intentar evitar abarcar más de una incidencia simultáneamente.
* Los mensajes de los commit deben de ser al mismo tiempo cortos y descriptivos, a menos que el commit sea el que vaya a cerrar una incidencia. Entonces el commit debe contener, aparte del título descriptivo, una descripción de lo que se ha realizado y hacer referencia a la incidencia de la siguiente manera:
  * Para hacer mención a una incidencia: ref #NúmeroDeIncidencia
  * Para indicar cierre de forma general: Closed #NúmeroDeIncidencia
  * Para indicar cierre por que ha sido arreglado un bug: Fixed #NúmeroDeIncidencia
  * Para indicar cierre por que ha sido resuelto un cambio: Resolved #NúmeroDeIncidencia
* Los commits deben de realizarse siempre de la rama de tarea a la de Develop. 

Se recomienda hacer uso de las [herramientas de referencias](https://help.github.com/articles/autolinked-references-and-urls/) que provee la plataforma Github para referenciar la incidencia que se ha completado con el commit.

#### Pull request (En corrección)
Cuando se quieran incorporar cambios de la rama Develop a la rama Master, se debe de crear un pull request. Una vez abierto, es necesario que, al menos, dos integrantes del grupo (sin contar a la persona que ha hecho el pull request, es decir, mayoría absoluta) lo revisen manualmente y lo acepten. La única persona que puede descartar un pull request es el coordinador (davigldom). Estas dos últimas reglas están incluidas en una "Branch protection rule" de la rama master. Si se encontrase algún problema con el código, se deben de solicitar las modificaciones necesarias al colaborador que intentó introducir los cambios.

El formato del pull request debe ser el siguiente deberá ser el mismo mensaje que el commit realizado desde la rama de la tarea correspondiente (ver [apartado anterior](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Documento-del-proyecto#commits)).

### Gestión de la construcción e integración continua
Se usará un sistema de integración continua que construya el proyecto y ejecute los tests de todos los módulos cada vez que se realice un commit a la rama master de este repositorio. Tal y como se mencionaba en el anterior apartado, será necesario que el proyecto se construya correctamente y que todos estos tests pasen antes de poderse incorporar los cambios a la rama master.

### Gestión del equipo (En desarrollo)

### Ejercicio de propuesta de cambio (En desarrollo también, así que imagina lo que va a ocupar cuando acabe)

Para la realización de este ejercicio se parte de un entorno de desarrollo preparado para trabajar tal y como se expone en el apartado [Entorno de desarrollo](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Documento-del-proyecto#entorno-de-desarrollo)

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


