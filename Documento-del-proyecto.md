# Documentación del equipo Decide Ganímedes Autentificación
Basada en la documentación común del grupo Ganímedes, para intentar homogeneizar en la medida de lo posible el Proyecto, con algunas adecuaciones.
## DESCRIPCCIÓN DEL SISTEMA
El sistema se trata de un plataforma de votación realizada en Django  2.0 y Python 3. 
Se ha comenzado desde un proyecto en Django alojado en GitHub ya empezado al que se le ha ido implementando diferentes funcionalidades y corrigiendo todos los bugs que se han reportado como incidencias. El resultado ha sido una plataforma dividida en dos roles Administrador y usuario.

Para comenzar, en cuanto entramos en la web, lo primero que nos encontramos es una página de inicio. 

Página de inicio: La página de inicio cuenta con un enlace al formulario de registro de usuario, al inicio de sesión como usuario y a iniciar sesión mediante redes sociales.
Pagina de inicio: 

![image](https://user-images.githubusercontent.com/28593750/51073670-ef667f00-1674-11e9-9f50-97cdf49d4ca2.png)

Formulario de registro de usuario:

![image](https://user-images.githubusercontent.com/28593750/51074397-f7c3b780-167e-11e9-96a6-5049f7161111.png)
![image](https://user-images.githubusercontent.com/28593750/51074402-07db9700-167f-11e9-99b1-1fa4f46fb63f.png)

Inicio de sesión:

![image](https://user-images.githubusercontent.com/28593750/51074410-22157500-167f-11e9-9bad-9fa5677bfe2f.png)

Para el inicio de sesión como administrador se accede mediante la url  /admin.
![image](https://user-images.githubusercontent.com/28593750/51073662-d78efb00-1674-11e9-9de5-a8ac25a9ed96.png)

 Si iniciamos sesión como administrador contaremos con un panel mediante el cual puede controlar toda la aplicación en cuanto al registro y edición de usuarios y la creación de votaciones, censos, etc. Asi como la iniciación y el cierre de estas.
![image](https://user-images.githubusercontent.com/28593750/51073765-2be6aa80-1676-11e9-98f5-a075868fcbc4.png)
![image](https://user-images.githubusercontent.com/28593750/51073774-3e60e400-1676-11e9-8ee1-9f9b05cc1296.png)

Para iniciar una votación será necesario crear un censo, unas preguntas con opciones, añadir las url en "Auths" y finamente comenzar la votación´
1: Crear censo: Se añadirá el id del votante a la votación.
![image](https://user-images.githubusercontent.com/28593750/51073956-62bdc000-1678-11e9-8442-84ae3ffe824e.png)
2: Crear la votación:
![image](https://user-images.githubusercontent.com/28593750/51074005-69990280-1679-11e9-9c44-fc23dc755e4d.png)

3.Añadir las url en Auths:
![image](https://user-images.githubusercontent.com/28593750/51073943-2ab67d00-1678-11e9-8446-79230abbc6cb.png)
4. Añadir las preguntas a la votación:
![image](https://user-images.githubusercontent.com/28593750/51073985-132bc400-1679-11e9-865a-8c65d6785d6c.png)
![image](https://user-images.githubusercontent.com/28593750/51073990-2dfe3880-1679-11e9-970c-4ffc1ace3920.png)
5. Se comenzará la votación:
![image](https://user-images.githubusercontent.com/28593750/51074287-ba125f00-167d-11e9-84a8-4a0a57f0f9b2.png)

**Ahora comienza la funcionalidad del Usuario:**
Una vez registrados, iniciaremos sesión, bien desde inicio de sesión o desde las redes sociales.
Si hemos sido añadido al censo de una de las votaciones abiertas, en el apartado de "Votaciones abiertas" podremos ver a las votaciones a las cuales podremos acceder a votar.

![image](https://user-images.githubusercontent.com/28593750/51074503-3ad25a80-1680-11e9-9d8b-2e7b3e2a5156.png)

Para acceder a votar solo tendremos que hacer click en "Acceder a cabina" y nos saldrán las preguntas añadidas por el administrador a esa votación.
![image](https://user-images.githubusercontent.com/28593750/51074524-779e5180-1680-11e9-8640-43b0c39b7dec.png).

Una vez que se quiera cerrar la votación, el administrador desde su panel de votación la finalizará.
![image](https://user-images.githubusercontent.com/28593750/51074644-c13b6c00-1681-11e9-889f-8865ad0796aa.png)

Entonces el usuario podrá ver desde en enlace de "Votaciones cerradas" de la página de inicio las votaciones que ya han sido cerradas.
![image](https://user-images.githubusercontent.com/28593750/51074716-871e9a00-1682-11e9-90eb-49735d527c74.png)

Una vez que esté cerrada la votación, el administrador podrá hacer el cómputo de las respuestas en el panes de votaciones.

![image](https://user-images.githubusercontent.com/28593750/51074760-23e13780-1683-11e9-97a8-d6762f1c116c.png)


 


 Los datos se encuentran el una base de datos creada en PostgreSQL. 





### Gestión de la construcción e integración continua
Se usará un sistema de integración continua que construya el proyecto y ejecute los tests de todos los módulos cada vez que se realice un commit a la rama master de este repositorio. Tal y como se mencionaba en el anterior apartado, será necesario que el proyecto se construya correctamente y que todos estos tests pasen antes de poderse incorporar los cambios a la rama master.

### Gestión del equipo (En desarrollo) -> Apartado extra correspondiente al primer tema de teoria que se puede completar por ejemplo con como resolver los conflictos que puede haber dentro del equipo

