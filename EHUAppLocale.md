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
