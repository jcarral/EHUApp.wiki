Todo el contenido de la aplicación está organizado dentro de la carpeta `app` donde se organiza en módulos en función del comportamiento.
Para trabajar utilizando la arquitectura flux con la libreria redux cada uno de estos módulo es el responsable de su reducer y acciones. Es por ello que un módulo con componentes tendra los siguientes ficheros:

```
nombre.actions.js
nombre.reducer.js
nombre.types.js
```
---
```
app
|- admin
|   |- screens
|- assests
|- auth
|   |- screens
|- calendar
|   |- screens
|- components
|- config
|- degree
|   |- screens
|- lib
|- locale
|   |- languages
|- search
|   |- screens
|- settings
|   |- screens
|- subject
|   |- screens
|- teacher
|   |- screens
|- user
|   |- screens
```

* **admin:** Este módulo es el controla el comportamiento de las vistas del administrador. La página principal, el calendario y la lista de fechas.

* **assets:** Directorio donde se almacena el contenido como imágenes o estilos.

* **auth:** Módulo que gestiona todo lo relacionado con la autenticación del usuario. Desde las ventanas de registro e inicio de sesión hasta el _SplashScreen_.

* **calendar:** Apartado donde se gestiona todo lo relacionado con los calendarios, desde cargar las fechas hasta visualizarlos para el usuario.

* **components:** Sección donde se almacenan todos los componentes reutilizables.

* **config:** Directorio donde se guardan los ficheros responsables de la configuración de la aplicación.
```
config
|- colors.js // Objeto con los colores de la aplicación.
|- config.default.js
|- config.development.js
|- index.js
|- index.reducer.js
|- routes.js
|- store.js

```
* **degree:** Modulo responsable de las vistas de los grados y sus acciones.

* **lib:** Directorio donde se guardan todos los ficheros con funciones reutilizables.

* **locale:** Directorio para almacenar todo lo relacionado con la traducción de la aplicación.

* **search:** Módulo que gestiona la busqueda de elementos.

* **settings:** Módulo para las vistas y acciones de los ajustes del usuario en la aplicación.

* **subject:** Carpeta donde se guardan todas las vistas de asignatura.

* **teacher:** Módulo para la gestión de los profesores.

* **user:** Módulo para el perfil del usuario en la aplicación.

