
## DESCRIPCCIÓN DEL SISTEMA

### Descripción de la arquitectura.

El sistema se trata de un plataforma de votación realizada en Django  2.0 y Python 3. 
Se ha comenzado desde un proyecto en Django alojado en GitHub ya empezado al que se le ha ido implementando diferentes funcionalidades y corrigiendo todos los bugs que se han reportado como incidencias. Los datos se encuentran alojados el una base de datos creada en PostgreSQL.

### Descripción funcional.

El resultado ha sido una plataforma dividida en dos roles Administrador y usuario.
Para comenzar, en cuanto entramos en la web, lo primero que nos encontramos es una página de inicio en la que podemos registrarnos como usuario o iniciar sesión como usuario como se puede ver en la imagen 1 . 

Página de inicio: La página de inicio cuenta con un enlace al formulario de registro de usuario (ver imagen 2), al inicio de sesión como usuario y a iniciar sesión mediante redes sociales(ver imagen 3).
    
_Imagen 1 - Págia de inicio_
![image](https://user-images.githubusercontent.com/28593750/51073670-ef667f00-1674-11e9-9f50-97cdf49d4ca2.png)
    
_Imagen 2 - Formulario de registro de usuario_
![image](https://user-images.githubusercontent.com/28593750/51074397-f7c3b780-167e-11e9-96a6-5049f7161111.png)
![image](https://user-images.githubusercontent.com/28593750/51074402-07db9700-167f-11e9-99b1-1fa4f46fb63f.png)
    
_Imagen 3 - Inicio de sesión_
![image](https://user-images.githubusercontent.com/28593750/51074410-22157500-167f-11e9-9bad-9fa5677bfe2f.png)

Para el inicio de sesión como administrador se accede mediante la url  /admin (Ver imagen 4).       
     
_Imagen 4 - Inicio de sesión de administrador_
![image](https://user-images.githubusercontent.com/28593750/51073662-d78efb00-1674-11e9-9de5-a8ac25a9ed96.png)

Si iniciamos sesión como administrador contaremos con un panel mediante el cual puede controlar toda la aplicación en cuanto al registro y edición de usuarios y la creación de votaciones, censos, etc. Asi como la iniciación y el cierre de estas (Ver imangen 5).    
    
_Imagen 5 - Panel de administrador_
![image](https://user-images.githubusercontent.com/28593750/51073765-2be6aa80-1676-11e9-98f5-a075868fcbc4.png)
![image](https://user-images.githubusercontent.com/28593750/51073774-3e60e400-1676-11e9-8ee1-9f9b05cc1296.png)

Para iniciar una votación será necesario crear un censo, unas preguntas con opciones, añadir las url en "Auths" y finamente comenzar la votación.

1: Crear censo: Se añadirá el id del votante a la votación (Ver imagen 6).    
    
_Imagen 6 - Creación de censo_
![image](https://user-images.githubusercontent.com/28593750/51073956-62bdc000-1678-11e9-8442-84ae3ffe824e.png)
2: Crear la votación (Ver imagen 7):    
    
_Imagen 7 - Creación de votación_
![image](https://user-images.githubusercontent.com/28593750/51074005-69990280-1679-11e9-9c44-fc23dc755e4d.png)

3.Añadir las url en Auths(Ver imagen 8):    
    
_Imagen 8 - Añadir Auths_
![image](https://user-images.githubusercontent.com/28593750/51073943-2ab67d00-1678-11e9-8446-79230abbc6cb.png)
4. Añadir las preguntas a la votación(Ver imagen 9):    
    
_Imagen 9 - Creación de preguntas_
![image](https://user-images.githubusercontent.com/28593750/51073985-132bc400-1679-11e9-865a-8c65d6785d6c.png)
![image](https://user-images.githubusercontent.com/28593750/51073990-2dfe3880-1679-11e9-970c-4ffc1ace3920.png)
5. Se comenzará la votación(Ver imagen 10):    
    
_Imagen 10 - Iniciar votación_
![image](https://user-images.githubusercontent.com/28593750/51074287-ba125f00-167d-11e9-84a8-4a0a57f0f9b2.png)

### Ahora comienza la funcionalidad del Usuario:
Una vez registrados, iniciaremos sesión, bien desde inicio de sesión o desde las redes sociales.
Si hemos sido añadido al censo de una de las votaciones abiertas, en el apartado de "Votaciones abiertas" podremos ver a las votaciones a las cuales podremos acceder a votar (Ver imagen 11).    
    
_Imagen 11 - Votaciones abiertas_
![image](https://user-images.githubusercontent.com/28593750/51074503-3ad25a80-1680-11e9-9d8b-2e7b3e2a5156.png)

Para acceder a votar solo tendremos que hacer clic en "Acceder a cabina" y nos saldrán las preguntas añadidas por el administrador a esa votación (Ver imagen 12).    
    
_Imagen 12- Cabina de votación_
![image](https://user-images.githubusercontent.com/28593750/51074524-779e5180-1680-11e9-8640-43b0c39b7dec.png).

Una vez que se quiera cerrar la votación, el administrador desde su panel de votación la finalizará (Ver imagen 13).    
    
_Imagen 13 - Finalizar votación_
![image](https://user-images.githubusercontent.com/28593750/51074644-c13b6c00-1681-11e9-889f-8865ad0796aa.png)

Entonces el usuario podrá ver desde en enlace de "Votaciones cerradas" de la página de inicio las votaciones que ya han sido cerradas(Ver imagen 14).    
    
_Imagen 14 - Votaciones cerradas_
![image](https://user-images.githubusercontent.com/28593750/51074716-871e9a00-1682-11e9-90eb-49735d527c74.png)

Una vez que esté cerrada la votación, el administrador podrá hacer el cómputo de las respuestas en el panes de votaciones(Ver imagen 11).    
    
_Imagen 11 - Realizar el cómputo de las votaciones_
![image](https://user-images.githubusercontent.com/28593750/51074760-23e13780-1683-11e9-97a8-d6762f1c116c.png)

### Descripción funcional como técnica de los componentes y su relación con el resto de subsistemas.
Los principales cambios relevantes al módulo de autenticación han sido la **separación del inicio de sesión** de la vista de votación "boot.html" a una nueva vista independiente,  **registrarse con un correo electrónico** en vez de un nombre de usuario, **el inicio de sesión y registro a traves de las APIs de Google, GitHub y Facebook** y la **introducción de noRecaptcha de Google**  en el formulario de registro de usuario.

#### Separación del inicio de sesión
No existía una autenticación auténtica en la aplicación. Para votar en el template "booth.html", existía un formulario de "autenticación", el cual llamaba a la función ObtainAuthToken, y obtienía un token para que dicho usuario pudiera votar. Cabe destacar que dicha función no llamaba a la función login de Django, por lo que no se autenticaba como tal en la aplicación, solo obtienía un token que permitía votar al usuario. Debido a esto, si cambiabas de template, no se mantienía la autenticación, ya que en verdad nunca habías llegado a autenticarte.

En el template "booth.html", se encuentraba tanto el formulario de autenticación como la votación en sí. Al principio, el formulario se encuentraba con display: block y la votación con display: none, y cuando te autenticabas, una función llamada panel` intercambiaba los valores de los "display". El token que recibías al autenticarte, se guardaba en una variable local de Javascript, por lo que no se puedía utilizar en ningún otro sitio de la aplicación.

Para solucionar este problema, se ha creado una vista llamada login.html con los siguientes cambios:

- Al inicio del template se comprueba si el se está autenticado o no en la aplicación, en caso de que lo esté, se redirige hacia el inicio.
- Se ha añadido el div con id=login, el cual pertenecía al template "booth.html". Antes de este formulario, se encuentran los botones para autenticarse con las redes sociales.
- Se ha añadido la función getParameterByName(name), la cual se utiliza para obtener mediante Javascript un parámetro de la URL. Esta función se utiliza para redirijir después de autenticarse, mediante el parámetro "next".
- Se ha añadido la función postData del template "booth.html", la cual no tiene la comprobación del token, debido a que no se va a realizar ninguna votación; dicha función solo es llamada para acceder a la URL "authentication/login", por lo que no se va a llamar existiendo un token en la sesión.
- Se ha añadido la función decideLogin(), la cual proviene del template "booth.html". Dicha función ya no llama a la función eliminada decideUser, ya que el "id" del usuario (para lo que se usaba dicha función" se queda registrado en una variable de sesión. Además, el token ya no se asigna a una variable Javascript, ya que también se encuentra en una variable de sesión. Tras llamar a "authentication/login", se redirije a la URL indicada en el parámetro "next" de la URL, así se vuelve a la página donde se estaba antes de tener que autenticarse.

También se ha tenido que modificar el archivo views.py del módulo de autentificación:

-Se ha llamado a la función login de Django dentro de la función ObtainAuthToken para que se realice la autenticación de Django al llamar al "login" de la aplicación.
-Se ha añadido una nueva función ObtainAuthTokenRRSS, para obtener un token cuando te autenticas con redes sociales, ya que no serviría la función ObtainAuthToken porque requiere que el usuario tenga contraseña (lo cual no ocurre al autenticarse con redes sociales).

#### Registrarse con un correo electrónico
 Se ha añadido al registro de usuarios un nuevo atributo (correo electrónico). Este campo es el que se utiliza para cuando un usuario quiera autenticarse, en vez del "username". Dicho campo es más fácil de recordar que un "username". Además, se ha aprovechado el email para registros con los datos de algunas redes sociales, como Facebook.

####  Inicio de sesión y registro a traves de las APIs de Google, GitHub y Facebook

Para que sea más cómodo y rápido para el usuario, se ha implementado un registro utilizando la cuenta de una red social que el usuario tenga abierta en ese momento en su navegador, o que se autentique en dicha cuenta, y ésta introduzca los datos del usuario en la base de datos de nuestra aplicación, permitiendo así el registro y autenticarse.
Se han utilizado las APIs de Google, GitHub y Facebook para llevar a cabo la implementación.

#### Introducción de noRecaptcha de Google

No existía seguridad contra el registro de bots en la web, lo que podía ocasionar un peligro en el correcto funcionamiento de la web a causa de ataques.

Se ha utilizado recaptchaV2 ofrecida por Google y la integración de esta mediante una librería externa llamada django-nocaptcha-recaptcha para evitar el spam de bots que podrían afectar al funcionamiento de la web.
Para ello se ha introducido la función de la API django-nocaptcha-recaptcha en form.py y el correspondiente atributo para crear el cuadro en la vista de signup.html.

#### Relación con los demás módulos de Decide-ganimedes
Ha sido necesario comunicarse con todos los módulos para poner en común el CCS y la traducción de la web completa. Para ello se ha escogido un integrante de cada módulo que se ha encargado de integrarse con los demás. Con la separación del inicio de sesión de votación a individual ha sido necesario comunicarse con el módulo de votación para hacer las pruebas de errores y llegar al acuerdo de como se debía realizar el cambio. Ha sido necesaria la intervención de todos los módulos en el arreglo del padre decide-ganimedes por el error ocurrido en el Milestone 2 cuando se rompió por un error en la subida del código al repositorio padre por algún módulo.

### Enumeración explícita de los cambios que se han desarrollado
1. Se ha implementado una vista totalmente nueva de registro de usuario.
2. Se han modificado los valores para el registro de la aplicación, no siendo los únicos campos usuario y contraseña, sino nombre, apellidos, correo electrónico, fecha de nacimiento ciudad, sexo, contraseña, confirmación de contraseña y captcha los actuales.
3. Usuario ha dejado de ser el campo principal para autenticarse, ahora se autentica mediante el correo electrónico. 
4. Se ha cambiado completamente la forma de tener la sesión iniciada en la web, siendo antes solo un token para votar y ahora un inicio completo en la aplicación manteniéndose en cualquier lado de la web.
5. Se ha traducido la interfaz completa al idioma español, ingles y catalán así como un selector de idioma en todas las vistas de la aplicación.
6. Se ha implementado una página de inicio, un pie de página, un diseño único de la aplicación mediante CSS y una navegación que necesite introducir URLs a mano.
7.Se han implementado nuevos tests acorde a las nuevas funcionalidades integradas.
8. Se ha introducido la funcionalidad de registrarse e iniciar sesión mediante Github, Google y Facebook.
9. Actualmente es necesario confirmar el registro de usuario mediante la aceptación de un correo electrónico enviado a la dirección registrada.
10 Se ha introducido reCaptcha de Google en el registro de usuario, lo que impide el registro de bots en la aplicación.
11. Se ha integrado la aplicación con Travis para la comprobación de los test en cada pull request a la rama master y la realización de releases.
12. Se ha implementado el despliegue con Docker y Heroku.

**[<< Volver a la portada](https://github.com/decide-ganimedes-autenticacion/decide-ganimedes-autenticacion/wiki)**