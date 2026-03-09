---

# 2 Requirements Elicitation
## 2.1 Use Cases / User Stories
### 2.1.1 HU1 - Implementación de imagen a las recetas

| Elemento | Descripción |
| :--- | :--- |
| **Tarjeta** | **Como usuario** quiero poder ver una imagen descriptiva del platillo **para** poder saber como elegir de mejor manera la receta |
| **Criterios de Aceptación** | - Imagen visible en detalle de receta<br>- Miniatura visible en listados<br>- Imagen por defecto si no hay<br>- Lazy loading implementado<br>- Click para ver imagen completa |
| **Prioridad** | Alta |
| **Definition of Done** | - Cumple todos los criterios de aceptación.<br>- Está implementada y probada<br>- No presenta errores críticos<br>- Fue validada por el Product Owner |
| **Subtareas Técnicas** | - Crear componente imagen con fallback<br>- Implementar lazy loading<br>- Agregar lightbox<br>- Crear endpoint para imágenes<br>- Agregar campo URL de la imagen en la base de datos |

### 2.1.2 HU2 - Implementación de interfaz de creación de recetas 

| Elemento | Descripción |
| :--- | :--- |
| **Tarjeta** | **Como creador de contenido** quiero publicar recetas con imágenes y pasos detallados **para** que otros usuarios puedan prepararlas fácilmente. |
| **Criterios de Aceptación** | - Siendo un usuario registrado al acceder a la plataforma, debe tener la opción de crear una receta<br>- Al ingresar la información de una receta, debo poder agregar imágenes, descripción, paso a paso y etiquetas<br>- Al empezar a crear una receta es posible guardar el progreso y registrarla como un borrador<br>- Una receta guardada como borrador debe poder editarse posteriormente<br>- Al intentar publicar una receta el sistema debe validar que los campos requeridos hayan sido llenados<br>- Al publicar la receta el sistema debe enviarla para verificación<br>- Cuando la receta es enviada se debe notificar al administrador |
| **Prioridad** | Media |
| **Definition of Done** | - Cumple todos los criterios de aceptación definidos<br>- La funcionalidad está implementada en el entorno de pruebas<br>- No presenta errores críticos ni fallos de seguridad<br>- Fue validada por el product owner |
| **Subtareas Técnicas** | - Implementar un formulario para crear recetas con los campos necesarios<br>- Validar que los campos título, descripción paso a paso y categorías sean obligatorios<br>- Permitir guardar recetas en estado borrador sin completar todos los campos<br>- Permitir la edición de recetas guardadas como borrador<br>- Permitir la carga de imágenes asociadas a la receta<br>- Implementar el envío de la receta a un estado de verificación<br>- Enviar una notificación al administrador cuando se cree una nueva receta |

### 2.1.3 HU3 - Modulo de busqueda de recetas a través de selección de ingredientes 


| Elemento | Descripción |
| :--- | :--- |
| **Tarjeta** | **Como usuario** quiero seleccionar los ingredientes que tengo a la mano **para** poder consultar recetas compatibles |
| **Criterios de Aceptación** | - Existe un selector de ingredientes con búsqueda<br>- Los ingredientes se muestran como etiquetas removibles<br>- Los resultados son ordenados por relevancia |
| **Prioridad** | Alta |
| **Definition of Done** | - Cumple todos los criterios de aceptación definidos<br>- La funcionalidad está implementada y probada<br>- No presenta errores críticos<br>- Fue validada por el product owner |
| **Subtareas Técnicas** | - Crear selector con autocompletado<br>- Implementar etiquetas dinámicas<br>- Desarrollar algoritmo de matching |


### 2.1.4 HU4 - Implementar Módulo de Auditoría y Trazabilidad de Ingredientes

| Elemento | Descripción |
| :--- | :--- |
| **Tarjeta** | **Como Operador del sistema** quiero que las operaciones sobre los ingredientes sean seguras y queden registradas automáticamente **para** poder proteger la integridad del catálogo y evitar modificaciones no autorizadas |
| **Criterios de Aceptación** | - Solo operadores pueden gestionar ingredientes<br>- Cada ingrediente tiene creado_por y modificado_por<br>- Validación de inputs en backend |
| **Prioridad** | Alta |
| **Definition of Done** | - Cumple todos los criterios de aceptación definidos<br>- No presenta errores críticos ni de seguridad<br>- Fue validada por el product owner |
| **Subtareas Técnicas** | - Campos de auditoría en tabla<br>- Tabla log_ingredientes<br>- Validaciones backend |

### 2.1.5 HU5 -  Modulo de moderación de recetas para administrador

| Elemento | Descripción |
| :--- | :--- |
| **Tarjeta** | **Como administrador** quiero moderar qué recetas en la pestaña de comunidad son aprobadas o no, **para** mantener un espacio seguro y sano en la comunidad de RecetaYa. |
| **Criterios de Aceptación** | - Debe haber una opción de configuración en la receta dada<br>- Se puede editar, eliminar o mandar a revisión<br>- Los administradores o moderadores de la página pueden tener acceso a la opción de administrar receta |
| **Prioridad** | Alta |
| **Definition of Done** | - Cumple todos los criterios de aceptación definidos<br>- No presenta errores críticos ni de seguridad<br>- Fue validada por el product owner |
| **Subtareas Técnicas** | - Creación del rol de administrador en base a una cuenta del usuario<br>- Creación de permisos de edición de recetas publicadas<br>- Creación de opciones de edición de receta<br>- Implementar sistema de notificaciones de los cambios realizados |

