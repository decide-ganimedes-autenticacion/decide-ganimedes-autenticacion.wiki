1. ## Informar
 
**Issue Templete detallada y específica**

Como ya se ha indicado en el apartado [Gestión de incidencias](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias), existen plantillas específicas (imagen 1) y etiquetas asociadas para distintas tipologías de bugs (imagen 2). Según sean detectados en el subsistema y corresponda realizar debug a otro módulo, o detectados y pendientes de evaluación y solución interna. (imágenes 3 y 4)
También existe plantilla específica para elaborar informes que deben replicarse en el repositorio padre.(Imagen 5)


_Imagen 1-Issues templates_

![Issues templates](https://i.imgur.com/LmFS0hf.png)

_Imagen 2- Etiquetas automáticas_

![Etiquetas automáticas](https://i.imgur.com/PjD7hgn.png)

_Imagen 3_

![Bugs para replicar](https://i.imgur.com/hnxnvhA.png)

_Imagen 4_

![Bug propio](https://i.imgur.com/dvN3zKT.png)

_Image 5- Plantilla Informe de bug_

![Informe de bug](https://i.imgur.com/hnxnvhA.png)

**Incidencias únicas** 

El tratamiento de las issues ha sido individual. Si se detecta más de una en la misma issue, se rehace y separa. Y si una vez cerrada se detecta de nuevo, se reapertura, como podemos ver en la imagen 6

_Imagen 6- Reapertura de Issue_

![Reapertura de Issue](https://i.imgur.com/bnfd8Uh.png)

2. ## Reproducir

### Si no dispongo de toda la información:
No se nos ha dado el caso. La estructura de plantilla ha conllevado que toda incidencia haya estado correctamente documentada.

### Si dispongo de la información:
Se ha intentado reproducir en en el mismo entorno.

_Imagen 7-Reproducción bug_

![Reproducción bug](https://i.imgur.com/LPM26TX.png)

Técnicas de pruebas

_Imagen 8-Pruebas_

![Pruebas](https://i.imgur.com/JbnwDSK.png)

Reproducir casos de prueba
Usar logs

3. ## Diagnosticar
Se han realizado hipótesis y experimentos, tal como hemos podido ver anteriormente en la imagen 7, donde se prevee que el bug pudiese estar relacionado con otro, y en la imagen 8, donde se van realizando pruebas excluyentes.


4. ## Arreglar
Arreglar, pruebas y regresión

![Pruebas en desarrollo e integración](https://i.imgur.com/ghbexah.png)

Subir a preproducción

Documentar

![Arreglo documentado](https://i.imgur.com/gHHZTui.png)

Cambiar estado

5. ## Analizar

El conjunto de incidencias catalogadas como bugs que nos ha correspondido debugear, han sido de fácil reproducción y detección.  

La estructura de forks utilizada por Decide-Ganímedes, ha resultado por una parte, costosa por la necesidad de replicados, pero por otra parte, a obligado a documentar, dejar constancia y analizar de forma clara para su puesta a disposición de otros módulos.

Como ejemplo:




## Enlaces de interés (borrar si no son necesarios)


**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**