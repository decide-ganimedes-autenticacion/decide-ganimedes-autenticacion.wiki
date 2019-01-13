# ****22 DE NOVIEMBRE DE 2018****

## **REUNIÓN CON TODO EL GRUPO DECIDE GANÍMEDES**

**PUNTO 1**: Discusión sobre el esquema del proyecto que se va a realizar, llegando a la concluisión que será hacer una organización donde se incluirá decide-ganimedes y cada coordinador se hará cargo de su módulo.

**PUNTO 2**: Cada grupo deberá subir los issues correspondientes con que tarea van a realizar, además se llega a la conclusión que se deberá hacer un CCS común y una traducción a un segundo lenguaje.

**PUNTO 3**: Discusión sobre la estructura de los issues, commits y pull request.

**PUNTO 4**: Se elige al representante del grupo decide-ganimedes (Eduardo del Palacio Lirola)

## **TUTORÍA CON JOSÉ ÁNGEL GALINDO DUARTE**

**PUNTO 1**: La necesidad de Python3 en manage.py se plantea como incidencia. El tutor plantea la necesidad de propagación y por tanto que se decida en la organización como realizarse.

**PUNTO 2**: Posibilidad de usar Windows; el tuto lo afirma.

**PUNTO 3**: Preguntamos posibilidad de cambiar el puerto coincidente con Docker. Afinmación del profesor.
 
**PUNTO 4**: Se le pide información sobre el incremento funcional por persona. Nos remite a consulta con Benavides.

**PUNTO 5**: Le preguntamos sobre la manera de conectar el proceso de gestión del código con el proceso de gestión de incidencia. Con #.

# ****24 NOVIEMBRE DE 2018****

## **REUNIÓN DE COORDINADORES DECIDE-GANÍMEDES**

**PUNTO 1**: Se discute sobre el la falta de conocimiento de Django en 4 o 6 grupos. Se propuso mirar los apuntes de Acceso Inteligente a la Infomarción. 

**PUNTO 2**: Se proponen diferentes mejoras al proyecto y sus respectivos issues.

**PUNTO 3**: Se habló sobre la organización de los distintos forks de cada subsistema: se propuso que el propietario de cada uno fuera una organización, en vez del coordinador del subsistema -> la propuesta se rechazó.

**PUNTO 4**: Se propuso que se abriera la wiki a todo los miembros de decide-ganímedes. Aprobado

# **28 DE NOVIEMBRE DE 2018**
## **REUNION DE PLANIFICACIÓN DEL MILESTONE**

**PUNTO 1**: Se resumen las impresiones del primer Milestone de cada integrante.

**PUNTO 2**: Se realiza la repartición de tareas para el segundo Milestone.

**PUNTO 3**: Se habla con el integrante del equipo Javier Marín por la falta de interés en el primer Milestone, proponiéndole un acuerdo en el que deberá desplegar la aplicación Decide e incrementar una vista en una semana (**Fecha límite**: 5 de noviembre de 2018) para permanecer en el equipo. No se le asignará otra tarea hasta haber conseguido lo propuesto.

**Tarea para todos**:
Se debe revisar la wiki completa.
Se tramitarán las revisiones de incidencias corrigiendo a otro integrante del equipo.
**Carmen --> Javi --> Dani --> David --> Ruben --> Carmen**

**Investigación y aceptación de Issues comunes.**

**Internacionalización -->** Rubén

**Recuento de votos -->** Javi Rodríguez
 
**Anular voto -->** David
 
**Daniel Castilla:** CSS

**Tareas para Javi Marín**: Montar el entorno y sacar una vista antes del Miércoles 5 de Noviembre.

El detalle de los trabajos ejecutados d
**Calculamos que el reparto efectuado va a suponer aproximadamente 20 horas por persona. Se ha decidido no hacer diferencias entre las personas que optan a A o a B, ya que todos se muestran muy interesados en el aprendizaje.**

**También se ha contabilizado las horas dedicadas al Milestone 1, arrojando un total de 30 horas por persona (salvo Javier Marín), muy superior a lo estimado.**

[El detalle de los trabajos efectuados finalmente se ha trasladado a la sección de planificación.](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Planificaci%C3%B3n-del-proyecto#milestone-1)

# ****05 DICIEMBRE DE 2018****

## **REUNIÓN DE REVISIÓN**

**Revisión tareas con fecha límite Javi Marín**

Javi Marín, no se conecta ni envía mensaje alguno a la videoconferencia que tenemos constancia conoce por la hora de conexión al grupo de telegram.

Dado que durante el día ha estado preguntando en el grupo problemas relacionados con la práctica segunda, ni siquiera ha aceptado la invitación a la organización de github y no ha mostrado el resultado alguno, damos por imposible la incorporación al equipo en estas condiciones.

Se acuerda pedir tutoría con nuestro profesor de práctica para comunicárselo a la que se le invitará a acudir para que manifieste su punto de vista.

**Problema con pull request**

Se informa que nos han indicado que el pull request acumula commit hasta la última aprobación, en contra de lo que pensábamos, que era que acumulaba commit hasta su petición.

Rubén se encargará de solucionar el problema con el gitignore que se ha producido por este desconocimiento.

**Situación de los trabajos:**

Cada componente informa de la situación de los trabajos abordados, que se van desarrollando conforme a lo acordado, salvo que los issues iniciados en otros subsistemas no están muy definidos aun.

# ****06 DICIEMBRE DE 2018****

## **Comunicación Javi Marín**


Javi Marín comunica en el grupo de telegram que se encontraba fuera y no pudo asistir a la videoconferencia y que ha conseguido el despliegue de la aplicación.No habiendo realizado cambio alguno aunque dice seguir trabando.

Se le comunica la decisión adoptada en el día de ayer.

# ****10 DICIEMBRE DE 2018****

## **Trabajo automatización**

Asistentes: David, Rubén, Javi y Carmen

Se ha detectado que travís no estaba funcionando (estaba conectado al repositorio antiguo, no a la organización)
Se ha modificado y ya se encuentra activo.

Hemos acordado activarlo no solo para la rama master, como teníamos, sino para todas. Se busca sintaxis y se hace commit. 

Se he realizado pruebas con tradución, con la funcionalidad signup. 

Se acuerda proponerle al profesor de práctica, mantener unicamente la vista de nuevo-usuario, ya que utiliza formulario y completa más funcionalidades juntas.

Eso supondrá desechar los test y vistas ya realizadas de signup.

# ****12 DE DICIEMBRE DE 2018****

## **TUTORÍA**

Se comunica la situación en el equipo (Javi no ha asistido)
Se pregunta por la situación de código realizado pero que se va ha borrar para dejar otra funcionalidad. Nos comenta referenciemos el commit de borrado.

# ****15 DE DICIEMBRE DE 2018****

## **INCIDENCIA LOGIN: REUNIÓN DE URGENCIA**

Cabina y Otros subsistemas con problema en el login. Situación estaba solucionada pero al haberse realizado numerosos commit en la práctica de Heroku, estábamos intentando estudiar como eliminarlos. Ante la necesidad de los compañeros/as se decide subir.

En el grupo general, no quieren subida de Heroku actualmente, por lo que se elimina y se sube sin su configuración.

# ****18 DE DICIEMBRE DE 2018****

## **REUNIÓN DE GRUPO**

Dada la cercanía del M2, se prioriza poner nuevamente heroku automatizado, los texts y la resolución del bug

**Se han contabilizado las horas dedicadas, resultando un total de 28 horas por persona, excediendo nuevamente la previsión efectuada.**

**Se asignan todas las issues restantes que calculamos que puden necesitar 40 horas por persona. Parece excesivo, pero con la disponibilidad de tiempo en navidad, esperamos alcanzarlas.**

[El detalle de los trabajos efectuados finalmente se ha trasladado a la sección de planificación.](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Planificaci%C3%B3n-del-proyecto#milestone-2)

# ****20 DE DICIEMBRE DE 2018****

## **REPOSITORIO PADRE HA RECOGIDO CAMBIOS NO DESEADOS**

Cambios de distintos módulos que no han realizado pull request. El proyecto no funciona. Los tests tampoco se pasan.
Se ha trabajado conjuntamente con otros módulos pero no se localiza el problema.Se ha retrocedido en el repositorio de autenticación. Repositorio padre pendiente de consulta con tutor.

# ****21 DE DICIEMBRE DE 2018****

## **REVISIÓN M2**

Hay que mejorar lo siguiente:

*Automatizar más el script

*Comentar issues

*Realizar versiones


Del repositorio general: posibilidad de rama, realizar lo que hemos hecho para recuperar, lo que veamos

# ****25 DE DICIEMBRE DE 2018****

## **ELIMINACIÓN TRABAJO PREVIO**

Tal como comentamos en la tutoría del 12/12/18, se ha procedido al borrado del trabajo previo de signup. commit:

Commit [#bd48585](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/commit/bd4858524b13d36cbd26016d03e90f9f80e1a471)

Merge [#0306e91](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/commit/0306e9160781d37040903816aca6866c5338b2cf)

# ****28 DE DICIEMBRE DE 2018****

## **REUNIÓN GRUPO**

Se plantea las posibles soluciones al issue #35 que afecta a todo decide-ganímedes. Se sube una de ella y se comenta la situación para su replicado en el repositorio padre. 

Se realizan pruebas de automatización de las releases. Sin éxito la creación de etiquetas.

Se prepara la subida de heroku al repositorio padre.

Se convoca nueva reunión el 29 de 2018, para seguir trabajando en el tema release y actualizar la rama master para la subida de heroku.

# ****29 DE DICIEMBRE DE 2018****

## **REUNIÓN GRUPO**

Se realiza la automatización de creación de Releases. Todo el proceso queda explicado en la Issue #59.
Finalmente se ha decidido que la nomenclatura de las releases sea la siguiente: 
- vM.X.ZZZ-YYYY

Donde:
- M corresponderá al milestone actual. Por ejemplo, si nos encontramos en el Milstone 1 será "1".
- X se podrá ir agregando según estimemos por cada funcionalidad o Issue que completemos.
- Z se corresponderá al "BUILD_NUMBER" de travis, el cual se aumentará de manera automática.
- YYYY se corresponderá al año en el que se realiza la release.
- Tanto X como Y deberemos definirlos a mano en el script e incrementarlos cuando consideremos oportunos.

Quedamos a la espera del equipo de visualización, el cual debe actualizar la rama Master del padre con todos sus cambios, para integrarnos con el resto del módulo. Para ello se ha organizado otra reunión para el día 30 de Diciembre de 2018.

Con vistas a tener una release del milestone 2, se va a crear manualmente dicha release antes de la integración con los demás módulos de las nuevas funcionalidades. A partir de esta release, se comenzarán las nuevas release relacionadas con el Milestone 3.

# **** 02 DE ENERO DE 2018****

## **REUNIÓN GRUPO**

Se decide realizar traer cambios de padre en rama nueva.

# ****04 DE ENERO DE 2018****

Estando trabajando, los miembros del equipo David Iglesias y Javier Rodríguez, en la subida al repositorio padre de Decide-Ganímedes de la configuración de Heroku, se vio innecesario hacer cambios en nuestra rama master (lo cual hay que hacer mediante pull request) de ciertos archivos antes de hacer un pull request de diche rama a la rama master del repositorio padre, para que no hubiera conflictos (por ejemplo, que no se subieran nuestras templates de incidencias a dicho repositorio). Por tanto, tras investigar mejores soluciones, se llegó al acuerdo de crear una rama aparte, sincronizada con master y accesible mediante push (sin necesidad de pull requests), en la que se harían todos los cambios necesarios para realizar el pull request correspondiente al repositorio padre. El nombre de esta rama sería "masterPR".

# **** 8 DE ENERO DE 2018****
## **CONSULTA A TUTOR DE PRÁCTICAS**

Se consulta con nuestro tutor de prácticas, Manuel Reinas, el etiquetado de las releases que estamos realizando y el uso de la misma licencia heredada del proyecto.

# ****11 DE ENERO DE 2018****
## **REUNIÓN TODOS LOS MÓDULOS**

Se hace un breve resumen de situación y se asignan las pocas tareas pendientes que quedan.
Se decide poner fecha límite de subida al repositorio común, al sábado día 12.

# ****13 DE ENERO DE 2018****
## **REUNIÓN GRUPO**
**Se hace una reunión de cierre, donde revisamos la documentación a entregar y se contabilizan y valora por parte del equipo los tiempos dedicados.**

**Todos están de acuerdo en que los tiempos calculados y los efectuados por issue, han sido más adecuados esta vez, pero el grave problema que hubo en le M2 con el repositorio padre, que hubo que rehacer al completo así como la documentación final que ha sido más de la esperada, nos hace nuevamente sobrepasar las previsiones. 55 horas por personas en este periodo.**

[El detalle de los trabajos efectuados finalmente se ha trasladado a la sección de planificación.](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Planificaci%C3%B3n-del-proyecto#milestone-3)

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Utilidades)**