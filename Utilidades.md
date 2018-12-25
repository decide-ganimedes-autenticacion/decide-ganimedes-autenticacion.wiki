# Ej subida desde modificación en local de rama de tarea signupInvestigation hasta rama master


situarse en repositorio local (comprobar con ls -a que tenemos el archivo .git)
desde rama sigupInvestigation:

git pull origin signupInvestigacion

git add .    (desde esa carpeta, por tanto situarse en raiz del proyecto)

git commit

git push origin signupInvestigacion 

git checkout develop 

git pull origin develop

git merge signupInvestigacion --no-ff

git push origin develop 

git log --stat 


Pull request desde web de gitHub 


# editar último commit
git commit --amend

# actualizar todas las ramas 
(ojo!! TODAS, incluidas las de decide no nuestras)
git fetch origin

# Si cambios en local y rama con conflicto
evita merge y baja de rama a local

git pull --rebase

# Renovar BD tras cambio

sudo su - postgres

>dropdb 'decide'

>psql -c "create database decide owner decide"

>exit

sudo python3 ./manage.py makemigrations

sudo python3 ./manage.py migrate



# actualizar rama tarea con datos rama develop

situado en rama tarea

git merge develop


# permisos para tests

En la shell de postgres:

psql -c "ALTER USER decide CREATEDB"




