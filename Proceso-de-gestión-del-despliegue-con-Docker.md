Para el despliegue de Docker, se ha seleccionado como proveedor en la nube a Google. Google gestiona sus contenedores con Kubernetes, en lugar de Docker-Compose, que es la herramienta que viene configurada en nuestro proyecto original.

Esto ha supuesto una complicación añadida, porque si bien existen herramientas de conversión, nuestra versión 3.4 de Docker-compose es incompatible. Se ha decidido por tanto instanciar una Máquina Virtual en Google Cloud y desplegar en ella con Docker-Compose.

## Alta cuenta Google cloud
Google nos facilita una cuenta temporal y gratuita con crédito de 300 euros de regalo. Solicita una tarjeta de crédito si bien asegura no ejecutar ningún cargo si no es por petición expresa.

https://console.cloud.google.com/?hl=es

## Creación de Proyecto y MV

La consola de Google, es muy operativa, si bien es tan extensa que cuesta localizar en algunos momento las opciones. Es por ello que vamos a secuenciar en imágenes de la 1 a la 7 los pasos necesarios para la creación de la instancia.

_Image 1 - Paso 1_    
![image](https://user-images.githubusercontent.com/44395689/51072673-7ceda300-1664-11e9-9803-6fed7e083cca.png)    

_Image 2 - Paso 2_    
![image](https://user-images.githubusercontent.com/44395689/51072682-a4dd0680-1664-11e9-90c3-2033407d1069.png)    

_Image 3 - Paso 3_    
![image](https://user-images.githubusercontent.com/44395689/51072694-cdfd9700-1664-11e9-8371-fa73200190b6.png)    

_Image 4 - Paso 4_    
![image](https://user-images.githubusercontent.com/44395689/51072701-ebcafc00-1664-11e9-9f4a-5108cc40b01d.png)    

_Image 5 - Paso 5_    
![image](https://user-images.githubusercontent.com/44395689/51072711-3ba9c300-1665-11e9-8e00-cad62231d8bb.png)    

_Image 6 - Paso 6_    
![image](https://user-images.githubusercontent.com/44395689/51072717-4fedc000-1665-11e9-9076-ee42cd63c5c8.png)    

_Image 7 - Paso 7_    
![image](https://user-images.githubusercontent.com/44395689/51072727-83304f00-1665-11e9-98d0-2fa006818163.png)    

Para aperturar una shell, es recomendable usar ssh y no la herramienta web de GC para dejar libre el puerto 80 como se indica en la Imagen 8 - Shell GC:

_Image 8 - Shell GC_    
![image](https://user-images.githubusercontent.com/44395689/51072740-c8548100-1665-11e9-8ce7-3f4ee5350352.png)    


## Instalar sdk de Google Cloud
Google nos facilita también una herramienta de gestión desde local interactiva cuya instalación se realiza de la siguiente forma:

```
export CLOUD_SDK_REPO="cloud-sdk-$(lsb_release -c -s)"

echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

sudo apt-get update && sudo apt-get install google-cloud-sdk

gcloud init

gcloud compute ssh instancia1
```

La herramienta se nos antoja cómoda pero no buena para automatizar al ser interactiva. Para ello, Google ofrece otra serie de servicios que no vamos a utilizar por evitar la facturación al ser éste un proyecto educativo.

## Automatización inicio

Vamos a automatizar por medio de scripts, conectándonos vía ssh, por lo que necesitaremos un par de claves RSA. Para ello podemos seguir estas [instrucciones para generar clave](https://git-scm.com/book/es/v1/Git-en-un-servidor-Generando-tu-clave-p%C3%BAblica-SSH)

Pegamos la clave pública así generada en nuestros metadatos. En la imagen 9 - Claves,  podemos apreciar como se pueden mantener varias en el mismo proyecto:

_Image 9 - Claves_    
![image](https://user-images.githubusercontent.com/44395689/51072769-69dbd280-1666-11e9-9308-ae3441dc8b1f.png)

Copiamos script [docker_remoto](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/blob/master/scripts/docker_remoto), damos permisos y ejecutamos vía ssh.

Ejemplo de ejecución en Ubuntu desde directorio `/home/usuario` con script situado en el mismo:

`ssh user@ip_remota 'bash -s' < docker_remoto`

Este único comando, nos permite tanto el lanzamiento manual, como su planificación iterada en el tiempo mediante [Cron y Crontab](https://es.wikipedia.org/wiki/Cron_(Unix)).

## Configuración de Docker

Los ficheros de configuración [docker.settings](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/blob/master/docker/docker-settings.py) y [docker-compose.yml](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/blob/master/docker/docker-compose.yml) han necesitado modificarse para ponerlos en producción. Se ha modificado la red, volúmenes, puertos y acceso de las APIS.

Esta configuración propuesta, no permite realizar el logeo con redes sociales, al no disponer de dominio y no ser reconocida por dichas redes sociales. También plantea problemas para descargas dentro del contenedor, por el mismo motivo, pero es una situación que no se produciría en un entorno real.

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Mapa-de-herramientas)**