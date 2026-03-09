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
