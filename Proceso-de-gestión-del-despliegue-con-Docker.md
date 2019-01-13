## Alta cuenta Google cloud. 
Temporalmente gratuita con crédito de 300 euros de regalo.

https://console.cloud.google.com/?hl=es

Necesita tarjeta de crédito.

## Creación de Proyecto y MV

![image](https://user-images.githubusercontent.com/44395689/51072673-7ceda300-1664-11e9-9803-6fed7e083cca.png)
![image](https://user-images.githubusercontent.com/44395689/51072682-a4dd0680-1664-11e9-90c3-2033407d1069.png)
![image](https://user-images.githubusercontent.com/44395689/51072694-cdfd9700-1664-11e9-8371-fa73200190b6.png)
![image](https://user-images.githubusercontent.com/44395689/51072701-ebcafc00-1664-11e9-9f4a-5108cc40b01d.png)
![image](https://user-images.githubusercontent.com/44395689/51072711-3ba9c300-1665-11e9-8e00-cad62231d8bb.png)
![image](https://user-images.githubusercontent.com/44395689/51072717-4fedc000-1665-11e9-9076-ee42cd63c5c8.png)
![image](https://user-images.githubusercontent.com/44395689/51072727-83304f00-1665-11e9-98d0-2fa006818163.png)

Para aperturar una shell, es recomendable usar ssh y no la herramienta web de GC para dejar libre el puerto 80:

![image](https://user-images.githubusercontent.com/44395689/51072740-c8548100-1665-11e9-8ce7-3f4ee5350352.png)


## instalar sdk de Google Cloud
export CLOUD_SDK_REPO="cloud-sdk-$(lsb_release -c -s)"

echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

sudo apt-get update && sudo apt-get install google-cloud-sdk

gcloud init

gcloud compute ssh instancia1

### Herramienta cómoda pero no buena para automatizar al ser interactiva

## automatización inicio
generar ssh clave: https://git-scm.com/book/es/v1/Git-en-un-servidor-Generando-tu-clave-p%C3%BAblica-SSH

Pegamos la clave pública en nuestros metadatos:

![image](https://user-images.githubusercontent.com/44395689/51072769-69dbd280-1666-11e9-9308-ae3441dc8b1f.png)

Copiamos script docker_remoto disponible en la carpeta Scripts de nuestro proyecto, damos permisos y ejecutamos vía ssh

Ejemplo ubuntu desde directorio /home/usuario con script situado en el mismo:

ssh user@ip_remota 'bash -s' < docker_remoto

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**