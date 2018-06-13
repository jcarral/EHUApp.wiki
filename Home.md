<p align="center">
  <img src = "https://i.imgur.com/86Ul6MD.png" width=200 height=200>
</p>

---

1. [¿Qué es EHUCalendarGenerator?](#qué-es-ehuapp)
2. [¿Para qué sirve?](#para-qué-sirve)
3. [¿Qué problema resuelve?](#qué-problema-resuelve)
4. [¿Cómo está diseñado?](#cómo-está-diseñado)


## ¿Qué es EHUCalendarGenerator?
Es un servicio gratuito para la gestión de información de la universidad de la UPV-EHU.

## ¿Para qué sirve?
La funcionalidad principal de este servicio es la de ofrecer al estudiante una alternativa para la gestión de horarios y la consulta de información de la universidad.

## ¿Qué problema resuelve?
La universidad ofrece diferentes alternativas para la consulta de sus horarios, mediante su web, la plataforma gaur o a través de la herramienta WebUntis. Todas estás opciones cumplen con las necesidades más básicas pero son utilidades que están sujetas a las modificaciones que realice la universidad.
EHUCalendarGenerator además de cumplir con los requisitos funcionales básicos también permite que se involucre a la comunidad de estudiantes para la mejora del servicio.

## ¿Cómo está diseñado?

El servicio está dividido en tres paquetes desarrollados de forma independiente pero relacionados entre si.

* **EHUScraping**: Librería pública para la extracción de datos de la web de la universidad.
  * [Repositorio](https://github.com/jcarral/ehu-scraping)
  * [Wiki](ScrapingHome)
* **EHUServer**: Lado del servidor donde se ejecuta toda la lógica de negocio.
  * [Repositorio](https://github.com/jcarral/EHUServer)
  * [Wiki](EHUServerHome)
* **EHUApp**: Cliente móvil disponible para las principales plataformas.
  * [Repositorio](https://github.com/jcarral/EHUApp)
  * [Wiki](EHUAppHome)

Todos los módulo son de código abierto y disponibles a través de sus repositorios de github.

Se ofrece información más detallada sobre este aspecto en la seccion [arquitectura](arquitectura) de la wiki.
