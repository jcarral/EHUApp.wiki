
1. [Prerrequisitos](#prerrequisitos)
2. [Instalación](#instalacion)
3. [Configuración](#configuración)
4. [Generar código](#generar-código)
5. [Despliegue](#despliegue)

--- 

## Prerrequisitos

Las siguientes herramientas son necesarias para trabajar en el proyecto:

* [Node]()
* [NPM]() o [Yarn]()
* [Babel]()
* [Firebase tools](https://firebase.google.com/docs/cli/?hl=es-419)

## Instalación

1. Clonar el proyecto. Es recomendable hacer fork del proyecto si se desea colaborar en el proyecto.

```
$ git clone https://github.com/jcarral/EHUApp-server.git
```

2. Instalar las dependencias.

```
$ npm i
o
$ yarn
```

## Configuración

Para trabajar en el proyecto se deben configurar las variables de forma que se pueda acceder a todos los servicios.

Para configurar firebase, se debe crear el fichero `config.production.js` en la ruta `src/config/`.
En él se añaden las credenciales obtenidas desde la web de firebase.

```javascript

config.firebase.credentials = {
	"type": "service_account",
	"project_id": "*****",
	"private_key_id": "*******68",
	"private_key": "-----BEGIN PRIVATE KEY-----sdadF-----END PRIVATE KEY-----\n",
	"client_email": "****6@***.iam.gserviceaccount.com",
	"client_id": "10323Q42342314",
	"auth_uri": "https://accounts.google.com/o/oauth2/auth",
	"token_uri": "https://accounts.google.com/o/oauth2/token",
	"auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
	"client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/--------0.iam.gserviceaccount.com"
};

config.firebase.database = 'https://******.firebaseio.com';

module.exports = config;
```

## Generar código

Para preparar el proyecto a la hora de ser desplegado en firebase hay que compilar el código que está implementado con la última versión de EcmaScript a una versión que acepte firebase.

Para ello es necesario tener babel instalado en nuestra máquina.

Se debe ejecutar el siguiente comando:

```
$ npm run build
```

Si el código está bien y no hay errores se creará una carpeta `/functions` con la versión lista para desplegar.

## Despliegue

Para desplegar las funciones se puede hacer de varias formas, subir todas al mismo tiempo o solo la función que se ha modificado.

```
firebase --deploy only functions // Todas a la vez

firebase --deploy only functions:nombreDeLaFuncion // Solo la última función modificada
```