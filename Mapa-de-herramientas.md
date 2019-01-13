## Mapa de herramientas
Realizaremos un recorrido secuencial para ilustrar el proceso y la relacción entre las principales herramientas del proyecto:

1. Creación del código  
  
   Se utiliza Django como framework    
   https://www.djangoproject.com/

   El IDE utilizado por el equipo ha sido Visual Studio Code    
   https://code.visualstudio.com/

   Terminal de Ubuntu y Debian    
   https://help.ubuntu.com/community/UsingTheTerminal

2. Subida a GitHub    

   GitHub es una plataforma de desarrollo colaborativo para alojar proyectos utilizando el sistema de control de versiones Git.    
https://github.com

3. Integración continua con Travis    
   https://travis-ci.org

4. Versión    
   Lanzamiento de release etiquetada en github con travis

5. Despliegue con Heroku    
   https://www.heroku.com/

6. Despliegue en Google Cloud
   Se ha instanciado una máquina virtual ubuntu en Google Cloud, en donde se ha desplegado con docker-compose tres contenedores en producción.    
   https://cloud.google.com   
   https://www.docker.com   
   https://docs.docker.com/compose   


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