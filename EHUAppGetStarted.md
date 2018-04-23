1. [Prerrequisitos](#prerrequisitos)
2. [Instalar proyecto](#instalar-proyecto)
3. [Configurar variables](#configurar-variables)

---

## Prerrequisitos

Para empezar a trabajar en el proyecto se requieren tener instaladas una serie de herramientas, sin ellas no es posible trabajar.

* [GIT]()
* [Node]()
* [Expo](https://expo.io/)
* [Emulador android](https://www.genymotion.com/)
* [Emulador iOS](https://developer.apple.com/xcode/) (Solo para Macs)

## Instalar proyecto

Una vez estan todas las dependencias instaladas los pasos para instalar el proyecto son los siguientes. 
(El paso 1 es opcional aunque recomendable si se tiene intención de colaborar).

1. Hacer fork del [repositorio original](https://github.com/jcarral/EHUApp).

2. Clonar el repositorio.
```
git clone https://github.com/jcarral/EHUApp.git
```

3. Instalar dependencias.
```
npm i
```

4. Ejecutar. 
    1. Si se utiliza expo basta con abrir la herramienta, seleccionar abrir un nuevo proyecto apuntando a la ruta donde se encuentra y lanzar el emulador.
    2. Via terminal: 
    ```
    npm run android
    ```
    o
    ```
    npm run ios
    ```

## Configurar variables
El siguiente paso es configurar las variables necesarias para poder ejecutar la aplicación con libertad.
Primero habrá que crear un proyecto nuevo en [Firebase]() ya que la aplicación hace uso de sus servicios y para probarla se necesitan sus credenciales.

Cuando ya se posee una cuenta hay que realizar las siguientes modificaciones:

1. Crear un fichero `config.development.js` en la ruta `/app/config/`. 

2. Añadir las credenciales de firebase de la siguiente forma:

```
const config = require('./config.default');

config.firebase.credentials = {
  apiKey: '**********yOQuAU',
  authDomain: '******.firebaseapp.com',
  databaseURL: 'https://******.firebaseio.com',
  projectId: '******',
  storageBucket: '******.appspot.com',
  messagingSenderId: '123121211',
};
config.firebase.database = 'https://******.firebaseio.com';
module.exports = config;
```

3. Habilitar en firebase la autenticación correo/contraseña que se hace en el apartado Development>Authentication.

Con estos pasos toda la configuración necesaria para empezar a trabajar estará hecha. Ahora solo falta empezar a cargar datos.

