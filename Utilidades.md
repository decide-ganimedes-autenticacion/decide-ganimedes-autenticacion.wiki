# Ej subida desde modificación en local de rama de tarea signupInvestigation hasta rama master


Situarse en repositorio local (comprobar con ls -a que tenemos el archivo .git)

Desde rama sigupInvestigation:

git pull origin signupInvestigacion

git add .    (desde esa carpeta, por tanto situarse en raiz del proyecto)

git commit

git push origin signupInvestigacion 

git checkout develop 

git pull origin develop

git merge signupInvestigacion --no-ff

git push origin develop 

git log --stat 


Pull request desde web de GitHub 


# Editar último commit
git commit --amend

# Actualizar todas las ramas 
(ojo!! TODAS, incluidas las de decide que no son nuestras)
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



# Actualizar rama tarea con datos rama develop

situado en rama tarea

git merge develop


# Permisos para tests

En la shell de postgres:

psql -c "ALTER USER decide CREATEDB"


# Actualizar del repositorio padre

git remote add principal urlrepositoriogithub

git fetch principal

git merge principal/master

---

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)** 
| **[Siguiente apartado >>](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki/Conclusiones-y-trabajo-futuro)**