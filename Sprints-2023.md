# SPRINTS
En esta sección se lleva el registro de los sprints del proyecto, en la cual se detallaran los objetivos y tareas a realizar.

## SPRINT 0
Fecha Inicio = 10/04/2023 -  Fecha de Fin = 21/04/2023

--> revisar las Notas del Proyecto Final https://acceso.ispc.edu.ar/mod/book/view.php?id=47053

Se les solicitará el proyecto que han trabajado y aplicado todos los contenidos dados en el módulo de la cursada previa (HTML5, CSS3, BOOTSTRAP, JAVASCRIPT) para extraer recursos necesarios y asi continuar desde ese punto con las nuevas solicitudes.

La “consultora ISPC”, solicita  en esta oportunidad, incorporar un módulo de e-commerce para comercializar sus productos y/o servicios online.

### Antes de comenzar
* Definir Scrum Master inicial y registrarse cada integrante faltante dentro del repositorio a trabajar. 
* Revisar documentación IEEE830 si está completa y retomar desde allí para esta nueva etapa seguir documentando los avances.
* Revisar la estructura web Semántica, responsive (RWD)
* Pasos a seguir de acuerdo a las Fases del Ciclo de Vida de un Software:

### ANÁLISIS
1. Dfinir requerimientos para el nuevo módulo a desarrollar e-commerce (colocarlos en el Product Backlog del Project), a su vez revisar si han cumplimentado todos los requerimientos previos, realizando mejoras del mismo
2. Plantear Historias de Usuarios y Tareas dependientes de las US para incorporarlas en el repositorio remoto GitHub. (Issues y Milestones) - Tener en cuenta la redacción adecuada para las US y nomenclatura, ej “#US01 Como usuario quiero ingresar al carrito para poder comprar”  
3. Definir tareas dentro de las Historias de Usuario (GITHUB) ej dentro de las ISSUES  #TK01 revisar IEEE830.

**NOTA ACLARATORIA:** El documento a enviar con lo solicitado en el modelo, además ya ir trabajando en el repo con los puntos del Análisis para que podamos avanzar con tiempo comodos.

## SPRINT 1
Fecha Inicio = 24/04/2023 -  Fecha de Fin = 05/05/2023

### Tareas:

**FRONTEND**
* Convertir los archivos .html del proyecto previo, en una SPA en Angular con módulos (Layouts/Shared y Pages son un ejemplo) con sus components correspondientes. (HOME, REGISTRO, LOGIN, DASHBOARD)
* Crear módulos y componentes para la tienda virtual o ecommerce. (PRODUCTO o SERVICIOS, PRODUCTO INDIVIDUAL, COMPRA).
* Incorporar la navegabilidad de la aplicación mediante Routing con Angular.

**BACKEND**

Subir en la carpeta documentación las tablas actualizadas de la base de datos:
* Diseño conceptual al que ya hemos visto como DER: Diagrama Entidad-Relación.
* Diseño Lógico que consta de la Normalización y el Modelo Relacional.
* Diseño Físico que es el script legible de la DB en MySQL.
* Crear un Diagrama de Clases y Casos de Uso para facilitar el modelado en POO.

**GESTIÓN DE PROYECTO**

* Subir al repo grupal en GitHub, mediante comandos GIT desde el local, pueden crearla en una branch por desarrollador para que cada uno tenga una copia, o directamente crear una branch FEATURE, para actualizar los cambios que no se encuentran aún en condiciones de incorporarse a la branch DEVELOP.
* En GitHub, mediante la sección WIKI deben reflejar los avances individuales y de equipo en relación a Scrum (Ceremonias, roles, historias de usuarios, etc). 
* Actualizar IEEE830.

Tener en cuenta:
* “FEATURE” son las branchs en las que se trabaja la mayor parte del tiempo. Cuando no se utilizan más se borran.
* “DEVELOP" es la branch donde se mantiene la versión de desarrollo más estable y reciente. La que es candidata para pasar a ser la principal (MAIN).
* La branch “MAIN” o “MASTER” es la que suele usarse para mantener las versiones estables (productivas) de nuestros proyectos. Listas para salir a producción.

## SPRINT 2
Fecha Inicio = 08/05/2023 -  Fecha de Fin = 21/05/2023

### Tareas:
**Frontend**

El goal de este sprint es construir un frontend dinámico. Por ello, se requiere crear servicios que provean los datos a los componentes. Para lograrlo, los servicios deben  consumir una API Rest de prueba (Ej. https://www.npmjs.com/package/json-server).

Se requiere:

* Crear servicios que consuman un API Rest de prueba. Para realizar las peticiones http, utilizar el servicio de HttpClient. 
* Inyectar a los componentes los correspondientes servicios a fin de que los componentes puedan acceder a los datos y mostrarlos en pantalla. Incluye enlace de datos (Data binding).
* Incorporar la programación reactiva (asincrónica) mediante observables para la comunicación entre servicios y componentes.

**Backend**

 * Establecer el modelo de base de datos del primer sprint en Django usando clases.
 * Establecer el sistema de usuarios en Django-Admin (registro, login y roles)
 * Crear un ABM de productos/servicios utilizando el panel de control de Django.

## SPRINT 3
Fecha Inicio = 21/05/2023 -  Fecha de Fin = 04/06/2023

### Tareas:
**Frontend:**

Incorporar formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones. 

Diseño de los formularios:
* Deberán estar conformados por input types acorde al dato que se va a ingresar (https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
* Deberán informar al usuario mediante mensajes personalizados (Validaciones)
* Deberán respetar los colores semánticos que propone Bootstrap, https://getbootstrap.com/docs/5.0/utilities/borders/ Por ej. 

    <span class="border border-success"></span>
    <span class="border border-danger"></span>

    * Conexión con el backend para el registro e inicio de sesión.
    * Conexión con backend para almacenar los datos de los productos/servicios y detalles de producto/servicios en la DB a través del modelo en Django.
    * Opcional: Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. Ej. para acceder al tablero de control o bien, para acceder al registro de productos/servicios.

**Backend**

Definición de la Api Rest y los endpoints necesarios para las funcionalidades de:

* Registro de usuarios.
* Login de usuarios.
* Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
* Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd según proyecto: 
* El rol ADMIN pueda ver la lista de usuarios registrados y el listado de los productos/servicios/suscripción según corresponda.
* El rol USUARIO registrado solo que pueda ver su Dashboard para editar su perfil.
*Los datos serán consumidos desde la Base de datos MySQL.*

*OPCIONAL: Token validación del login con JWT.*

**GESTION DE PROYECTO**

Subir al repo grupal en GitHub, mediante comandos GIT desde el local, pueden crearla en una branch por desarrollador para que cada uno tenga una copia, o directamente crear una branch FEATURE, para actualizar los cambios que no se encuentran aún en condiciones de incorporarse a la branch DEVELOP.

En GitHub, mediante la sección WIKI deben reflejar los avances individuales y de equipo en relación a Scrum (Ceremonias, roles, historias de usuarios, etc). Actualizar IEEE830.

* “FEATURE” son las branchs en las que se trabaja la mayor parte del tiempo. Cuando no se utilizan más se borran.
* “DEVELOP" es la branch donde se mantiene la versión de desarrollo más estable y reciente. La que es candidata para pasar a ser la principal (MAIN).
* La branch “MAIN” o “MASTER” es la que suele usarse para mantener las versiones estables (productivas) de nuestros proyectos. Listas para salir a producción. Se supone que en cada cierre de Sprint, queda lo solicitado en esa condición, por lo que:
Para el cierre de cada SPRINT si deberá realizarse un MERGE a la rama MAIN/MASTER como constancia que está completo dicho Sprint para la Review (en producción)***

Estas son algunas CONVENCIONES más usadas para trabajar con branchs en proyectos de desarrollo de software.

*** NOTA: para agilizar la vista del proyecto y simular una presentación de una "Demo" será necesario que el grupo completo realice una presentación del producto (MVP) con las funcionalidades incorporadas hasta el momento del cierre de Sprint.

## SPRINT 4
Fecha Inicio = 05/06/2023 -  Fecha de Fin = 18/06/2023

### Tareas:
Requerimientos  Incremento del producto:
Funcionalidades completas (front + back integrado)

Tablero de control para usuarios: Mostrar catálogo (mínimo 3 productos o servicios o suscripción). Seleccionar para comprar. Simular Pago con API Mercado Pago o similar https://www.mercadopago.com.ar/developers/es/docs#online-payments
Tablero de control administrador CRUD básico funcional de producto y cliente.
Actualizar documentación IEEE830 - tablero Kanban (project) y Wiki.
Actualizado todo el proyecto en GitHub como respaldo. 
Demo final en video con participación de todo el equipo describiendo todas las funcionalidades. (quien no explique en el mismo alguna de las funcionalidades/código/gestión del proyecto, no será tenido en cuenta para calificación).
OPCIONAL: Sitio publicado en Servidor.

**GESTION DE PROYECTO**

Subir al repo grupal en GitHub, mediante comandos GIT desde el local, pueden crearla en una branch por desarrollador para que cada uno tenga una copia, o directamente crear una branch FEATURE, para actualizar los cambios que no se encuentran aún en condiciones de incorporarse a la branch DEVELOP.

En GitHub, mediante la sección WIKI deben reflejar los avances individuales y de equipo en relación a Scrum (Ceremonias, roles, historias de usuarios, etc). Actualizar IEEE830.

* “FEATURE” son las branchs en las que se trabaja la mayor parte del tiempo. Cuando no se utilizan más se borran.
* “DEVELOP" es la branch donde se mantiene la versión de desarrollo más estable y reciente. La que es candidata para pasar a ser la principal (MAIN).
* La branch “MAIN” o “MASTER” es la que suele usarse para mantener las versiones estables (productivas) de nuestros proyectos. Listas para salir a producción. Se supone que en cada cierre de Sprint, queda lo solicitado en esa condición, por lo que:
Para el cierre de cada SPRINT si deberá realizarse un MERGE a la rama MAIN/MASTER como constancia que está completo dicho Sprint para la Review (en producción)***

Estas son algunas CONVENCIONES más usadas para trabajar con branchs en proyectos de desarrollo de software.

*** NOTA: para agilizar la vista del proyecto y simular una presentación de una "Demo" será necesario que el grupo completo realice una presentación del producto final con las funcionalidades incorporadas hasta el momento del cierre de Sprint.

