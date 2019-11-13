## 5 Test cases:

### Test case 5.1 _Login_

__Descripcion:__ Test case para un login con un correcto funcionamiento

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__ 


| Paso | Acción  | Resultado |
|------|---------|-----------|
| 1    | Navegar hasta la direccion del login | La web se abre normalmente     |
| 2    |   Introducir el usuario correcto en su campo      |  Credenciales introducidos correctamente         |
| 3   |    Introducir la contraseña correcta en el campo contraseña     |      Credenciales introducidos correctamente     |
| 4 | Pulsar boton de login | El usuario se ha logeado sin problemas |

### Test case 5.2 _Login_

__Descripcion:__ Test case para un login incorrecto

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

| Paso | Acción  | Resultado |
|------|---------|-----------|
| 1 | Navegar hasta la direccion del login | La web se abre normalmente |
| 2 | Introducir un usuario incorrecto en su campo | Credenciales introducidos sin problemas |
| 3 | Introducir una contraseña incorrecta | Credenciales introducidos sin problemas |
| 4 | Pulsar boton de login | No se produce ninguna accion mas alla del mensaje de error pidiendo el email correcto |

### Test case 5.3 _Login_

__Descripcion:__ Test case para un login con un usuario correcto y una contraseña incorrecta

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

Paso | Acción | Resultado esperado
____________________________________
1 | Navegar hasta la direccion del login | La web se abre normalmente
2 | Introducir el usuario correcto en su campo | Credenciales introducidos correctamente
3 | Introducir la contraseña incorrecta en el campo contraseña | Credenciales introducidos correctamente
4 | Pulsar boton de login | La web redirrecciona al login otra vez mostrando un mensaje de error indicando que el usuario o la contraseña son incorrectos

### Test case 5.4 _Registro_

__Descripcion:__ Test case para un login con un usuario correcto y una contraseña incorrecta

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

Paso | Acción | Resultado esperado
____________________________________
1 | Navegar hasta la direccion del login | La web se abre normalmente
2 | Introducir el usuario correcto en su campo | Credenciales introducidos correctamente
3 | Introducir la contraseña incorrecta en el campo contraseña | Credenciales introducidos correctamente
4 | Pulsar boton de login | La web redirrecciona al login otra vez mostrando un mensaje de error indicando que el usuario o la contraseña son incorrectos

### Test case 5.5 _Registro_

__Descripcion:__ Test case para un correcto registro de un nuevo usuario en la web de ASOS

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

Paso | Acción | Resultado esperado
____________________________________
1 | Navegar hasta la direccion del registro | La web se abre normalmente
2 | Introducir la direccion de email en el campo requerido | Credenciales introducidos correctamente
3 | Introducimos los datos de nombre y apellido en los campos requeridos | Datos introducidos sin problemas
4 | Introducimos la contraseña en el campo requerido con al menos 10 caracteres | Credenciales introducidos sin problemas
5 | Introducimos la fecha de nacimiento cumpliendo una fecha que sea mayor de 16 años | Datos introducidos sin problemas
6 | Selecciona el genero en el campo correspondiente | Seleccion sin problema
7 | Pulsar boton JOIN ASOS para enviar el formulario | Registro realizado sin problemas, un mensaje de confirmacion aparece

### Test case 5.6 _Registro_

__Descripcion:__ Comprobar que no se realiza un registro de un formulario con falta de datos

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

Paso | Acción | Resultado esperado
____________________________________
1 | Navegar hasta la direccion del registro | La web se abre normalmente
2 | No introducir nada en el campo de email | Un mensaje aparece pidiendo introducir el correo electronico
3 | No introducir fecha de nacimiento | Un mensaje aparece pidiendo introducir una fecha de nacimiento
4 | Pulsar boton JOIN ASOS para enviar el formulario | El boton no se puede pulsar y no se envia el formulario no produciendose el registro

### Test case 5.7 _Registro_

__Descripcion:__ Comprobar que al rellenar el formulario con datos erroneos no se envia el formulario

__Prerequisitos:__ Acceso a la web de ASOS

__Requisitos para el TC:__ 
	* User: antManCal2019@hotmail.com
	* Contraseña: WcSxYOaAXu2LuWFofzcH
	* URL: https://my.asos.com/identity/login?signin=39519af8cdf61599056b379e178e3605
	
__Pasos para el test:__

Paso | Acción | Resultado esperado
____________________________________
1 | Navegar hasta la direccion del registro | La web se abre normalmente
2 | Introducir una direccion de correo erronea | Un mensaje aparece pidiendo introducir un correo valido
3 | Introducimos los datos de nombre y apellido en los campos requeridos | Datos introducidos sin problemas
4 | Introducimos contraseña incorrecta con menos de 10 caracteres | Un mensaje aparece pidiendo introducir una contraseña de al menos 10 caracteres
5 | Introducir una fecha de nacimiento que sea menor de 16  años | El formulario de registro no permite introducir dicha fecha y un mensaje aparece pidiendo introducir una fecha
6 | Seleccionar genero hombre | Seleccion sin problema
7 | Pulsar boton de JOIN ASOS para enviar el formulario | El boton no se puede pulsar y el formulario no se envia por lo que no se crea ningun nuevo usuario
