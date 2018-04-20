# [Introducción - EHUScraping](https://github.com/jcarral/ehu-scraping)

[![Build Status](https://travis-ci.org/jcarral/ehu-scraping.svg?branch=master)](https://travis-ci.org/jcarral/ehu-scraping) [![npm version](https://badge.fury.io/js/ehu-scraping.svg)](https://badge.fury.io/js/ehu-scraping)

---

1. [¿Qué es EHUScraping?]()
2. [¿Para qué sirve EHUScraping?]()
3. [¿Qué problemas resuelve?]()
## ¿Qué es EHUScraping?
Es una librería desarrollada en JavaScript y disponible a través de npm para la obtención de datos de la web de la UPV-EHU. 
EHUScraping funciona a través de peticiones http a la web de a universidad obteniendo el contenido de cada página y extrayendo los datos para generar respuestas normalizadas.

## ¿Para qué sirve EHUScraping ?
La librería esta desarrollada para obtener la siguiente información:
* Grados de los tres campus de la universidad.
* Información básica de cada grado así como sus asignaturas y profesores.
* Información sobre cada asignatura, tanto los horarios como los profesores que la imparten, el contenido, métodos de evaluación, competencias, ...
* Información de los profesores, con sus datos personales públicos y sus horarios de tutorías.

## ¿Qué problemas resuelve?
No existe una API publica para el acceso a los datos de la universidad, la única posibilidad de consulta es mediante la web o herramientas cerradas. Está libreria permite acceder a está información de forma sencilla y libre ya que está disponible para importar a través de la plataforma [npm](https://www.npmjs.com/).

