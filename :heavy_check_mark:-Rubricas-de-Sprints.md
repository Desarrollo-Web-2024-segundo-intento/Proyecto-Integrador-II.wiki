# :chart_with_upwards_trend: Sprint 0  
**Fecha de cierre: 28/04/2024 23:59hs**

## Pasos iniciales
Una vez conformados los grupos y definido el repositorio en GitHub, deberán:
1. Definir los roles de los miembros del equipo Scrum (Scrum master y Developer team). Documentar en la Wiki del Proyecto.
2. Evaluar el contenido y distribución previa de la tienda para que se adecue al nuevo desarrollo de e-commerce / carrito de compras, analizando los requerimientos necesarios. 
3. Plantear Historias de Usuarios en base a los requerimientos del proyecto teniendo en cuenta una redacción y nomenclatura adecuada, ej “#US01 Como usuario quiero registrarme en el sitio web para comprar uno o varios productos” y su respectivos criterios de aceptación. Pueden utilizar la siguiente plantilla: [Plantilla Historias de Usuario](https://docs.google.com/spreadsheets/d/13qx2aip_ppAD6lnJ7LfJ_foLKpADqb72/edit?usp=sharing&ouid=117977189208786225858&rtpof=true&sd=true)
4. Definir la documentación del proyecto mediante el documento [IEEE830](https://docs.google.com/document/d/1iEXh7x6SQDkE3eHRmyorb-XhyrTbhQ1DIRcx3zFQnuM/edit?usp=sharing). 
5. Crear un proyecto estilo Kanban en GitHub. 
6. Definir la estructura de páginas en la Wiki del repositorio en GitHub a fin de poder documentar: Nombre y apellido de los integrantes del equipo como así también los roles de cada quién, registro de ceremonias de scrum: planning, review y retrospective (para esta última es importante publicar además el plan de mejora a ejecutar en la siguiente iteración), documento [IEEE830](https://docs.google.com/document/d/1iEXh7x6SQDkE3eHRmyorb-XhyrTbhQ1DIRcx3zFQnuM/edit?usp=sharing) del proyecto. 

## Rúbricas de valoración Sprint 0
* Logra conectarse al repositorio GitHub (colaboradores).
* Logra agregar Issues como Historia de Usuarios.
* Logra agregar Milestone por Sprints: Se debe agregar un hito o milestone, que engloba al sprint con fechas de inicio y final.
* Logra evidenciar trabajo individual: queda registro de participación de todos los miembros del grupo. Ej. en las ceremonias, escritura de documentos IEEE830, etc.
* Logra crear Wiki con registro de ceremonias por SPRINT (daily, review, retrospective) y novedades del equipo
* Respeta Nomenclatura de las issues sugeridas
* Asigna y distribuye issues a cada miembro del equipo: 
* Logra documentar el proyecto mediante en IEEE 830 para el cliente:  más requerimientos.
* Utiliza kanban (Product Backlog, ToDo, In process, Finished).
* Aquellas puntos que se encuentren EN PROCESO, NO LOGRADO y NO EVIDENCIA , se suman a la  entrega para el Sprint siguiente.


# :chart_with_upwards_trend: Sprint 1
**Fecha de cierre:  13/05/2024**

## Frontend 
### IMPLEMENTACIÓN FRONTEND
* Crear una aplicación SPA en base al frontend estático o maqueta completado en el módulo FullStack. 
* La tienda deberá implementar mediante componentes lo referente a:
* Landing page (página de aterrizaje)
* Dashboard (panel de control). Aclaración: Se solicita el dashboard sólo desde la perspectiva del usuario cliente quién compra (para cerrar el circuito básico de e-commerce). Es decir que, debería mostrar como mínimo las compras recientes, su estado y el historial. 
* Galería de productos o servicios con posibilidad de acceder a la descripción de cada producto o servicio y a la compra.
* Quienes somos.
* Contacto.
* Gestión de usuarios: login y registro de usuarios y su correspondientes validaciones mediante formularios reactivos.
* El sistema de rutas (Routing) a fin de lograr la navegabilidad (no incluye rutas protegidas por el momento)
* (opcional) Proveer a los templates o vistas datos mediante el enlace de datos (data binding)
* (opcional) Proveer a los componentes datos  mediante servicios. 

## Backend: 
### IMPLEMENTACIÓN BACKEND
* Revisar la base de datos previa o el modelo de datos nuevo a utilizar incorporando nuevas tablas si son necesarias para el funcionamiento del módulo e-commerce.
* Adjuntar el modelo conceptual y lógico de la base de datos correspondiente en el repositorio.
* Crear los modelos a partir de código, usando la herramienta de Django para ello.
* Crear un superusuario para poder realizar un CRUD utilizando la herramienta Admin de Django.

## Rúbricas de valoración Sprint 1
### En relación al Frontend:
* Logra crear una aplicación web SPA a partir de la maqueta definida en el Módulo FullStack.
* Logra crear componentes para las distintas vistas de la aplicación.  
* Logra crear el sistema de rutas para permitir la navegación.
* Logra crear los formularios reactivos.
* (opcional) Logra implementar el enlace de datos (data binding) entre los componentes (*.component.ts) y los templates (*.component.html)
* (opcional) Logra implementar servicios que provean de datos a los componentes.

### En relación al Backend:
* Logra actualizar el modelo conceptual (DER) y el modelo lógico de datos a utilizar.
* Logra crear  los modelos de datos usando Python y  Django.
* Logra vincular los modelos al Admin de Django, para poder realizar un CRUD.
* Logra crear un superusuario para poder acceder al Admin.
* Logra configurar la conexión al motor de base de datos a usar.
* Logra informar las credenciales de acceso del superusuario.

### En relación a la Gestión de Proyecto:
* Logra definir issues a partir de las historias de usuario o bien de las tareas correspondientes al sprint 1.
* Logra definir un esquema de branching. 
* Logra crear el milestone correspondiente al sprint.
* Logra realizar confirmaciones.
* Logra llevar actualizado el kanban del proyecto.
* Logra documentar las ceremonias de planning, review y retrospective.
* Logra mantener actualizado el documento de proyecto [IEEE830](https://docs.google.com/document/d/1iEXh7x6SQDkE3eHRmyorb-XhyrTbhQ1DIRcx3zFQnuM/edit?usp=sharing). 

Aquellas puntos que se encuentren EN PROCESO, NO LOGRADO y NO EVIDENCIA, se suman a la entrega para el SPRINT 1.  

Todos los integrantes del equipo deberán colaborar con el proyecto mediante confirmaciones (commits) al código fuente y tareas (issues) asignados.


# :chart_with_upwards_trend: Sprint 2
**Fecha de cierre:  03/06/2024**

## Frontend
### IMPLEMENTACIÓN FRONTEND
* Formularios reactivos. Tablero de control (Gestión) o Dashboard con la implementación del carrito.
* Conexión con backend para recuperar los datos de los productos/servicios y detalles de producto/servicios.
* Conexión con el backend para el registro e inicio de sesión. Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado.
* Implementación de autenticación basada en JWT.  Token validación con JWT (opcional)

## Backend:
### IMPLEMENTACIÓN BACKEND
**Creación de una Apis Rest:**
* Manipular los productos (alta, baja, modificación, lectura, listar).
* El permitir el funcionamiento del carrito de compras.
* Guardar el historial del carrito de compras (adecuar la DB para tal fin).
* Lograr la autenticación de usuarios (login y registro) usando Autenticación basada en JWT.

## Rúbricas de valoración Sprint 2
### En relación al Frontend:
* Logra la implementación completa del login y registro de usuario cliente.
* Logra implementar las rutas protegidas en base a la autenticación del usuario cliente.
* ogra implementar el carrito de compras con sus respectivos formularios, validaciones, mensajes personalizados al usuario y lógica completa con pasarela de pago (puede simularse. Ej. mediante Api Rest de prueba).
* Logra implementar el dashboard desde la perspectiva de cliente a fin de informar al cliente sobre las compras realizadas y sus estados.
* Logra implementar el enlace de datos (data binding) para la galería de productos/servicios y detalle de productos/servicios, dashboard y demás componentes que lo requieran.
* Logra crear servicios para la galería de productos/servicios, detalle de producto/servicios, dashboard, carrito y autenticación (login y registro) con conexión a las ApiRest desarrolladas en backend.

### En relación al Backend:
* Logra crear un ApiRest para la manipulación de los productos.
* Logra crear un ApiRest para el procedimiento de autenticación y autorización de usuarios.
* Logra crear un ApiRest para el procedimiento de registro de usuarios.
* Logra crear un ApiRest para el procedimiento de manipulación (CRUD) de roles (cliente, vendedor, administrador, etc.) solo para usuarios redtringidos (administradores).
* Logra crear un ApiRest para los procedimientos requeridos para el permitir compras en el e-commerce (carrito de compras).
* Lograr crear y adjuntar el script de la base de datos usada por la aplicación (script sql para insertar datos, mínimos y necesarios en la DB, a efectos de poder testear el funcionamiento de la ApiRest por parte de los docentes).

### En relación a la Gestión de Proyecto:
* Logra definir issues a partir de las historias de usuario o bien de las tareas correspondientes al sprint 2.
* Logra definir un esquema de branching.
* Logra crear el milestone correspondiente al sprint.
* Logra realizar confirmaciones.
* Logra llevar actualizado el kanban del proyecto.
* Logra documentar las ceremonias de planning, review y retrospective en la wiki.
* Logra mantener actualizado el documento de proyecto [IEEE830](https://docs.google.com/document/d/1iEXh7x6SQDkE3eHRmyorb-XhyrTbhQ1DIRcx3zFQnuM/edit?usp=sharing).
* Logra documentar el proyecto mediante el archivo readme.
* Logra realizar el release. 

Todos los integrantes del equipo deberán colaborar con el proyecto mediante confirmaciones (commits) al código fuente y tareas (issues) asignados.

Solo se evaluará el código disponible en la rama main o master (entregable).