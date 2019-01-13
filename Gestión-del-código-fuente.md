### Ramas y flujo de trabajo
La organización de las distintas ramas está basada en Git Flow, pero adecuada a nuestro proyecto de menor envergadura, por lo que tiene menos tipos de ramas. En resumen, habrá cinco tipos de ramas distintas:
- `master`: será la rama principal del repositorio, en la cual solo puede haber una versión totalmente funcional y estable del proyecto. A esta rama solo se podrá acceder mediante un pull request desde la rama Develop. Puedes consultar dicha rama [en este enlace](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion). 
- `develop`: será una rama única en la que se encuentre una versión del proyecto que está sufriendo distintos cambios. Una vez que se tenga una modificación funcional del proyecto, totalmente probada y en funcionamiento, se realizará un pull request a la rama Master. Puedes consultar dicha rama [en este enlace](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/tree/develop).
- `integracionGanimedes`: será una rama creada para integrar los cambios provenientes del repositorio padre de Decide-Ganímedes. Una vez se integren los cambios, arreglando los conflictos pertinentes, se hará un merge a la rama Develop. Puedes consultar dicha rama [en este enlace](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/tree/integracionGanimedes).
- `masterPR`: será una rama que tenga los últimos cambios de nuestra rama `master`, con las modificaciones pertinentes para que no surjan conflictos con la configuración del repositorio padre de Decide-Ganímedes. Desde esta rama, se creará un pull request a la rama `master` del repositorio padre, cuando sea necesario integrar los cambios con los del resto de módulos. Puedes consultar dicha rama [en este enlace](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/tree/masterPR).
- Ramas de tareas: se deberá crear una rama para cada incidencia de tipo tarea. El nombre de dicha rama, será el nombre de la tarea acortado. Una vez se implemente la funcionalidad indicada en la tarea, se hará un merge a la rama Develop. Un ejemplo de una rama de este tipo puede ser [la siguiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/tree/login).

Por tanto, nuestro repositorio se utilizará de la siguiente forma, describiendo un flujo de trabajo parecido:
1. Actualizar la rama `develop` mediante el comando `git pull origin develop`. Dicha rama deberá contener los últimos cambios de `master`, ya que dichos cambios se integran mediante un pull request de `develop` a `master`.
2. Cambiarse a la rama `integracionGanimedes`, mediante el comando `git checkout integracionGanimedes`.
3. Integrar los cambios de `develop` en dicha rama, mediante el comando `git merge develop`.
4. Solucionar los conflictos si los hubiera (ver paso 17 para más detalles).
5. Añadir el repositorio padre mediante el comando `git remote add padre http://github.com/decide-ganimedes/decide-ganimedes.git`.
6. Traer los cambios del repositorio padre, mediante el comando `git fetch padre`.
7. Integrar los cambios de la rama `master` del repositorio padre en nuestra rama `integracionGanimedes`, mediante el comando `git merge padre/master`, solucionar los conflictos si surgiesen.
8. Realizar un push de la rama `integracionGanimedes`, mediante el comando `git push origin integracionGanimedes`, y voler a la rama `develop`.
9. Crear una nueva rama para realizar los cambios pensados, o cambiar a la rama, en el caso de que ya exista. Para crear una nueva rama, se utilizará el comando `git checkout -b nombreRama`, y para cambiar a la rama, en el caso de que exista, `git checkout nombreRama`.
10. Una vez en dicha rama, integrar los cambios de `integracionGanimedes` en la rama nueva, mediante el comando `git merge integracionGanimedes`.
11. Realizar los cambios necesarios en el [Entorno de desarrollo](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Entorno-de-desarrollo).
12. Añadir los archivos cambiados. Para consultar los archivos que han sufrido cambios, utilizar el comando `git status`. Para añadir dichos archivos, `git add nombreArchivo` (tendrás que especificar la ruta del archivo en "nombreArchivo", además de su nombre).
13. Realizar un commit, mediante el comando `git commit`. Para más información, consultar [el apartado siguiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#commits).
14. Realizar un push del commit o commits realizados. Para ello, usar el comando `git push origin nombreRama`. Tendrás que introducir tus credenciales de GitHub, siempre que tengas acceso al repositorio.
15. Cambiarse a la rama develop mediante el comando `git checkout develop`.
16. Realizar un merge para integrar los cambios de la rama anterior en la rama develop, mediante el comando `git merge nombreRama`.
17. Solucionar los conflictos si surgiesen. Para ello, habría que modificar los archivos con conflictos en el entorno de desarrollo, añadirlos como en el paso 4, y hacer un commit como en el paso 5.
18. Realizar un push de la rama develop, mediante el comando `git push origin develop`.
19. En GitHub, realizar un pull request de la rama `develop` a la rama `master`, si se ha añadido una nueva funcionalidad. Para más información, consultar [el apartado correspondiente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#pull-requests).
20. Tras ser aceptado el pull request, descargarse los cambios de la rama `master` en nuestra rama `master` en local, mediante el comando `git pull origin master`.
21. Cambiarse a la rama `masterPR`, mediante el comando `git checkout masterPR`.
22. Integrar los cambios de la rama `master`, mediante el comando `git merge master` y solucionar conflictos si los hubiera.
23. Cambiar los archivos necesarios para que, al subir el código de la rama `masterPR` a la rama `master` del repositorio padre, no surjan conflictos de configuración.
24. Realizar un pull request desde GitHub de nuestra rama `masterPR` a la rama `master` del repositorio padre.

- **[Ejemplo práctico completo](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Ejercicio-de-propuesta-de-cambios)**

    En este enlace se puede ver un ejemplo completo de propuesta de cambio dentro de nuestro repositorio. El ejemplo muestra más herramientas y pasos en la gestión del equipo, aparte de los nombrados en este apartado, pero se hace uso de todo lo mencionado anteriormente.

### Commits
* Un commit debe contener tan solo cambios referentes a una única incidencia. Esto no quiere decir que sólo pueda cambiarse una funcionalidad, pero hay que tratar de evitar que se realicen commits que contengan correcciones de varias incidencias.

* Los mensajes de los commit deben contener un título corto y descriptivo y una descripción donde se explique el motivo o la solución aportada. En la descripción se tendrá que referenciar la incidencia, si el commit estuviese relacionado con alguna en concreto. La referencia a la incidencia se debe hacer de la siguiente manera:
  * Para hacer mención a una incidencia:   
`Ref nombre-organizacion/nombre-repositorio#NúmeroDeIncidencia#NúmeroDeIncidencia`
  * Para indicar cierre de forma general:    
`Closed nombre-organizacion/nombre-repositorio#NúmeroDeIncidencia#NúmeroDeIncidencia`
  * Para indicar cierre por que ha sido arreglado un bug:    
`Fixed  nombre-organizacion/nombre-repositorio#NúmeroDeIncidencia#NúmeroDeIncidencia`
  * Para indicar cierre por que ha sido resuelto un cambio:    
`Resolved nombre-organizacion/nombre-repositorio#NúmeroDeIncidencia#NúmeroDeIncidencia`

- Se recomienda hacer uso de las [herramientas de referencias](https://help.github.com/articles/autolinked-references-and-urls/) que provee la plataforma Github para referenciar la incidencia que se ha completado con el commit.

- Ejemplo de commit para nuestro repositorio:

    **[Cambios para la configuración de Heroku](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/commit/1ba3f7eac0fcc894af417aed0cbab385bbe4f509)**

    Se ha modificado el archivo settings.py para que, recibiendo una variable de entorno, se decida el servidor de Heroku en el que se va a desplegar la aplicación.
Se ha eliminado settings_heroku.py ya que se han unificado ambos archivos de configuración.
Se ha eliminado el archivo local_settings_heroku.py del .gitignore.
Ref [decide-ganimedes-autenticacion/decide-ganimedes-autenticacion#40](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/issues/40)

### Pull requests
Cuando se quieran incorporar cambios de la rama Develop a la rama Master, se debe de crear un pull request. Una vez abierto, es necesario que, al menos, dos integrantes del grupo (sin contar a la persona que ha hecho el pull request, es decir, mayoría absoluta) lo revisen manualmente y lo acepten. La única persona que puede descartar un pull request es el coordinador (davigldom). Estas dos últimas reglas están incluidas en una "Branch protection rule" de la rama master. Si se encontrase algún problema con el código, se deben de solicitar las modificaciones necesarias al colaborador que intentó introducir los cambios.

El formato del pull request debe ser el siguiente deberá ser el mismo mensaje que el commit realizado desde la rama de la tarea correspondiente (ver [apartado anterior](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Documento-del-proyecto#commits)).

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**