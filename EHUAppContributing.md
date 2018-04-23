1. [Requisitos](#requisitos)
2. [¿Cómo empezar?](#cómo-empezar)
3. [Reportar un error](#reportar-un-error)
4. [Proponer una nueva funcionalidad](#proponer-una-nueva-funcionalidad)
5. [Versiones](#versiones)
6. [Travis](#travis)
7. [Estándar de código](#estándar-de-código)
8. [Lista de etiquetas](#listado-de-etiquetas)
9. [Añadir un idioma](#añadir-un-idioma)

## Requisitos

- Cualquier propuesta de mejora, notificación de error o sugerencia de cambio se debe realizar a través de los canales de comunicación establecidos.
Para este proyecto se utilizan los _issues_ de GitHub.
- Se debe seguir el [código de conducta](codeofconduct), cualquier petición que incumpla este código se rechazará inmediatamente.

## ¿Cómo empezar?

1. Crea un _fork_ del repositorio original.

2. Crea un _branch_ con un nombre descriptivo.

3. Añadir tests. (Si se requieren)

4. Impleméntalo !

5. Comprueba que pasa las pruebas.

6. Asegurate de seguir la guía de estilos.

7. Haz _commit_ de los cambios.
    - Para los commits utiliza uno de los siguientes prefijos en el mensaje.
    ```
    [FEATURE nombre_de_la_funcionalidad]
    [DOCS]
    [BUG]
    ```

8. Realiza un _pull request_
    - En este punto debes asegurarte de que la rama master está actualizada con el repositorio original.
    - Haz _PR_ desde tu rama a la rama master del proyecto original.

9. Manten actualizada tu _PR_

10. Fusionar el _PR_ (Solo responsables)

11. Actualizar la versión. (Solo responsables)

12. Lanzar una versión. (Solo responsables)

## Reportar un error

Si has encontrado alguna vulnerabilidad de la seguridad, por favor, no la publiques. Ponte en contacto a través del correo electrónico: <jcarral002@ikasle.ehu.eus>

Si se trata de un bug que no pone en riesgo la seguridad sigue los siguientes pasos:

1. Comprueba que ese error no ha sido notificado antes.

2. Abre un nuevo _issue_ utilizando la plantilla que se te propone.

3. Responde a las siguientes preguntas:
    - ¿ Cual es el comportamiento ?
    - ¿ Qué debería hacer realmente ?
    - ¿ Qué pasos he seguido para llegar a ese punto ?
    - ¿ Sobre que SO o máquina he realizado la prueba ?

4. Añade cualquier tipo de prueba para facilitar la búsqueda de una solución.


## Proponer una nueva funcionalidad

De la misma forma que a la hora de reportar un error se deben seguir unos pasos.

1. Comprobar que no es una propuesta de mejora ya realizada.

2. Abrir un nuevo _issue_ utilizando la plantilla para mejoras que se proporciona.

3. Responder a las siguientes preguntas:
    - ¿ Qué debe hacer la mejora ?
    - ¿ Por que debería implementarse ?
    - ¿ Cómo debería hacerse ?

4. Añade cualquier tipo de material que ayude a entender la propuesta. (Imagenes o enlaces a recursos).

## Versiones

Todos los módulos siguen el módelo de versiones [semver](https://semver.org/).

Este convenio determina tres tipos de cambios:
- **Major:** Modificación que no es compatible con versiones anteriores del código.
- **Minor:** Cuando se añade alguna nueva característica o se realiza algún cambio sin dejar de ser compatible con una versión anterior.
- **Patch:** Correciones que siguen siendo compatibles.

Cuando se realiza una de estas modificaciones se incrementa en uno el número correspondiente al tipo de version.

```
MAJOR.MINOR.PATCH
```

## Travis
Para todos los proyectos se utiliza el servicio de integración continua [Travis CI](https://travis-ci.org/).

Con través se comprueba la validez del código, comprobando que funciona correctamente, sigue el estandar de código y pasa todos los tests.

## Estándar de código

Todos los proyectos tienen dos ficheros para el estilo del código. El primero, el `.editorconfig` donde se establecen las siguientes normas:

- Se utiliza el espacion para tabular.
- Cada tabulación será de dos espacios de tamaño.
- La codificación del texto es utf-8
- Todos los ficheros terminan con una línea en blanco.

Además y dado que todos los paquetes están desarrollados utilizando JavaScript se utiliza una herramienta _lint_ para realizar un análisis estático del código.

Para ello el segundo fichero que hay en todos los repositorios `.eslintrc.json` establece una serie de propiedades a seguir a la hora de escribir el código.

Todos siguen el estandar propuesto por [AirBnB](https://github.com/airbnb/javascript) aunque en cada uno de ellos se añaden ciertas excepciones ya que son entornos completamente diferentes. 

## Listado de etiquetas

Cuando se abre una nueva _issue_ se le añaden una serie de etiquetas en función del contenido. En la siguiente tabla se pueden ver todas junto a su descripción.

| Nombre | Descripción |
| ------ | ------------|
| 🐛 bug | Notificación de error |
| ❌ duplicate | Issue repetida |
| 🙋🏼‍♀️ feature | Nueva funcionalidad |
| 👶🏼 good first issue | Ejemplo de una buena _issue_ |
| 🙏🏼 help wanted | Petición de ayuda |
| ⚠️ invalid | _Issue_ incorrecta |
| 🧐 question | Pregunta sobre el proyecto |
| 🏳️ translation | Issue relacionada con la traducción |

## Añadir un idioma

Para poder añadir un idioma a la aplicación se deben seguir los siguientes pasos.

1. Comprobar si el idioma está implementado o hay un _issue_ abierto.

2. Abrir un _issue_ para discutir el tema.

3. Si no hay inconveniente en ello, descargar proyecto y empezar a desarrollar.

4. Ir a `app/locale/languages/` y crear un fichero con el código [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) correspondiente.

```
eu.js // Para euskera
en.js // Para inglés
fr.js // Para francés.
```

5. Copiar el contenido del fichero `app/locale/languages/en.js` y traducir los strings.

6. Importar el fichero traducido en `app/locale/languages/index.js`.

7. Importar el fichero y añadir a la lista de traducciones en `app/locale/index.js``

```
import {
  es,
  en,
  // <==  Importar aqui
} from './languages';

I18n.fallbacks = true;
I18n.defaultLocale = common.defaultLocale;

I18n.translations = {
  es,
  en,
  // <== Añadir aqui 
};
```

8. Añadir el nuevo idioma a la lista para poder modificarlo. Para ello hay que añadir un objeto en el _array_ que hay en `app/settings/language-settings.js`. Este objeto debe tener la siguiente estructura:

```
 {
    code: 'es', 
    emojiCode: ':flag-es:',
    name: 'Español',
  },
```
* code: Código ISO 639
* emojiCode: Código de la bandera que se va a mostrar. Se puede consultar [aquí](), si no esta disponible usar `:waving-flag:`.
* name: Nombre del idioma que se va a mostrar en la configuración.

9. Comprobar que funciona todo correctamente.

10. Abrir un pull request para añadir el idioma referenciando al _issue_ que se ha abierto.