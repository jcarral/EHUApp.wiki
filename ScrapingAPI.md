Este apartado documenta describe todo lo relacionado con el uso de la libreria.

1. [Instalacion](#instalación)
2. [Uso](#uso)
3. [Lista de funciones](#lista-de-funciones)

---

## Instalación

Se puede utilizar un gestor de paquetes como [npm](https://www.npmjs.com/) o [yarn](https://yarnpkg.com/en/), la versión zip también está disponible.

```
npm i --save ehu-scraping
```
```
yarn add ehu-scraping
```

## Uso

Una vez instalada la librería hay que importarla en el proyecto.
```javascript
import {University, Degree } from 'ehu-scraping';
const { University } = require('ehu-scraping');
```

Luego, basta con utilizar las funciones de los objetos que se han importado. Para más información visitar la documentación extendida.

```javascript
// Lista de grados del campus de Bizkaia
const listaDeGrados = University.getDegreesList({campus: 'BI'}); 

//Asignaturas de la carrera de informatica de la FISS
const gradoInformatica = new Degree('GINFOR20');
const asignaturasInfor = gradoInformatica.getSubjects(); 
```

## Lista de funciones

La lista de funciones disponibles es la siguiente, para más información acceder a la información detallada.

- [University](ScrapingUniversity#university)
	- [static getDegreesList([data])](ScrapingUniversity#static-getdegreeslistdata--promise)
	- [static getCampus()](ScrapingUniversity#static-getcampus--object)
	- [static getDegreesUrl()](ScrapingUniversity#static-getdegreesurl--string)
- [Degree](ScrapingDegree.md#degree)
	- [getSummary()](ScrapingDegree#getsummary--promise)
	- [getSubjects([course])](ScrapingDegree#getsubjectscourse--promise)
	- [getTeachers()](ScrapingDegree#getteachers--promise)
	- [getURL()](ScrapingDegree#static-geturl--string)
	- [static getName(code)](ScrapingDegree#static-getnamecode--string)
	- [static getCode(codeName)](ScrapingDegree#static-getcodename--string)
	- [code](ScrapingDegree#code--string)
	- [school](ScrapingDegree#school--string)
- [Subject](ScrapingSubject#subject)
	- [getSummary()](ScrapingSubject#getsummary--promise)
	- [getDetail()](ScrapingSubject#getdetail--promise)
	- [getSchedule()](ScrapingSubject#getschedule--promise)
	- [subject](ScrapingSubject#subject--string)
	- [school](ScrapingSubject#school--string)
	- [degree](ScrapingSubject#degree--string)
	- [course](ScrapingSubject#course--string)
- [Teacher](ScrapingTeacher#teacher)
	- [getTutorships()](ScrapingTeacher#gettutorships--promise)
	- [id](ScrapingTeacher#id--string)
	- [degree](ScrapingTeacher#degree--string)