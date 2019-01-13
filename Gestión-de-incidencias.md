## Incidencias internas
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
- **Cerrado**: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión. Para cerrar una incidencia, se recomienda que ésta sea referenciada en el pull request correspondiente (ver su [apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#pull-requests))

Para la gestión del estado de las incidencias se usará la [herramienta de gestión de proyectos](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/projects/1) que provee la plataforma GitHub.

### Asignación de un Milestone
Habrán cuatro "milestones" disponibles a lo largo del desarrollo del proyecto, cada uno con una fecha de finalización concreta, según el calendario oficial publicado en [la wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/index.php/Proyecto_-_18/19):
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

### Otras consideraciones
- Se pueden usar los comentarios de las incidencias para cualquier necesidad, ya sea contacto con los demás miembros asignados a la incidencia, tener un historial de avance de la incidencia, o comentar sobre los estados de la misma.
- El coordinador del módulo debe ser el encargado de revisar cada incidencia, la tenga asignada o no, para comprobar que se cumplen las normas, avisar al responsable en caso contrario, o cerrar la incidencia en caso de que se considere necesario.

---

## Incidencias externas
Para facilitar la creación de incidencias a usuarios ajenos a la asignatura, existen [una serie de "templates" explicados anteriormente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#formato) los cuales guiarían a dicho usuario respecto a la información que nuestro equipo necesita para realizar cualquier tipo de mejora, o arreglar cualquier bug indicado por la incidencia. Como este proyecto se iba a realizar en un ámbito educativo, no se ha creado un protocolo explícito para incidencias creadas desde usuarios ajenos a la asignatura, ni tampoco se han creado etiquetas que indiquen este hecho. A pesar de ello, la creación de una incidencia por un usuario externo no supondría ningún cambio sustancial en nuestra manera de proceder; es decir, a dicha incidencia se le asignaría un encargado de realizarla, el cual reportaría por los comentarios de la incidencia sus avances, para que el usuario externo pueda estar informado y opinar sobre las soluciones a realizar.

Respecto a coordinarse con el resto de módulos de Decide-Ganímedes, sí es necesario una serie de cambios en la gestión de incidencias. Primero, definamos las dos situaciones de flujo de comunicación que pueden darse en nuestro proyecto:
1. Que se cree una incidencia en [**el repositorio padre de Decide-Ganímedes**](https://github.com/decide-ganimedes/decide-ganimedes/issues), que implique a nuestro módulo de Autenticación.
2. Que se cree una incidencia en [**nuestro repositorio**](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues), que implique a otros módulos de Decide-Ganímedes.

Definamos los distintos cambios en los pasos a la hora de crear una incidencia, distinguiendo estos dos casos.
### Formato
Para estas dos situaciones, se han creado cuatro nuevos "templates", distinguiendo de si la incidencia es de la situación 1 ("replicada"), o de la situación 2 ("para replicar"). Por tanto, al pulsar en "New issue" habrá siete tipos distintos de "templates" disponibles ([los tres anteriores](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#formato) más cuatro nuevos) en [la vista correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new/choose). El formato de estos nuevos "templates" será el siguiente:
- **Título**: es común para todos los "templates", al igual que en los tres antiguos. Deberá ser lo más claro y conciso posible, con pocos caracteres, dejando la explicación de la incidencia para el resto de apartados.
#### [Incidencias de bug para replicar](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=bug%2C+para+replicar&template=informe-de-bug-para-replicar.md&title=)
- **Incidencia para replicar en el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de bug"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#incidencias-de-bug), ya que simplemente es una incidencia de bug que tiene que ser replicada al repositorio padre. 
#### [Incidencias de bug replicado](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=bug%2C+replicada&template=informe-de-bug-replicado.md&title=)
- **Incidencia replicada desde el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea, al que hay que referenciarle la incidencia en el repositorio padre.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de bug"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#incidencias-de-bug), ya que simplemente es una incidencia de bug proveniente desde el repositorio padre. 
#### [Incidencias de mejora para replicar](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora%2C+para+replicar&template=informe-de-mejora-para-replicar.md&title=)
- **Incidencia para replicar en el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de mejora"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#incidencias-de-mejora), ya que simplemente es una incidencia de mejora que tiene que ser replicada al repositorio padre.
#### [Incidencias de mejora replicada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora%2C+replicada&template=informe-de-mejora-replicada.md&title=)
- **Incidencia replicada desde el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea, al que hay que referenciarle la incidencia en el repositorio padre.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de mejora"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/_edit#incidencias-de-mejora), ya que simplemente es una incidencia de mejora proveniente desde el repositorio padre.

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
- **Cerrado**: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión. Para cerrar una incidencia, se recomienda que ésta sea referenciada en el pull request correspondiente (ver su [apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#pull-requests))

Para la gestión del estado de las incidencias se usará la [herramienta de gestión de proyectos](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/projects/1) que provee la plataforma GitHub.

### Asignación de un Milestone
Habrán cuatro "milestones" disponibles a lo largo del desarrollo del proyecto, cada uno con una fecha de finalización concreta, según el calendario oficial publicado en [la wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/index.php/Proyecto_-_18/19):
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


 (será nombrado en la descripción de la incidencia y se le asignará la incidencia a nuestro coordinador, davigldom), el coordinador será el encargado de replicar dicha incidencia al repositorio de Autenticación. Además, deberá añadir en la descripción de dicha incidencia replicada la siguiente frase en itálica: Incidencia replicada desde el repositorio principal de Decide-Ganímedes.
 (serán nombrados los distintos módulos que se implican en la descripción de la incidencia), el coordinador (davigldom) será el encargado de replicar dicha incidencia al repositorio padre de Decide-Ganímedes, añadiendo la siguiente frase en itálica en la incidencia replicada: Incidencia replicada desde el módulo de Autenticación. Además, en la incidencia en el repositorio de Autenticación, se comentará: Incidencia replicada al repositorio principal de Decide-Ganímedes, y asignada al coordinador/es de [añadir módulos implicados].

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**