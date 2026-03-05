> **Good food shouldn’t depend on a big budget.**

# Presenting... RecetaYa!
<p align="center">
<img width="256" height="256" alt="logo_recetaya2" src="https://github.com/user-attachments/assets/e3ec51c9-5e05-42ed-ac48-87d7e93b0ffb" /></p>

_*Have you ever wanted to cook something nice on a student budget?*_  

_*Ever looked up a recipe and realized you’re missing ingredients?*_

**RecetaYa** is a project designed to help people decide what to cook based on the ingredients they already have at home.  
It focuses on a very common situation: having food available but not knowing what recipes can be made with it. :>

---

<p align="center">
  Pick up about have and let us think about a meal. Filter by time, difficulty and diet!
</p>

---
# Contents

---
# 1. Project Overview

## 1.1 💭 Objectives

Many people have ingredients in their fridge or pantry but don’t know what recipes they can prepare with them.  
This often leads to food waste, time wasted searching for recipes, and frustration when cooking.
RecetaYa *aims* to simplify this process by suggesting meals based on what the user already has.

## 1.2 ❓ What Problem Does It Solve?

- Difficulty deciding what to cook with available ingredients  
- Food waste caused by unused products  
- Time lost searching for recipes online  
- Frustration when cooking at home  

## 1.3 👥 Who Is Affected?

This problem mainly affects:

- University students living alone  
- Families with limited budgets  
- Young people with little cooking experience  
- People interested in reducing food waste  

## 1.4 Benefits

- ⏱️ Saves time when planning meals  
- ♻️ Reduces food waste  
- 💸 Supports cooking on a student budget  
- 🍳 Improves decision-making when cooking at home  

## 1.5 What makes it different?
Unlike generic recipe websites or apps that assume users already have all the required ingredients, RecetaYa reverses the process.  
It adapts recipe suggestions to the ingredients the user actually has, offering personalized options and alternatives.

## 1.6 🤝 Team

**The team behind RecetaYa:**

- Alejandro Corredor (Progamador Back-end)
- Germán Rodríguez  (Diseñador gráfico)
- Juan Pablo Sánchez  (Programador front-end)
- Salomé Ávila  (Director / Programador back-end)

## 1.7 🛠️ Development

This project was developed by **JSAG Solutions**.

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


# 3. Architecture & Design
- Estilo arquitectónico
    Justificación
    Patrones de diseño utilizados
    Separación de capas

# 4. Technologies & Components 
## 4.1 Frontend
- Technologies used
- Responsabilities
## 4.2 Backend

For the backend development of this project, a set of **open source** technologies will be used, selected to ensure scalability, maintainability, code quality, and compatibility with a **mobile-first** application.

<div style="display: flex; width: 100%; overflow-x: auto; gap: 5px; padding: 5px; box-sizing: border-box;" align="center">
 
<img width="11%"  alt="Image" src="https://github.com/user-attachments/assets/548de62c-089a-4eb0-82d8-17fb3d0438bd" />
  <img width="10%" src="https://github.com/user-attachments/assets/28148933-9345-44e9-89a4-119d6d3ba6db" />
  <img width="10%" src="https://github.com/user-attachments/assets/f2407690-ba56-4ce8-b0ea-f38bf1f17a60" />

<img width="9%" alt="Image" src="https://github.com/user-attachments/assets/ece703c5-2b5d-4387-b981-8596eaca3afb" />

  <img width="10%" src="https://github.com/user-attachments/assets/6adbf6f0-a01f-4a05-bf3e-6d6c95ae0a02" />
  
<img width="10%" alt="Image" src="https://github.com/user-attachments/assets/49d39fe9-d0af-4853-8917-da7419aca69e" />

  <img width="10%" src="https://github.com/user-attachments/assets/cd5adf16-a7b1-4894-9208-76c215208ccb" />
</div>

---

- **Node.js** - Server runtime
- **Nest.js** - Backend framework
- **PostgreSQL** - Relational database
- **Prisma ORM** - Database access layer
- **GitHub Actions** - Continuous integration (CI)
- **SonarQube** - Code quality analysis
- **Docker** - Multi-container orchestration


### 4.2.1 Node.js

<p align="center"> <img width="10%"  alt="Image" src="https://github.com/user-attachments/assets/548de62c-089a-4eb0-82d8-17fb3d0438bd" /> </p>

Node.js is a runtime environment that allows JavaScript to be executed on the server.  
It is based on an asynchronous, event-driven model, which allows it to handle multiple requests efficiently.

We will use it in this project to run the application backend because:

- It allows efficient handling of multiple requests.
- It is ideal for web and mobile applications based on APIs.
- The use of JavaScript makes the code easier to work with for all team members.
- It has a large ecosystem of open source libraries.

### 4.2.2 Nest.js

<p align="center">  <img width="10%" src="https://github.com/user-attachments/assets/28148933-9345-44e9-89a4-119d6d3ba6db" /></p>

Nest.js is a TypeScript-based framework that provides a modular, object-oriented architecture for building scalable and maintainable applications in Node.js.

We will use it in this project to develop the application backend because:

- It adopts a modular architecture that facilitates code organization and reuse by dividing the application into independent modules.
- It makes it easier to optimize specific endpoints for mobile consumption.
- It allows the project to scale as new features are added.

### 4.2.3 PostgreSQL

<p align="center">   <img width="10%" src="https://github.com/user-attachments/assets/f2407690-ba56-4ce8-b0ea-f38bf1f17a60" /> </p>

PostgreSQL is an open source relational database management system focused on data reliability and consistency.

We will use it in this project to store application data because:

- It supports complex relationships between entities such as users, recipes, and ingredients.
- It guarantees data integrity and consistency.
- It offers good performance for structured queries.

### 4.2.4 Prisma ORM 

<p align="center"> <img width="9%" alt="Image" src="https://github.com/user-attachments/assets/ece703c5-2b5d-4387-b981-8596eaca3afb" /> </p>

Prisma is an object-relational mapping (ORM) tool that simplifies interaction with relational databases from code.

We will use it in this project to manage database access because:

- It provides safe, strongly typed queries.
- It reduces errors when interacting with the database.
- It facilitates schema evolution through migrations.
- It helps developers think more in terms of objects rather than relational data.
- It makes database interaction simpler.

### 4.2.5 GitHub Actions

<p align="center"> <img width="10%" src="https://github.com/user-attachments/assets/6adbf6f0-a01f-4a05-bf3e-6d6c95ae0a02" />  </p>

GitHub Actions is an automation platform integrated into GitHub for continuous integration.

We will use it in this project to automate development processes because:

- It allows tests and validations to be executed automatically.
- It helps detect errors early.
- It improves project stability during sprint-based development.

### 4.2.6 SonarQube

<p align="center"> <img width="10%" alt="Image" src="https://github.com/user-attachments/assets/49d39fe9-d0af-4853-8917-da7419aca69e" /></p>

SonarQube is a static code analysis tool that evaluates software quality and security.

We will use it in this project as part of the testing and quality assurance process because:

- It detects bugs, vulnerabilities, and bad practices.
- It analyzes test coverage.
- It helps reduce long-term technical debt.

### 4.2.7 Docker

<p align="center"><img width="10%" src="https://github.com/user-attachments/assets/cd5adf16-a7b1-4894-9208-76c215208ccb" /></p>

Docker is a container platform that allows applications to be packaged together with their dependencies.

We will use it in this project to standardize the execution environment because:

- It ensures the application runs the same way in all environments.
- It facilitates backend deployment.
- It reduces configuration errors.
- It is a requirement.

Additionally, **Docker Compose** will be used—a tool for defining and running applications composed of multiple containers—to **orchestrate the application services**. It allows the backend, database, and auxiliary services to be run in an integrated way, simplifies development environment configuration, and facilitates collaborative teamwork.

# 5. Diagrams
## 5.1 Class diagram

<p  align="center">
<img width="60%" align="center" alt="image" src="https://github.com/user-attachments/assets/2bf2de3b-9d03-400b-9215-57dd7d044b03" />
</p>

## 5.2 Database diagram

<p  align="center">
<img width="60%" alt="image" src="https://github.com/user-attachments/assets/03e1746c-a7c7-437f-b601-1cf9e9513c0b" />
</p>

## 5.3 Components diagram
## 5.4 Communication Diagrams (EBCs)
# 6. Artificial Intelligence model
## 6.1 Data sources
- Origen
- Descripción del dataset

## 6.2 Models & Libraries
- Algoritmos utilizados
- Justificación

## 6.3 Análisis Exploratorio de Datos (EDA)

- Variables
- Hallazgos

## 6.4 Métricas del modelo

   - AUC-ROC
   - RMSE
   - R²
   - Accuracy
   - Interpretación de resultados

# 7. DevOps & Automatization


  -  Descripción de pipelines CI/CD
  -  Integración continua
  -  Despliegue con Docker
  -  Gestión de entornos
  -  Automatización de pruebas

# 8. Quality Metrics
  -  Resultados de SonarQube
  -  Cobertura de pruebas
  -   Estado del proyecto por sprint










