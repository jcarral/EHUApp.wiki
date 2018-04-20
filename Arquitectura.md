El siguiente gráfico muestra la arquitectura del servicio.

<p align="center">
  <img src = "https://i.imgur.com/ieTmin4.png" />
</p>

La aplicación está dividida en tres módulos: librería scraping, servidor y cliente móvil.

## [1. Librería Scraping](ScrapingHome)

La librería de scraping, ofrece una serie de funciones para obtener la información sobre la UPV-EHU. Es la responsable de acceder a la web y normalizar los datos.

## [2. Servidor](EHUServerHome)

El servidor implementado utilizando el stack de servicios de firebase es el responsables de las siguientes funciones:

- Utilizar la librería de scraping para obtener los datos de la universidad.
- Almacenar los datos.
- Proporcionar, a través de su api de funciones, la lógica de negocio.
- Gestionar los usuarios del cliente.

## [3. Cliente móvil](EHUAppHome)

El cliente móvil está desarrollado de forma híbrida generándose aplicaciones nátivas para Android e iOS.

Este módulo hace uso de las funciones del servidor y de los servicios de Firebase (Auth, Database) para proporcionar al usuario de una interfaz gráfica que le permite gestionar y consultar los horarios de la universidad.