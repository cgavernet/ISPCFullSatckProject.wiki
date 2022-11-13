# SPRINTS

## SPRINT 0
**Fecha Inicio**: 17/09/2022 -
**Fecha de Fin**: 03/10/2022

### OBJETIVOS
* Definir requerimientos que dejarán reflejados en el IEEE830
* Plantear Historias de Usuarios y Tareas dependientes de las US para incorporarlas en el repositorio remoto GitHub (Issues y Milestones)
* Definir tareas dentro de las Historias de Usuarios

### TAREAS
* Registrar la Especificación de Requerimientos mediante la documentación IEEE830 (subirlo en una carpeta de GitHub en la rama main)
* Crear un Project estilo Kanban con incorporación de Historias de Usuarios, tareas e incidencias
* Idea de mapa del Sitio
* Llevar registro de meetings y toda la información necesaria dentro de esta Wiki.

## SPRINT 1
**Fecha Inicio**: 03/10/2022 -
**Fecha de Fin**: 17/10/2022

### OBJETIVOS
* Frontend:
  * Producción de una web del PROYECTO aprobado (mínimo 3 páginas, ej index.html, registro.html, login.html) con estructura HTML, semántica y estilos CSS. (No es plantilla mockup, ni imagen)
  * Validar Navegabilidad - Links funcionales. Responsive
  * Aplicar BOOTSTRAP
* Backend:
  * Modelado de DB. DER, Modelo Relacional.
    * En primer lugar, crear el modelo conceptual (DER). Este modelo tiene por objeto identificar las entidades, atributos y relaciones entre ellas (cardinalidad). Pueden utilizar como herramienta https://app.diagrams.net/
    * En segundo lugar, crear el modelo lógico (modelo relacional) a partir del DER creado previamente. Es decir, llevarlo a tablas. En este punto deben realizar también la normalización (mínimo 3ra forma normal). Pueden usar MySQL Workbench como gestor de base de datos y MySQL como motor de base de datos u los que hubieran trabajado en el cuatrimestre anterior.
    * Finalmente, crear la base de datos, para presentar en el SPRINT 2. (si trabajan con MySQL Workbench se puede crear la base de datos a partir del modelo relacional y luego generar automáticamente el script de la base de datos. La extensión del script de la base de datos debe ser *.sql
  * Abstracción y Modularización en MVC.
  * Crear el Diagrama de Clases (modelo de objetos)
  * Construcción de las clases en Python

### TAREAS
* Frontend:
  * Crear una estructura de carpetas de la web de manera prolija/ordenada y respetando reglas de nomenclatura en nombres de archivos y carpetas
  * Crear la estructura semántica en todas las páginas web de la aplicación web (etiquetas semánticas)
  * Navegación funcional de la web
  * Agregar estilos CSS
  * Hacer la Web responsive
  * Agregar Bootstrap
* Backend: 
  * Diseñar el modelo de datos conceptual (DER)
  * Diseñar el modelo de datos lógico (Modelo Relacional) a partir del DER: (en 3ra forma normal)
  * Diseñar el diagrama de clases
  * Esquematizar mínimo un modelo MVC

## SPRINT 2
**Fecha Inicio**: 17/10/2022 -
**Fecha de Fin**: 14/11/2022

### OBJETIVOS
* Sitio institucional funcional en WordPress en un Hosting remoto (WORDPRESS)
* Frontend:
  * Funcionalidad con JavaScript
  * Frontend de aplicación en una subcarpeta, subdominio o linkeado al repositorio de GitHub/ GitHub Actions
* Backend:
  * Script de la BD en MySQL (BACKEND)
  * Consultas : Insert - Select - Update - JOIN (BACKEND)
  * Modelo de Caso de Uso de cada modularización.(mínimo 1 CRUD y listado de movimientos/historial, por ejemplo) (BACKEND)
* Entregable en GitHub para valorar rama main con 3 carpetas: front, Back y documentación

### TAREAS
* WordPress:
  * Creación de Sitio Institucional
* Frontend:
  * Validar tipos de inputs
  * Validar formularios
  * Agregar interactividad a botones
* Backend:
  * Crear el script de la base de datos a partir del Modelo relacional
  * Crear clases con Python a partir del diseño de clases
  * Crear un CRUD