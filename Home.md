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
- Actores
- Descripción
- Reglas de negocio
- Criterios de aceptación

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
## 5.2 Database diagram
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










