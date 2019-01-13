El primer paso para realizar cualquier mejora en nuestro proyecto, o informar de algún bug encontrado, será crear una nueva incidencia para ello, en [el apartado correspondiente de GitHub](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues). Si dicha incidencia abarca demasiado trabajo, se podrán crear nuevas incidencias que referencien a la incidencia “padre”, y a las que llamaremos tareas (se les asignará una etiqueta para diferenciarlas). Por tanto, tendremos tres tipos distintos de incidencias: bug, mejora y tarea. A continuación, pasaremos a explicar los pasos para crear cualquier tipo de incidencia.

### Formato
Para guiar en como debería ser el formato de cada tipo de incidencia, tanto para integrantes del equipo como de otros usuarios, además de para mantener un estilo uniforme en todas las incidencias; se ha creado una serie de "templates" para ellas, con los campos a rellenar en cada caso. Por tanto, al pulsar en "New issue" habrá que elegir entre los distintos "templates" disponibles en [una vista para ello](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new/choose). El formato, entonces, vendrá dado por el "template" elegido: 
- **Título**: es común para todos los "templates". Deberá ser lo más claro y conciso posible, con pocos caracteres, dejando la explicación de la incidencia para el resto de apartados.
#### [Incidencias de bug](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=bug&template=informe-de-bug.md&title=)
- **Descripción del error**: descripción clara y concisa sobre el error en cuestión.
- **Pasos para reproducir el error**: pasos claros de cómo conseguir reproducir el error.
- **Resultado obtenido**: capturas de pantallas o código de error obtenido al reproducir dichos pasos.
- **Salida esperada**: descripción clara y concisa sobre qué esperaba que ocurriese.
- **Sistema operativo**: sistema o sistemas operativos en los que se ha obtenido dicho error, remarcando si es en máquina virtual o no.
- **Versión del software**: versión del software utilizado para obtener dicho error.
- **Información adicional**: información adicional para ampliar el contexto del error.
#### [Incidencias de mejora](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora&template=informe-de-mejora.md&title=)
- **Estado actual de la funcionalidad y qué se va a mejorar**: descripción clara y concisa del estado actual de la funcionalidad que se quiere mejorar y qué exactamente es lo que va a mejorarse.
- **Cómo se quiere mejorar y el motivo**: descripción clara y concisa de cómo se quiere mejorar la funcionalidad y por qué.
- **Resultado esperado**: descripción clara y concisa del resultado esperado tras realizar la mejora.
- **Alternativas consideradas**: lista de las alternativas que se han considerado para realizar la mejora.
- **Información adicional**: información adicional sobre el contexto de la mejora o capturas de pantallas. 
#### [Incidencias de tarea](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora%2C+tarea&template=informe-de-tarea.md&title=)
- **Mejora a la que pertenece**: referencia a la incidencia de la mejora padre, a la cual pertenece esta tarea, y descripción breve de la misma.
- El resto de apartados son los mismos que en las "Incidencias de mejora", ya que no deja de ser una incidencia de una mejora perteneciente a una mejora más amplia.

### Asignación de responsables ("Assignees")
En el momento de creación de la incidencia, si se crea a partir de uno de los "templates" anteriores, serán asignados automáticamente todos los integrantes del equipo a dicha incidencia, para que todos tengan conocimiento de ésta. Posteriormente, se decidirá en una reunión o por el grupo de Telegram del equipo el reparto de tareas, dejando asignados únicamente a los responsables de dicha incidencia.

### Etiquetas ("Labels"): prioridades y tipos
Se establecerán diferentes tipos de etiquetas con el objetivo de categorizar las incidencias y tener un acceso más rápido y ordenado a las mismas. Dependiendo del ámbito al que la etiqueta haga referencia, diferenciaremos dos clases:
- **Etiquetas de prioridad**: Designan la importancia o precedencia de una incidencia respecto a otra:
  - `prioridad:crítica`: Debe solucionarse de inmediato.
  - `prioridad:alta`: Debe solucionarse cuanto antes.
  - `prioridad:media`: Debe solucionarse cuando sea posible.
  - `prioridad:baja`: Debe solucionarse en algún momento.

- **Etiquetas de tipología de incidencia**: Clasifican la incidencia según el contenido principal de la misma:
  - `bug`: Algo no funciona. Esta etiqueta se asignará automáticamente si se elige el "template" correspondiente a bug.
  - `ayuda`: Se necesita ayuda para solucionarse.
  - `mejora`: Nueva característica. Esta etiqueta se asignará automáticamente si se elige el "template" correspondiente a mejora.
  - `tarea`: Incidencia hija de una incidencia de mayor envergadura. Esta etiqueta se asignará automáticamente si se elige el "template" correspondiente a tarea.
  - `duplicado`: La incidencia ya existe.
  - `inválido`: Esto parece no tener sentido.
  - `wontfix`: No se resolverá, funciona como debería.
  - `pregunta`: Información necesaria.

### Asignación a un Proyecto (Projects): Estado
Durante el proyecto las incidencias evolucionarán a través de una serie de estados, que nos indicarán en la situación en la que estas se encuentran. Esto se asignará en el apartado de asignar proyecto en cada incidencia. Una incidencia podrá pasar de un estado a otro si cumple con los requisitos y sigue el presente modelo. Muchos de los estados poseen reglas de automatización en la plataforma, por lo que en contadas ocasiones no será necesario gestionar las incidencias manualmente. Independientemente de esto, es siempre recomendable comprobar el estado de las incidencias, y alterarlo si fuese necesario, manualmente.

A continuación, se muestran los estados en los que una incidencia puede encontrarse:
- **Nuevo**: Por defecto las incidencias recién creadas se añadirán a este estado.
- **Aceptado**: En él se encuentran las incidencias en estado *"Nuevo"* que tras una revisión han sido aprobadas, pero siguen estando pendiente de ser ejecutadas.
- **Comenzado**: Las incidencias sobre las que actualmente se está trabajando. También se encuentran en él aquellas incidencias cerradas que vuelvan a ser abiertas.
- **Arreglado**: Se encuentran las incidencias que recientemente acaban de ser terminadas y esperan la revisión para pasar al estado de **"Verificado"**.
- **Verificado**: Estado al que pasan aquellas incidencias que han recibido una revisión satisfactoria. Un miembro del equipo (diferente al creador de la incidencia) la revisa y decide si esta queda finalizada o vuelve a ser mandada a **"Comenzado"**.
- **Cerrado**: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión. Para cerrar una incidencia, se recomienda que ésta sea referenciada en el pull request correspondiente (ver su [apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Documento-del-proyecto#pull-request-en-correcci%C3%B3n))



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

#### Replicación de incidencias
Para coordinarse con el resto de módulos de Decide-Ganímedes se diferenciarán dos casos distintos, respecto a las incidencias:
1. Si se crea una incidencia en el repositorio padre de Decide-Ganímedes, que implique a nuestro módulo de Autenticación (será nombrado en la descripción de la incidencia y se le asignará la incidencia a nuestro coordinador, davigldom), el coordinador será el encargado de replicar dicha incidencia al repositorio de Autenticación. Además, deberá añadir en la descripción de dicha incidencia replicada la siguiente frase en itálica: Incidencia replicada desde el repositorio principal de Decide-Ganímedes.
2. Si se crea una incidencia en el repositorio de Autenticación, que implique a otros módulos del proyecto (serán nombrados los distintos módulos que se implican en la descripción de la incidencia), el coordinador (davigldom) será el encargado de replicar dicha incidencia al repositorio padre de Decide-Ganímedes, añadiendo la siguiente frase en itálica en la incidencia replicada: Incidencia replicada desde el módulo de Autenticación. Además, en la incidencia en el repositorio de Autenticación, se comentará: Incidencia replicada al repositorio principal de Decide-Ganímedes, y asignada al coordinador/es de [añadir módulos implicados].

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**