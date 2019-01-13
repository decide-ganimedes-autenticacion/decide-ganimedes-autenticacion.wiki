## Mapa de principales herramientas
Realizaremos un recorrido secuencial para ilustrar el proceso y la relación entre las principales herramientas del proyecto. La numeración de los apartados corresponde a la numeración de la Imagen 1 - Mapa de las principales herramientas para su mejor visualización.

#### 1. Creación del código
  
   Se utiliza [Django](https://www.djangoproject.com/) como framework    
   El IDE utilizado por el equipo ha sido [Visual Studio Code](https://code.visualstudio.com/)    
   Tambien ha sido primordial el uso de la [Terminal](https://help.ubuntu.com/community/UsingTheTerminal) de Ubuntu y Debian    

   Cada componente del equipo trabaja y codifica según su planificación individual con las herramientas que estime, que en este caso han coincidido en las arriba mencionadas.

#### 2. Subida a GitHub

   [GitHub](https://github.com) es una plataforma de desarrollo colaborativo para alojar proyectos utilizando el sistema de control de versiones Git. 


   Cada componente del equipo realiza las subidas al repositorio de GitHub que estima conveniente, según lo desarrollado en el apartado [Gestión del código fuente](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente)
 

#### 3. Integración continua con Travis CI
   
   [Travis CI](https://travis-ci.org) es un servicio para construir y testear software alojado en GitHub. También permite programar una serie de tareas e imponer condiciones para su realización.   

   Si la subida se solicita al repositorio es a una rama común, travis se activa realizando una construcción del proyecto y lanzando los test del mismo de forma previa, abortando la operación en caso de error o fallo. 

#### 4. Lanzamiento de release 
   La creación de una release se realiza al efectuarse un cambio en la rama master automáticamente, y queda guardada en el repositorio de GitHub. Podemos consultar más detalle en el apartado [liberaciones y entrega](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-de-liberaciones-y-entregas). 

#### 5. Despliegue con Heroku

   [Heroku](https://www.heroku.com/), es una de las primeras plataformas de computación en la nube, que fue desarrollada con el objetivo de soportar solamente el lenguaje de programación Ruby, pero posteriormente se ha extendido el soporte a Java, Node.js, Scala, Clojure y Python y PHP. 

   Heroku está configurado para estar a la escucha y realizar el despliegue del proyecto si Travis ha pasado los test y la rama de GitHub modificada  es la Master. Podemos consultar más detalle en el apartado [despliegue con Heroku](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-del-despliegue-con-Heroku). 

#### 6. Despliegue en Google Cloud

   Se ha instanciado una máquina virtual ubuntu en [Google Cloud](https://cloud.google.com), en donde se ha desplegado con [Docker-Compose](https://docs.docker.com/compose) tres contenedores [Docker](https://www.docker.com ) en producción. Podemos consultar más detalle en el apartado [despliegue con Docker](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Proceso-de-gesti%C3%B3n-del-despliegue-con-Docker). 


   Se ha elaborado un ejecutable para inicializar y/o actualizar la instancia en la nube que se envía vía ssh desde un equipo local. El ejecutable se puede lanzar manualmente o incorporar a una lista de tareas, como por ejemplo cron en linux.     

_Imagen 1 - Mapa de principales herramientas_    
![Mapa](https://i.imgur.com/E6LI8Y3.jpg)

## Toolset

El proyecto Decide-Ganímedes, viene de origen con una serie de herramientas que se han mantenido:


* pycryptodome 3.6.6
* djangorestframework 3.7.7
* django-cors-headers 2.1.0
* django-filter 1.1.0
* django-rest-swagger==2.2.0

Otras que se han evolucionado en versión:

* Django 2.0.8
* requests 2.20.0
* psycopg2 2.7.5

Y otras nuevas, necesarias para el desarrollo propio realizado:

* Pillow 5.3.0 para el tratamiento de imagen:    
  https://pillow.readthedocs.io/en/stable/

* xhtml2pdf 0.2.3 para pasar de html a pdf tal como su nombre indica:    
  https://xhtml2pdf.readthedocs.io/en/latest/

* django-heroku para desplegar en Heroku:    
  https://github.com/heroku/django-heroku

* gunicorn como servidor WSGI HTTP:    
  https://gunicorn.org/

* psycopg2-binary 2.7.6.1 como adaptador para postgreSQL:    
  https://pypi.org/project/psycopg2/   

* python-gettext 4.0 para internacionalización:    
  https://docs.python.org/2/library/gettext.html

* django-makemessages-xgettext 0.1.1 también para internacionalización.    
  Permite incluir información adicional a python-gettext:    
  https://pypi.org/project/django-makemessages-xgettext/

* social-auth-app-django utilizado tal como podemos deducir por su nombre, para interactuar con redes sociales:    
  https://pypi.org/project/social-auth-app-django/

* django-nocaptcha-recaptcha obviamente utilizado para incluir captcha en el proyecto:   
  https://pypi.org/project/django-nocaptcha-recaptcha/

----

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Ejercicio-de-propuesta-de-cambios)**