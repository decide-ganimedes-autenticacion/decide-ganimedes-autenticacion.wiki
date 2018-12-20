# Documentación del equipo Decide Ganímedes Autentificación
Basada en la documentación común del grupo Ganímedes, para intentar homogeneizar en la medida de lo posible el Proyecto, con algunas adecuaciones.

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
