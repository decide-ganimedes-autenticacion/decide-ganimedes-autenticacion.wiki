## Incidencias internas
El primer paso para realizar cualquier mejora en nuestro proyecto, o informar de algún bug encontrado, será crear una nueva incidencia para ello, en [el apartado correspondiente de GitHub](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues). Si dicha incidencia abarca demasiado trabajo, se podrán crear nuevas incidencias que referencien a la incidencia “padre”, y a las que llamaremos tareas (se les asignará una etiqueta para diferenciarlas). Por tanto, tendremos tres tipos distintos de incidencias: bug, mejora y tarea. A continuación, pasaremos a explicar los pasos para crear cualquier tipo de incidencia.

### Formato
Para guiar en como debería ser el formato de cada tipo de incidencia, tanto para integrantes del equipo como de otros usuarios, además de para mantener un estilo uniforme en todas las incidencias; se ha creado una serie de "templates" para ellas, con los campos a rellenar en cada caso. Por tanto, al pulsar en "New issue" habrá que elegir entre los distintos "templates" disponibles en [una vista para ello](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new/choose). El formato, entonces, vendrá dado por el "template" elegido (pueden consultarse ejemplos en [el apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias#ejemplos-de-incidencias-en-nuestro-proyecto)): 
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

Puede consultar todos las etiquetas de nuestro proyecto en [el siguiente enlace](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/labels).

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

### Ejemplos de incidencias en nuestro proyecto
A continuación, se mostrarán algunos ejemplos con incidencias creadas por el equipo en nuestro proyecto, habiéndose seguido todos los pasos anteriores para su creación.
- **Incidencia de bug**: Un ejemplo de este tipo de incidencia sería la de ["Votación no funciona al autenticarse con redes sociales"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/78).
- **Incidencia de mejora**: Un ejemplo de este tipo de incidencia sería la de ["Registro e iniciar sesión con redes sociales"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/71).
- **Incidencia de tarea**: Un ejemplo de este tipo de incidencia sería la de ["Tests de nuevas funcionalidades"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/36).

### Otras consideraciones
- Cuando una incidencia está relacionada con un commit, por ejemplo, que el bug de dicha incidencia está causado por tal commit, se debe referenciar el commit en cuestión dentro de la incidencia, mediante su código SHA. En el caso de ser en una incidencia de bug, se referenciará en el apartado "Descripción del error", y en el caso de incidencia de mejora o tarea, en el apartado "Estado actual de la funcionalidad y qué se va a mejorar". Un ejemplo de este caso en nuestro proyecto puede ser la incidencia ["Unificación de diseño y navegabilidad en la aplicación"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/82).
- Cuando un commit está relacionado con una incidencia, es decir, el commit soluciona o añade algo de lo que se especificaba en dicha incidencia, se debe referenciar la incidencia en la descripción del commit. Para más información, consulte [el apartado "Commits" de la Gestión del código fuente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#commits), donde podrá consultar ejemplos. 
- Se pueden usar los comentarios de las incidencias para cualquier necesidad,ya sea contacto con los demás miembros asignados a la incidencia, tener un historial de avance de la incidencia, o comentar sobre los estados de la misma. Este mecanismo se ha usado en la mayoría de incidencias del proyecto, aunque un ejemplo muy claro podría ser la incidencia de ["Automatización de Release con Travis"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/59).
- El coordinador del módulo debe ser el encargado de revisar cada incidencia, la tenga asignada o no, para comprobar que se cumplen las normas, avisar al responsable en caso contrario, o cerrar la incidencia en caso de que se considere necesario. Un ejemplo de esto último podría ser la incidencia de ["Censo con Filtrado"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/7).

---

## Incidencias externas
Para facilitar la creación de incidencias a usuarios ajenos a la asignatura, existen [una serie de "templates" explicados anteriormente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#formato) los cuales guiarían a dicho usuario respecto a la información que nuestro equipo necesita para realizar cualquier tipo de mejora, o arreglar cualquier bug indicado por la incidencia. Como este proyecto se iba a realizar en un ámbito educativo, no se ha creado un protocolo explícito para incidencias creadas desde usuarios ajenos a la asignatura, ni tampoco se han creado etiquetas que indiquen este hecho. A pesar de ello, la creación de una incidencia por un usuario externo no supondría ningún cambio sustancial en nuestra manera de proceder; es decir, a dicha incidencia se le asignaría un encargado de realizarla, el cual reportaría por los comentarios de la incidencia sus avances, para que el usuario externo pueda estar informado y opinar sobre las soluciones a realizar.

Respecto a coordinarse con el resto de módulos de Decide-Ganímedes, sí es necesario una serie de cambios en la gestión de incidencias. Primero, definamos las dos situaciones de flujo de comunicación que pueden darse en nuestro proyecto:
1. Que se cree una incidencia en [**el repositorio padre de Decide-Ganímedes**](https://github.com/decide-ganimedes/decide-ganimedes/issues), que implique a nuestro módulo de Autenticación.
2. Que se cree una incidencia en [**nuestro repositorio**](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues), que implique a otros módulos de Decide-Ganímedes.

Definamos los distintos cambios en los pasos a la hora de crear una incidencia, distinguiendo estos dos casos.
### Formato
Para estas dos situaciones, se han creado cuatro nuevos "templates", distinguiendo de si la incidencia es de la situación 1 ("replicada"), o de la situación 2 ("para replicar"). Por tanto, al pulsar en "New issue" habrá siete tipos distintos de "templates" disponibles ([los tres anteriores](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#formato) más cuatro nuevos) en [la vista correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new/choose). El formato de estos nuevos "templates" será el siguiente (pueden consultarse ejemplos en [el apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias#ejemplos-de-incidencias-en-nuestro-proyecto-1)):
- **Título**: es común para todos los "templates", al igual que en los tres antiguos. Deberá ser lo más claro y conciso posible, con pocos caracteres, dejando la explicación de la incidencia para el resto de apartados.
#### [Incidencias de bug para replicar](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=bug%2C+para+replicar&template=informe-de-bug-para-replicar.md&title=)
- **Incidencia para replicar en el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de bug"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#incidencias-de-bug), ya que simplemente es una incidencia de bug que tiene que ser replicada al repositorio padre. 
#### [Incidencias de bug replicado](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=bug%2C+replicada&template=informe-de-bug-replicado.md&title=)
- **Incidencia replicada desde el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea, al que hay que referenciarle la incidencia en el repositorio padre.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de bug"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#incidencias-de-bug), ya que simplemente es una incidencia de bug proveniente desde el repositorio padre. 
#### [Incidencias de mejora para replicar](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora%2C+para+replicar&template=informe-de-mejora-para-replicar.md&title=)
- **Incidencia para replicar en el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de mejora"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#incidencias-de-mejora), ya que simplemente es una incidencia de mejora que tiene que ser replicada al repositorio padre.
#### [Incidencias de mejora replicada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/new?assignees=javirogo%2C+Rubentoro%2C+davigldom%2C+mrchavea%2C+carmenJaraAlvarez&labels=mejora%2C+replicada&template=informe-de-mejora-replicada.md&title=)
- **Incidencia replicada desde el repositorio padre de Decide-Ganímedes**: comentario al inicio de la incidencia para remarcar la situación en la que se crea, al que hay que referenciarle la incidencia en el repositorio padre.
- **Módulos implicados**: lista de los módulos implicados en esta incidencia
- El resto de apartados son los mismos que en las ["Incidencias de mejora"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#incidencias-de-mejora), ya que simplemente es una incidencia de mejora proveniente desde el repositorio padre.

Cabe destacar que, si la incidencia es "para replicar", el coordinador de nuestro módulo será el encargado de copiar el contenido de la misma y pegarlo en una nueva incidencia en [el repositorio padre de Decide-Ganímedes](https://github.com/decide-ganimedes/decide-ganimedes/issues). En este caso, el comentario del principio ("Incidencia para replicar en el repositorio padre de Decide-Ganímedes") se cambiará a "Incidencia replicada desde el módulo de Autenticación", y se le referenciará la incidencia en nuestro repositorio. Además, en la incidencia en nuestro repositorio se comentará lo siguiente: "Incidencia replicada al repositorio principal de Decide-Ganímedes(URL de la incidencia), y asignada al coordinador/es de [añadir módulos implicados]". Un ejemplo de esto último, podría ser [el siguiente comentario](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/82#issuecomment-452034160).

### Asignación de responsables ("Assignees")
Al igual que en las [incidencias internas](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#asignaci%C3%B3n-de-responsables-assignees), en el momento de la creación se asignan a todos los integrantes del equipo, teniendo que elegir a posteriori quienes serán los encargados de dicha incidencia, y desasignando al resto.

En el caso de que la incidencia tenga que ser replicada en el repositorio padre de Decide-Ganímedes, se asignará dicha incidencia a los coordinadores de los módulos implicados en ella.

### Etiquetas ("Labels")
Para estos nuevos tipos de incidencia, se han creado dos nuevas etiquetas de tipología:
- `para replicar`: Incidencia que tiene que ser replicada en el repositorio padre. Esta etiqueta se asignará automáticamente si se elige el "template" correspondiente a bug para replicar, o mejora para replicar.
- `replicado`: Incidencia replicada desde el repositorio padre. Esta etiqueta se asignará automáticamente si se elige el "template" correspondiente a bug replicado, o mejora replicada.

El resto de etiquetas serán las mismas que para [las incidencias internas](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#etiquetas-labels-prioridades-y-tipos).

### Asignación a un Proyecto (Projects): Estado
Los estados asociados al Proyecto de la incidencia serán los mismos que para [las incidencias internas](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#asignaci%C3%B3n-a-un-proyecto-projects-estado). 

En el caso de que la incidencia sea para replicar en el repositorio padre de Decide-Ganímedes, tendrá que ser aceptada por cualquiera de los otros coordinadores. En este caso, una vez que la incidencia se cierre en el repositorio padre, el coordinador de nuestro módulo comentará en nuestra incidencia los resultados de la misma (replicando algún comentario desde arriba, si es necesario), y procederá a cerrar la incidencia en nuestro repositorio. Un ejemplo de esto puede ser [el siguiente comentario](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/63#issuecomment-451769896).

En el caso de que la incidencia sea replicada desde el repositorio padre, una vez que se termine desde nuestro módulo nuestra implicación en dicha incidencia, podrá ser cerrada en nuestro repositorio por cualquier miembro del equipo. Si la incidencia tenía como único responsable a nuestro módulo, nuestro coordinador procederá a comentar en la incidencia en el repositorio del padre los resultados de la misma (replicando algún comentario, si es necesario), y la cerrará. En caso de que estén implicados más módulos, nuestro coordinador comentará en la incidencia del padre los resultados de nuestro módulo, y será el coordinador del último módulo en implementar su solución el encargado de cerrarla. Un ejemplo de todo esto puede ser la incidencia en el padre ["Recuento de votos"](https://github.com/decide-ganimedes/decide-ganimedes/issues/36).

### Asignación de un Milestone
La asignación del "Milestone" será exactamente igual que para [las incidencias internas](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#asignaci%C3%B3n-de-un-milestone).

### Ejemplos de incidencias en nuestro proyecto
A continuación, se mostrarán ejemplos de estos cuatro nuevos tipos de incidencias, creadas para la comunicación con otros módulos:
- **Incidencia de bug para replicar**: Un ejemplo de este tipo de incidencia sería la de ["Votación no funciona"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/62), cuya incidencia ya replicada en el repositorio padre sería la siguiente: ["Votación no funciona"](https://github.com/decide-ganimedes/decide-ganimedes/issues/51).
- **Incidencia de bug replicada**: Un ejemplo de este tipo de incidencia sería la de ["Recuento de votos"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/35), cuya incidencia origen en el repositorio padre sería la siguiente: ["Recuento de votos"](https://github.com/decide-ganimedes/decide-ganimedes/issues/36).
- **Incidencia de mejora para replicar**: Un ejemplo de este tipo de incidencia sería la de ["Nueva forma de autenticarse"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/81), cuya incidencia ya replicada en el repositorio padre sería la siguiente: ["Nueva forma de autenticarse"](https://github.com/decide-ganimedes/decide-ganimedes/issues/62).
- **Incidencia de mejora replicada**: Un ejemplo de este tipo de incidencia sería la de ["Obtener datos de Usuario"](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/32), cuya incidencia origen en el repositorio padre sería la siguiente: ["Obtener datos de Usuario"](https://github.com/decide-ganimedes/decide-ganimedes/issues/30).

### Otras consideraciones
Además de las consideraciones de [las incidencias internas](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias/#otras-consideraciones) podríamos considerar:
- Cualquier comentario importante podrá ser replicado en cualquier dirección, es decir, tanto desde el repositorio padre al nuestro, como del nuestro al padre. Siempre que se referencie un comentario, se debe añadir el mensaje de "Comentario replicado desde...", con el link al comentario correspondiente. El coordinador será el encargado de esta tarea. Un ejemplo de esto puede ser [el siguiente comentario en nuestro repositorio](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/32#issuecomment-450506152), o [el siguiente comentario en el repositorio padre](https://github.com/decide-ganimedes/decide-ganimedes/issues/62#issuecomment-452261731).

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-depuraci%C3%B3n)**