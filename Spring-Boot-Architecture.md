# 🏛️ Spring Boot Architecture 

Spring Boot follows a **layered architecture**, where each layer communicates with the next.
Typical application layers:

- 🎨 Presentation Layer  
- ⚙️ Service Layer  
- 🗄️ Data Access Layer  

---

## 🎨 1. Presentation Layer
- Responsible for **presenting data and features** to the user.
- Equivalent to the "front-end" view in a web app.
- Contains **Controller classes**.
- Controllers handle:
  - Receiving user requests
  - Validating inputs
  - Passing requests to the Service Layer
- Purpose: manage user interactions and route requests.

---

## ⚙️ 2. Service Layer
- Contains the **business logic** of the application.
- Handles:
  - Processing data
  - Evaluations
  - Decisions
  - Core computations
- Communicates with:
  - Presentation Layer (above)
  - Data Access Layer (below)
- Acts as the **bridge** between controllers and repositories.
- Frequently called by controllers and frequently calls repositories.

---

## 🗄️ 3. Data Access Layer
- Contains **Repository classes**.
- Responsible for interacting with databases.
- Handles:
  - Retrieving data
  - Saving data
  - Updating data
  - Deleting data
- Works with any type of database:
  - Relational (MySQL, PostgreSQL, etc.)
  - NoSQL (MongoDB, etc.)
- Only this layer accesses the database directly.

---

# 📚 Example: Library Management System

### 🔁 Request Flow

1. User interacts with the **browser**.
2. Browser sends a **request** → received by **Controller**.
3. Controller forwards request → **Service Layer**.
4. Service Layer interacts → **Repository Layer**.
5. Repository interacts → **Database**.
6. Database returns data → Repository → Service → Controller.
7. Controller sends response back → **User’s browser**.

### 🎯 Role Summary
- **Controller** → handles requests & responses  
- **Service** → business logic  
- **Repository** → database operations  

---

# 🔄 Overall Flow (High-Level)
User → Controller → Service → Repository → Database  
⬆ Response flows back: Repository → Service → Controller → User

```mermaid
flowchart TB

%% ============ USER LAYER ============
A[User / Browser]

%% ============ APPLICATION BOX ============
subgraph APP[Application]
    direction TB

    B[Controller - Presentation Layer]
    C[Service Layer - Business Logic]
    D[Repository Layer - Data Access]

end

%% ============ DATABASE ============
E[(Database)]

%% ============ FLOWS ============
A --> B
B --> C
C --> D
D --> E
E --> D
D --> C
C --> B
B --> A

%% Application box styling
style APP fill:#f7f7f7,stroke:#1e88e5,stroke-width:2px,color:#000
```

---

# 🏁 Final Notes
- Spring Boot apps follow a clean layered structure.
- Each layer has a dedicated, isolated responsibility.
- This separation makes the application easier to maintain, test, and scale.

