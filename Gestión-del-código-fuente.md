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


**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**