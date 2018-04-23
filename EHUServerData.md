Esta sección describe la estructura de datos de la aplicación. El contenido está almacenado en un objeto JSON dividido en nodos.

1. [EHU](ehu)
    1. [Subjects]()
        1. [Summary]()
        2. [Schedule]()
        3. [Detail]()
    2. [Teachers]()
    3. [Grades]()
        1. [Subjects]()
        2. [Teachers]()
    4. [Search]()
    5. [Calendars]()
2. [Users]()
    1. [Data]()
    2. [Schedule y Teachers]()
    3. [Role]()
```
root
|- ehu
|- users
|- subscriptions
```

## 1. EHU

En este nodo se almacenan todos los datos obtenidos de la página web de la universidad. 

```
ehu
|- subjects
|- teachers
|- grades
|- search
|- calendars
```

### 1.1 **Subjects:** 
Lista con todas las asignaturas de la universidad. Es un gran objeto clave-valor donde la clave está formada por `CODIGOGRADO_CODIGOGRADO`.

```
25972_GINFOR20
25039_GINFOR20
|- detail
|- schedule
|- summary
```

Cada asignatura tiene tres apartados:
#### 1.1.1 **Summary**
Resumen de la asignatura.

```
25039_GINFOR20
|- summary
|   |- code
|   |- course
|   |- credits
|   |- departament
|   |- grade
|   |- href
|   |- name
|   |- school
|   |- teachers
|   |- year
|- schedule
|- detail
```

#### 1.1.2 **Schedule** 
Horario de la asignatura.

```
25972_GINFOR20
25039_GINFOR20
|- detail
|- schedule
|   |- groups
|       |- 0
|       |- 1
|           |- code
|           |- schedule
|           |- teachers
|- summary
```

#### 1.1.3 **Detail** 
Información detallada de la guía docente de la asignatura.

```
25972_GINFOR20
25039_GINFOR20
|- summary
|- schedule
|- detail
|   |– bibliography
|   |– competences
|   |– content
|   |– course
|   |– description
|   |– grade
|   |– name
|   |– observation
|   |– ordinary_announcement
|   |– extraordinary_announcement
|   |– school
|   |– year
```

### 1.2 **Teachers**
Lista de profesores de la universidad. Se trata de un objeto donde la clave está formada con el codigo del prodesor y el de la asignatura en la que imparte clase, `CODIGPROFESOR_CODIGOGRADO`.

```
1496_GINFOR20
1570_GINFOR20
|- area
|- category
|- departament
|- email
|- href
|- name
|- schedule
|   |- 0
|   |- 1
|       |- date-end
|       |- date-start
|       |- place
```

### 1.3 **Grades**
Lista con los grados de la universidad divididos por el campus al que pertenece y el codigo de la escuela.
```
grades
|- BI
|- AR
|- GI
|   |- 226
|       |- GINFOR20
```

Cada grado esta compuesto por la información detallada, las asignaturas y profesores de los que está compuesto.

```
GINFOR20
|- data
|   |- contact
|   |- href
|   |- minimun-grade
|   |- name
|   |- summary
|- subjects
|   |- 25039: Nombre de la asignatura
|   |- 26701: Nombre de la asignatura
|   |- ...
|- teachers
|   |- 1496: Nombre del profesor
|   |- 1980: Nombre del profesor
|   |- ...
```

### 1.3.1 Subjects
Objeto con todas las asignaturas del grado, la clave indica el codigo de la asignatura y el valor el nombre.

### 1.3.2 Teachers
Objeto con todos los profesores donde la clave es el codigo del profesor y el valor el nombre de este.

## 1.4 Searchs
Este node almacena el resumen de los datos para realizar las búsquedas de forma más ágil sin la necesidad de acceder a nodos más profundos.

```
search
|- grades
|- subjects
|- teachers
```
## 1.5 Calendars

Este nodo guarda los calendarios de todos los grados y el de la universidad global.
```
calendars
|- ehu
|- GINFOR20
|   |- holidays
|   |- weekStart
|- ...
```

Cada calendario esta compuesto por fechas de vacaciones o por fechas de inicio de semana que indican a que dia corresponde cada número de la semana.
Una fecha está compuesta por los siguientes atributos:
```
id
|- dateString: "2018-11-02"
|- day: 2
|- month: 11 //[1-12]
|- timeStamp:  134123413
|- year: 2019
```

## 2. Users
En el nodo usuarios se almacena toda la información del perfil del usuario. Este nodo se genera automaticamente cuando el estudiante crea su cuenta ya que se ejecuta una de las funciones gracias al servicio `Auth triggers`.

```
users
|- id1
|- id2
|   |- data
|   |- role
|   |- subjects
|   |- teachers
|- ...
```

Un usuario está compuesto por un objeto con sus datos públicos, otros dos con las subscripciones de profesores o asignaturas y por un atributo con el rol.

### 2.1 Data

```
data
|- birthdate
|- displayName
|- email
|- gender
```

### 2.2 Subjects y Teachers

Estos dos objetos estan compuestos por los profesores y asignaturas a las que está subscrito el estudiante. La clave de los atributos esta formada por el codigo de la asignatura o prefesor y el del grado, `CODIGO_CODIGOGRADO`.

```
id
|- subjects
|   |- 26009_GINFOR20: Nombre
|   |- ...
|- teachers
|   |- 1496_GINFOR20: Nombre del profesor
|   |- ...
```

### 2.3 Role

Cada usuario de la aplicación tiene un rol asignado que determina el grado de autorización que tiene. Por defecto, cuando un usuario se registra tiene el rol `regular`, además existe otro tipo de usuarios que son los que poseen el rol `administrador` que tienen acceso a todas las funcionalidades de la aplicación.

```
id2
|- data
|- role: 'regular'
|- subjects
|- teachers
```