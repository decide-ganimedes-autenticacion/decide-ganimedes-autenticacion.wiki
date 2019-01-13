### Sistema operativo
* Debian 7.3.0-17 
* Ubuntu 18.04.1 LTS.
### Navegador
* Chromium Version 71.0.3578.98 (Official Build) snap (64-bit).
* Mozilla Firefox for Ubuntu canonical -1.0 (64-bit)
### Base de datos
* PostgreSQL 10
### Django
* Django 2.0
### Python
* Python 3.7
### Editor de código
* Visual Studio Code versión 1.29.1
### Demás dependencias
* [Véase en requirements](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/blob/master/requirements.txt)

---

Una vez en el sistema operativo (se aconseja sistemas operativos basados en Linux) abrimos la terminal y creamos una carpeta:
```
mkdir ~/librería
cd ~/librería
```

### Creando entorno virtual
```
apt install python3 python3-pip postgresql -y
pip3 install virtualenv
virtualenv myenv
source myenv/bin/actívate
```

### Creando repositorio local
```
mkdir ~/decide-repo
cd ~/decide-repo
apt-get install -y gitgit init
git remote add origin "url del repositorio"
git config user.name “usuario”
git config user.email “email”
git pull origin master
pip3 install -r ~/decide-repo/requirements.txt
```
**"url del repositorio"**: En el caso de autenticación: https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion.git

**"usuario":** Usuario de GitHub

**"email":** Email de GitHub

### Borrado y creación de base de datos
```
sudo -u postgres -h localhost psql -c "create user decide with password 'decide'"
sudo -u postgres -h localhost psql -c "ALTER USER decide CREATEDB"
sudo -u postgres -h localhost psql -c "DROP DATABASE IF EXISTS decide"
sudo -u postgres -h localhost psql -c "create database decide owner 'decide'"
~/decide-repo/decide/manage.py makemigrations
~/decide-repo/decide/manage.py migrate
```

### Compilar mensajes
`~/decide-repo/decide/manage.py compilemessages`

### Creación de super usuario
`~/decide-repo/decide/manage.py createsuperuser`

### Lanzar servidor
`~/decide-repo/decide/manage.py runserver`

_Se aconseja instalar un entorno de desarrollo como sería Visual Studio Code_ 

Estos pasos se han conseguido automatizar con un script llamado "initialize". Más información en la [Gestión de la construcción e integración continua](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#automatizaci%C3%B3n-de-la-construcci%C3%B3n-del-proyecto).

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Gesti%C3%B3n-de-incidencias)**