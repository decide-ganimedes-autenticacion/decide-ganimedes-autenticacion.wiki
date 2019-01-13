## 1. Informar

Para el proceso de información dada su importancia, se ha acordado con el resto de módulos del proyecto, intentando cubrir toda información necesaria del problema y el entorno.

Cada vez que se ha detectado una issue, se ha informado de ella de forma metódica, indistintamente de su ubicación. Se ha automatizado su creación mediante templates y etiquetas específicas y se ha realizado un tratamiento individualizado de las mismas.

Su relevancia y/o urgencia se ha propuesto desde el inicio con el etiquetado de prioridad, si bien este etiquetado evoluciona a medida que se estudia y según el contexto.

La asignación, se ha realizado en inicio a todos, hasta la puesta en común en grupo y asignación definitiva.
 
**1.1 Issue Templete detallada y específica**

Como ya se ha indicado en el apartado [Gestión de incidencias](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias), existen plantillas específicas (Imagen 1 - Issues templates) y etiquetas asociadas para distintas tipologías de bugs (Imagen 2 - Etiquetas automáticas). Se han diferenciado según sean detectados en el subsistema y corresponda realizar debug a otro módulo, o detectados y pendientes de evaluación y solución interna, ya que necesitan distinta información, como podemos ver en la Imagen 3 - Bugs para replicar e Imagen 4 - Bug propio.
También existe plantilla específica para elaborar informes que deben replicarse en el repositorio padre.(Imagen 5 - Plantilla informe de bug)


_Imagen 1 - Issues templates_    
![Issues templates](https://i.imgur.com/LmFS0hf.png)

_Imagen 2 - Etiquetas automáticas_    
![Etiquetas automáticas](https://i.imgur.com/PjD7hgn.png)

_Imagen 3 - Bug para replicar_    
![Bugs para replicar](https://i.imgur.com/hnxnvhA.png)

_Imagen 4 - Bug propio_    
![Bug propio](https://i.imgur.com/dvN3zKT.png)

_Image 5- Plantilla Informe de bug_    
![Informe de bug](https://i.imgur.com/hnxnvhA.png)

**1.2 Incidencias únicas** 

El tratamiento de las issues ha sido individual. Si se detecta que un mal funcionamiento tienen distintos bugs, se estructura la información de forma separada. Y si se informa de nueva de forma duplicad, se introduce como información añadida en la misma. En casos en los que ya se había cerrado,y se detecta de nuevo, se reapertura la misma issue indicándolo, como podemos ver en la Imagen 6 - Reapertura de Issue.

_Imagen 6- Reapertura de Issue_    
![Reapertura de Issue](https://i.imgur.com/bnfd8Uh.png)

## 2. Reproducir

### 2.1 Si no dispongo de toda la información:

No se nos ha dado el caso. La estructura de plantilla ha conllevado que toda incidencia haya estado correctamente documentada. Las procedentes de otros módulos también, dado que se ha indicado, se ha intentado homologar el proceso. En cualquier caso, se hubiese intentado reproducir de forma simple.

### 2.2 Si dispongo de la información:

Como primer paso, la incidencia informada se ha intentado **reproducir** en en el mismo entorno. Como podemos ver en la Imagen 7 - Reproducción bug, este primer paso permite a su vez, evaluar la importancia y decidir su prioridad.

_Imagen 7-Reproducción bug_    
![Reproducción bug](https://i.imgur.com/LPM26TX.png)

**Las técnicas de pruebas** utilizadas han dependido del bug, pero podemos afirmar que la más utilizada ha sido la de casos de prueba con modificaciones que implican exclusión. Este sistema es claramente visible en determinadas issues como la de la imagen 8 - Pruebas.

_Imagen 8-Pruebas_    
![Pruebas](https://i.imgur.com/JbnwDSK.png)

Los **logs**, han sido útiles en determinados casos, y ha sido cómodo su uso, dado que el proyecto original traía activado el modo debug.

## 3. Diagnosticar
Se han realizado hipótesis y experimentos, tal como hemos podido ver anteriormente en la imagen 7, donde se prevee que el bug pudiese estar relacionado con otro, y en la imagen 8, donde se van realizando pruebas excluyentes.


## 4. Arreglar
Arreglar, pruebas y regresión

![Pruebas en desarrollo e integración](https://i.imgur.com/ghbexah.png)

Subir a preproducción

Documentar

![Arreglo documentado](https://i.imgur.com/gHHZTui.png)

Cambiar estado

## 5. Analizar

El conjunto de incidencias catalogadas como bugs que nos ha correspondido debugear, han sido de fácil reproducción y detección.  

La estructura de forks utilizada por Decide-Ganímedes, ha resultado por una parte, costosa por la necesidad de replicados, pero por otra parte, a obligado a documentar, dejar constancia y analizar de forma clara para su puesta a disposición de otros módulos.

Como ejemplo:




## Enlaces de interés (borrar si no son necesarios)


**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**