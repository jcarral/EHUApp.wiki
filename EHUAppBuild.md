A continuación se muestran los pasos que hay que seguir para generar una versión funcional de la aplicación en los dos sistemas operativos.

## Android

Para poder crear una APK funcional de la aplicación se puede hacer de dos maneras, la primera es hacerlo con los certificados necesarios para poder subirla a la Play Store y la segunda sin ellos y con el proposito de utilizarla en modo desarrollo.

### Signed APK

Para generar la APK con todos los certificados se recomienda seguir la [guía de React Native](https://facebook.github.io/react-native/docs/signed-apk-android.html)

### Unsigned APK

El primer paso es generar los ficheros necesarios para Android, para ello ejecutar el siguiente comando:

```
$ npm run eject
```
Vincular todas las librerias utilizadas
```
$ react-native link
```
Añadir libreria para renderizar los iconos en el fichero `android/app/build.graddle`, para eso hay que incluir la siguiente linea en el fichero:
```
apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"
```
A continuación crear la carpeta para los assets

```
$ mkdir android/app/src/main/assets
```

```
$ react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res
```

Por último generar la apk

```
$ cd android
```
```
$ ./gradlew assembleDebug
```
