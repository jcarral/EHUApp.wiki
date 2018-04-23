En esta aplicación toman parte tres tipos de actores: Usuarios anónimos, Usuarios registrados y Administradores.

---

## Anónimos:

<p align="center">
  <img src="https://i.imgur.com/FFMKR8K.png" height=300/>
</p>

* **Iniciar sesión** El usuario puede iniciar sesión utilizando su correo electrónico y contraseña.

* **Registro** El usuario se registra proporcionando un correo electronico, contraseña y nombre. En caso de éxito se inicia sesión automaticamente.

* **Recuperar contraseña** El usuario puede recuperar su contraseña introduciendo su correo electrónico al que se le envía un mensaje para recuperar sus credenciales.

## Registrados:

<p align="center">
  <img src="https://i.imgur.com/XN3EwB5.png" height=500/>
</p>

* **Cerrar Sesión** El estudiante, tras hacer click en el boton de la página inicial, cierra la sesión. Se borran los datos del almacenamiento local.
* **Realizar búsqueda** El estudiante selecciona el tipo de búsqueda que desea realizar, por decto es de grados, introduce el texto que desea buscar y se muestra una lista con las posibles coincidencias.

* **Ver ficha** El estudiante, tras realizar la búsqueda, selecciona un elemento (profesor, grado o asignatura) y se muestra la ficha detallada con la información del elemento seleccionado.

* **Ver perfil** El estudiante, tras abrir la aplicación o iniciar sesión, navega automaticamente a su vista del perfil.

* **Editar perfil** El estudiante, introduce los datos que desea modificar y hace click sobre el boton de confirmación. Navega automaticamente a la ventana de inicio.

* **Cambiar contraseña** El estudiante introduce la contraseña vieja y una nueva. Si la antigua es correcta y la nueva cumple con los requisitos de seguridad mínimos se modifica la contraseña y se le envía a la ventana de inicio.

* **Seguir/Dejar de seguir asignatura** El estudiante cuando está sobre la ficha de perfil de una asignatura hace click sobre el boton para seguir o dejar de seguir. Si se va a seguir se le pregunta sobre el grupo al que pertenece.

* **Seguir/Dejar de seguir profesor** El estudiante hace click para seguir o dejar de seguir al profesor, si el proceso se cumple con éxito se cambia el icono del boton.

* **Ver subscripriones** El estudiante accede desde el perfil a su lista de subscriones. Se muestra una lista de asignaturas y profesores.

* **Ver calendario** El estudiante accede a la ventana del calendario. Hace click para cargar el calendario y se le muestra un horario con todas las asignaturas a las que está suscrito.

* **Cambiar idioma** El estudiante selecciona el nuevo idioma. Se recarga la aplicación los menús en el nuevo idioma.

## Administradores:

<p align="center">
  <img src="https://i.imgur.com/Dl1fVJD.png" height=300/>
</p>

La figura del administrador hereda todas las funcionalidades del usuario registrado.

* **Cargar datos** El administrador selecciona un grado que desea actualizar. 

* **Añadir evento del calendario**: El administrador selecciona el calendario del grado, el tipo de fecha que quiere añadir (Vacaciones o Inicio de semana) y el motivo de esta, hace click sobre el día que desea añadir el evento. Se le pregunta si está seguro y en caso afirmativo se añade una fecha al calendario del grado.

* **Ver listado de eventos** El administrador desde la ventana de calendarios navega hasta el listado de eventos donde se le muestra una lista con todas las fechas que tienen algún evento para el calendario seleccionado.

* **Eliminar evento del calendario** Desde la lista de eventos, el administrador selecciona una y se le pregunta si está seguro de que desea borrar ese evento. En caso afirmativo se elimina del calendario.