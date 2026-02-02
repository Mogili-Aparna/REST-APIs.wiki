## How Software Was Designed Before Microservices

Before microservices became popular, most software systems were built using a **monolithic architecture**.

---

## What Is Monolithic Architecture?

A **monolithic architecture** is a **unified model** for designing a software application.

As the name suggests:
- *Mono* → one
- *Lithic* → single block

It means the entire application is built as **one large, indivisible unit**.

---

## Key Characteristics

In a monolithic application:

- User Interface
- Business Logic
- Data Processing
- Database Operations

👉 **All reside in a single codebase**

Everything related to the application lives together and is deployed as **one unit**.

---

## Single Codebase

When you build a monolithic application:

- You create **one large codebase**
- All features and functionalities exist inside it
- Different parts of the application are:
  - **Interconnected**
  - **Interdependent**
  - **Tightly coupled**

This means:
- Changes in one part can impact other parts
- Components depend heavily on each other

---

## Diagrammatic Representation

A monolithic application typically looks like this:

- One main application
  - Module 1
  - Module 2
  - Module 3
  - (Can scale to 10, 50, or more modules)

> Modules and components can be used interchangeably.

### Example (E-commerce Application)

Modules might include:
- User module
- Product module
- Cart module
- Order module
- Payment module

Each module handles **one specific responsibility**, but all exist inside the same application.

**Simple Monolithic Architecture Diagram**
```mermaid
flowchart TB
    Client[Client / Browser / Mobile App]

    subgraph Monolithic_Application["Monolithic Application"]
        UI[User Interface]
        BL[Business Logic]
        DL[Data Access Layer]
        M1[User Module]
        M2[Product Module]
        M3[Order Module]
        M4[Payment Module]
    end

    DB[(Single Database)]
    Server[Single Server]

    Client --> Monolithic_Application
    Monolithic_Application --> DB
    Monolithic_Application --> Server
```

**Module-centric Monolith**

```mermaid
flowchart TB
    Client[Client]

    subgraph Monolith["Monolithic Application (Single Codebase)"]
        User[User Module]
        Product[Product Module]
        Cart[Cart Module]
        Order[Order Module]
        Payment[Payment Module]
    end

    DB[(Single Shared Database)]

    Client --> Monolith
    User --> DB
    Product --> DB
    Cart --> DB
    Order --> DB
    Payment --> DB
```

**Layered Monolithic Architecture**

```mermaid
flowchart TB
    Client[Client / API Consumer]

    subgraph Monolith["Monolithic Application"]
        Controller[Controllers / API Layer]
        Service[Service / Business Logic Layer]
        Repository[Repository / Data Layer]
    end

    DB[(Single Database)]

    Client --> Controller
    Controller --> Service
    Service --> Repository
    Repository --> DB
```

**Monolith Showing Tight Coupling**

```mermaid
flowchart LR
    subgraph Monolith["Monolithic Application"]
        A[User Module]
        B[Order Module]
        C[Payment Module]
        D[Inventory Module]
    end

    DB[(Single Database)]

    A --- B
    B --- C
    C --- D
    A --- D

    A --> DB
    B --> DB
    C --> DB
    D --> DB
```

---

## Database and Deployment

- All modules share **one database**
- Application runs on **a single server**
- Entire application is deployed together

---

## Accessing a Monolithic Application

The same application can be accessed via:
- Web browser
- Postman or REST client
- Mobile application
- Frontend web application

All clients communicate with the **same backend application**.

---

## Summary

- Monolithic architecture = **single unified application**
- All components are tightly coupled
- One codebase, one database, one deployment unit
- Simple to start with, but can become complex as the application grows

---

This architecture was the **standard approach** before microservices became widely adopted.

---

## Problems with Monolithic Architecture

Monolithic applications are often described as a **tightly woven fabric**.
Pulling or changing one part can affect the entire system.

This tightly coupled nature leads to several practical problems as applications grow.

---

### 1. Difficulty in Implementing Changes

- All features live inside a **single codebase**
- Even a **small change** may:
  - Affect multiple modules
  - Require **redeploying the entire application**
- As the application grows:
  - Build times increase
  - Deployment cycles become longer
- Result: **Slower delivery of features to users**

---

### 2. Lack of Scalability

- You **cannot scale individual modules independently**
- Example (E-commerce):
  - Inventory module receives heavy traffic during sales
  - Other modules (support, admin, reports) receive little traffic
- In a monolith:
  - You must scale the **entire application**
  - Even if only one module needs more resources
- This leads to:
  - Resource wastage
  - Higher infrastructure cost
  - Inefficient scaling

---

### 3. Long-Term Commitment to a Single Technology Stack

- Monolithic apps force you to:
  - Stick to one language, framework, and stack
- Technology evolves rapidly
- Migrating to a new stack means:
  - Rewriting large parts of the application
  - High cost and time investment
- Result:
  - Teams often continue using outdated technology
  - Innovation becomes difficult

---

### 4. Increased Application Complexity Over Time

- Monoliths start simple but grow complex quickly
- As features increase:
  - Code becomes harder to understand
  - Interdependencies increase
- Impact:
  - Slower development
  - Higher chance of bugs
  - Risky deployments (one bug can break everything)

---

### 5. Slower IDE Performance and Developer Productivity

- Large codebases cause:
  - Slow IDE indexing
  - High memory and CPU usage
- Developers may need:
  - High-end machines (more RAM, better CPU)
- Result:
  - Slower local builds
  - Reduced developer productivity

---

### 6. Increased Application Startup Time

- Entire application must start, even if:
  - User needs only a small feature
- Startup involves:
  - Loading all modules
  - Initializing all dependencies
- Leads to:
  - Slow boot time
  - Poor developer experience during local testing

---

### 7. Large Project Size and Maintainability Issues

- Large codebases are:
  - Hard to navigate
  - Difficult to refactor
- Maintenance becomes:
  - Time-consuming
  - Error-prone
- New developers take longer to understand the system

---

### 8. Full Redeployment for Small Changes

- Any change (even minor):
  - Requires redeploying the whole application
- Risks:
  - Downtime
  - Regression bugs
- Not ideal for fast-moving teams

---

### 9. Team Collaboration and Autonomy Issues

- Multiple teams work on the same codebase
- Problems include:
  - Merge conflicts
  - Dependency clashes
  - Coordination overhead
- Teams cannot:
  - Work independently
  - Deploy features on their own timelines
- Slows down overall development velocity

---

### Summary

Monolithic architecture works well for:
- Small applications
- Early-stage projects

But as applications scale, it leads to:
- Tight coupling
- Poor scalability
- Slower development
- Deployment risks
- Reduced team autonomy

These limitations eventually led to the rise of **microservices architecture**.

