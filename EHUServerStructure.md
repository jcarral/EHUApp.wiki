En este apartado se describe la estructura de carpetas utilizada para el desarrollo del servicio.

```
docs
functions
local
src
|- auth
|- config
|- database
|- http
|   |- ehu
db.js
index.js
```

* **Docs:** Directorio con toda la documentación del repositorio.

* **functions:** Directorio con las funciones que se subiran a firebase. Está carpeta se genera automaticamente.

* **local:** Apartado con un servidor de pruebas para testear las funciones http.

* **src:** Carpeta con el contenido principal del servidor. Es aqui donde se implementa todo el código.

## Estructura principal

El contenido del servidor está organizado de forma que cada tipo de disparador tiene su carpeta.

```
src
|- database
|- auth
|- http
|   |- ehu
|   |- middlewares.js
|- db.js
|- index.js
```

* **index.js** Desde aquí se exportan todas las funciones que se publican en el servidor.
* **db.js** Fichero con la clase que encapsula el servicio de firebase y desde la que se trabaja con la base de datos de firebase.  