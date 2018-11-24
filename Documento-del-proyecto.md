# Documentación en común del grupo Ganímedes
Con el fin de lograr una mejor colaboración entre los distintos componentes del grupo de trabajo Ganímedes, se ha decidido que todos los integrantes seguirán una serie de indicaciones, aquí detalladas, a la hora de relacionarse con los miembros de otros sub-proyectos.
## Gestión del cambio, incidencias y depuración
Detallamos cómo deben de interactuar los varios colaboradores con este repositorio. Estas reglas se aplican exclusivamente al proyecto en cuestión, aunque se recomienda que los varios sub-proyectos se ajusten internamente lo máximo posible a las mismas, adecuándolas a las necesidades particulares de sus respectivos grupos de trabajo.
### Gestión del código fuente
* Un commit debe de contener tan solo cambios referentes a una única incidencia. Esto no quiere decir que solo pueda cambiarse una sola linea, ni nada por el estilo. Más bien, se tiene que intentar evitar abarcar más de una incidencia simultáneamente.
* Los mensajes de los commit deben de ser al mismo tiempo cortos y descriptivos. Se recomienda hacer uso de las [herramientas de referencias](https://help.github.com/articles/autolinked-references-and-urls/) que provee la plataforma Github.
* Los commits deben de realizarse siempre a una rama distinta a master. La configuración del repositorio es actualmente tal que intentar ir en contra de esto es sencillamente imposible, pero se menciona en caso de que diese lugar a confusión.
* Cuando se quieran incorporar cambios de otra rama a master, se debe de abrir un pull request. Una vez abierto, es necesario que los cambios pasen todos los tests dentro del proyecto y que alguien los revise manualmente. Si se encontrase algún problema con el código, se deben de solicitar las modificaciones necesarias al colaborador que intentó introducir los cambios.
### Gestión de la construcción e integración continua
Se usará un sistema de integración continua que construya el proyecto y ejecute los tests de todos los módulos cada vez que se realice un commit a la rama master de este repositorio. Tal y como se mencionaba en el anterior apartado, será necesario que el proyecto se construya correctamente y que todos estos tests pasen antes de poderse incorporar los cambios a la rama master.
### Gestión de incidencias

#### Etiquetas: prioridades y tipos
Se establecerán diferentes tipos de etiquetas con el objetivo de categorizar las incidencias y tener un acceso más rápido y ordenado a las mismas. 
Dependiendo del ámbito al que la etiqueta haga referencia, diferenciaremos dos clases:

* __Etiquetas de prioridad__ 
	 Designan la importancia o precedencia de una incidencia respecto a otra.
	 `prioridad:crítica` `prioridad:alta` `prioridad:media` `prioridad:baja` 

* __Etiquetas de tipología de incidencia__
	Clasifican la incidencia según el contenido principal de la misma.
	`bug` `ayuda` `mejora` `duplicado` `inválido` `wontfix` `pregunta`

Para la gestión de incidencias se usará la [herramienta de tracking](https://github.com/Eddydpyl/decide-ganimedes/issues) que provee la plataforma GitHub.

#### Estado
Durante el proyecto las incidencias evolucionarán a través de una serie de estados, que nos indicarán en la situación en la que estas se encuentran. Una incidencia podrá pasar de un estado a otro si cumple con los requisitos y sigue el presente modelo. Muchos de los estados poseen reglas de automatización en la plataforma, por lo que en contadas ocasiones no será necesario gestionar las incidencias manualmente. Independientemente de esto, es siempre recomendable comprobar el estado de las incidencias, y alterarlo si fuese necesario, manualmente.

A continuación, se muestran los estados en los que una incidencia puede encontrarse:

* _Nuevo_: Por defecto las incidencias recién creadas se añadirán a este estado.
* _Aceptado:_ En él se encuentran las incidencias en estado _'Nuevo'_ que tras una revisión han sido aprobadas, pero siguen estando pendiente de ser ejecutadas.
* _Comenzado_: Las incidencias sobre las que actualmente se está trabajando. También se encuentran en él aquellas incidencias cerradas que vuelvan a ser abiertas.
* _Arreglado_: Se encuentran las incidencias que recientemente acaban de ser terminadas y esperan la revisión para pasar al status de _'Verificado'_.
* _Verificado_: Estado al que pasan aquellas incidencias que han recibido una revisión satisfactoria *.
* _Cerrado_: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión.

\* Un miembro del equipo (diferente al creador de la incidencia) la revisa y decide si esta queda finalizada o vuelve a ser mandada a _'Comenzado'_.

Para la gestión del estado de las incidencias se usará la [herramienta de gestión de proyectos](https://github.com/Eddydpyl/decide-ganimedes/issues) que provee la plataforma GitHub.

#### Asignación
De forma general, cada incidencia será asignada al coordinador/es del subsistema/s al que esta haga referencia. En el caso de que el subsistema no esté gestionado por ningún grupo o la incidencia sea de carácter general, deberá de debatirse qué grupo asumirá la tarea.