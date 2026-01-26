## What is PostgreSQL?

PostgreSQL is an **Object-Relational Database Management System (ORDBMS)**, commonly referred to as **Postgres**.

It is a powerful, free, and open-source database system that emphasizes:

* SQL standards compliance
* Extensibility
* Reliability
* Robust performance

Official website:
[https://www.postgresql.org/](https://www.postgresql.org)

PostgreSQL has been under active development for **35+ years** and has built a strong reputation for:

* Stability
* Data correctness
* Production readiness

---

## Why PostgreSQL is Popular

### 1. SQL Compliance

PostgreSQL follows SQL standards very closely, making it easier to write portable and reliable queries.

---

### 2. Extensibility

PostgreSQL allows developers to:

* Define custom data types
* Create custom operators
* Build indexes
* Extend database behavior

---

### 3. Performance

It performs exceptionally well with:

* Complex queries
* Large datasets
* High concurrency workloads

---

### 4. Strong Community Support

Being open source, PostgreSQL has:

* A large global developer community
* Frequent updates
* Continuous improvements
* Excellent documentation

---

### 5. Data Integrity

PostgreSQL strongly enforces:

* Constraints
* Transactions (ACID compliance)
* Referential integrity

Making it ideal for applications where **data correctness is critical**.

---

## Why Choose PostgreSQL Over H2?

H2 is:

* Lightweight
* Embedded in Java
* Excellent for development and testing

However, for **production-grade systems**, PostgreSQL provides major advantages:

---

### Scalability

* Handles large datasets
* Supports many concurrent users
* Designed for enterprise workloads

---

### Rich Feature Set

* Advanced SQL support
* More data types
* Powerful indexing strategies
* Better query optimization

---

### Ecosystem & Tooling

PostgreSQL has:

* GUI tools (pgAdmin, DBeaver, DataGrip, etc.)
* Client libraries for all major languages
* Cloud hosting support
* Monitoring and backup tools

---

### Durability & Reliability

PostgreSQL is built for:

* Long-running production systems
* Crash recovery
* High availability setups
* Data safety

---

## When to Use H2 vs PostgreSQL

### Use H2 when:

* Doing quick prototyping
* Running unit/integration tests
* Needing an embedded database
* Building lightweight demo apps

### Use PostgreSQL when:

* Building production applications
* Handling real users
* Storing important data
* Needing scalability and reliability

---

## Summary

* PostgreSQL is a powerful open-source ORDBMS
* Strong SQL compliance and extensibility
* Excellent performance for complex workloads
* Large ecosystem and community support
* Ideal for production environments
* Superior to H2 for real-world applications

---
# Adding PostgreSQL Dependency to a Spring Boot Application

---

## Understanding Required Dependencies

To make a Spring Boot application work with **PostgreSQL**, we must add the appropriate **JDBC driver dependency**.

Spring Boot applications are Java-based, and Java applications require a database driver to communicate with PostgreSQL.

---

## Using start.spring.io to Find the Dependency

1. Open **[https://start.spring.io/](https://start.spring.io)**
2. Select:

   * **Project**: Maven (or Gradle if you use Gradle)
   * Other defaults can remain unchanged
3. Click **Add Dependencies**
4. Search for **PostgreSQL**
5. Select **PostgreSQL Driver**

This driver enables Java applications to connect to PostgreSQL databases using JDBC.

---

## Extracting the Dependency

After adding the dependency:

1. Click **Explore**
2. Open the generated `pom.xml`
3. Locate the PostgreSQL dependency

Example dependency:

```
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

## Adding Dependency to Your Existing Project

1. Open your Spring Boot project
2. Navigate to `pom.xml`
3. Paste the PostgreSQL dependency inside the `<dependencies>` section
4. Save the file

---

## Reload Maven Dependencies

After adding the dependency:

* IntelliJ will usually show **Reload Maven Changes**
* Click it to resolve dependencies

If it does not appear:

* Open the **Maven** tool window
* Click **Reload All Maven Projects**

---

## Verifying the Dependency

To verify the dependency was added correctly:

1. Expand **External Libraries**
2. Look for PostgreSQL-related JARs
3. You should see the PostgreSQL driver listed

---

## Important Note on Multiple Databases

If your project already contains another database dependency (e.g., **H2**):

* Comment it out or remove it
* Reload Maven again

This helps avoid:

* Driver conflicts
* Auto-configuration ambiguity

---

## Summary

* PostgreSQL requires a JDBC driver
* The driver is added via Maven or Gradle
* start.spring.io is the easiest way to find the correct dependency
* Always reload Maven after updating `pom.xml`
* Remove unused database dependencies to avoid conflicts

---

# Configuring Spring Boot to Work with PostgreSQL

---

## Why Configuration Is Required

Adding the PostgreSQL dependency alone is **not sufficient**.

Spring Boot now knows **which database driver to use**, but it still does **not know**:

* Where the database is running
* Which database to connect to
* What credentials to use
* How to generate SQL for PostgreSQL

All of this information must be provided via application configuration.

---

## Configuration File Location

Configuration is added inside:

```
src/main/resources/application.yml
```

If you are using `application.properties`, that is also fine.
This example uses **YAML**.

---

## Disable Existing H2 Configuration (If Any)

If your project previously used **H2**, comment it out to avoid conflicts.

This ensures Spring Boot does not auto-configure multiple databases.

---

## PostgreSQL Datasource Configuration (YAML)

Add the following under the existing `spring:` section.

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecom_db
    username:
    password:
```


---

### Understanding the JDBC URL Format

```
jdbc:postgresql://host:port/database_name
```

Breakdown:

* `jdbc` → Java Database Connectivity protocol
* `postgresql` → Database type
* `localhost` → Database host
* `5432` → Default PostgreSQL port
* `ecom_db` → Database name

If you use a different database or host, update accordingly.

---

## JPA Configuration for PostgreSQL

Add the following JPA-related settings:

```
spring:
  jpa:
    database: postgresql
    show-sql: true
    hibernate:
      ddl-auto: update
```

---

### Explanation of JPA Properties

* `database: postgresql`
  Informs Spring Boot which database type is being used

* `show-sql: true`
  Prints generated SQL queries in the console (useful for debugging)

* `ddl-auto: update`
  Automatically updates the database schema when entity changes occur
  (does NOT delete existing data)

---

## Hibernate Dialect Configuration

Add the PostgreSQL dialect explicitly:

```
spring:
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
```

---

### Why Dialect Is Important

Different databases generate SQL differently.

The **Hibernate dialect** ensures:

* Correct SQL syntax for PostgreSQL
* Proper handling of PostgreSQL-specific features

Without the correct dialect, generated queries may fail or behave incorrectly.

---

## Full Example (Combined YAML)

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecom_db
    username:
    password:

  jpa:
    database: postgresql
    show-sql: true
    hibernate:
      ddl-auto: update
    database-platform: org.hibernate.dialect.PostgreSQLDialect
```

---

## application.properties Equivalent

If you prefer `application.properties`, use:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/ecom_db
spring.datasource.username=
spring.datasource.password=

spring.jpa.database=postgresql
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

---

## Summary

* Datasource configuration tells Spring Boot **how to connect**
* JPA configuration controls **SQL generation and schema management**
* Hibernate dialect ensures **PostgreSQL compatibility**
* `ddl-auto=update` prevents data loss
* H2 configuration should be disabled when switching databases

---

# PostgreSQL Installation & Setup on macOS (Homebrew)

## 1. Install PostgreSQL

Install PostgreSQL using Homebrew:

```
brew install postgresql@18
```

---

## 2. Add PostgreSQL to PATH

Add PostgreSQL binaries to your shell PATH.

Append to `.zshrc`:

```
export PATH=/opt/homebrew/opt/postgresql@18/bin:$PATH
```

Apply the change immediately:

```
export PATH=/opt/homebrew/opt/postgresql@18/bin:$PATH
```

Verify installation:

```
psql --version
```

---

## 3. Start PostgreSQL (Only When Needed)

Start PostgreSQL manually:

```
brew services start postgresql@18
```

To stop PostgreSQL when not needed:

```
brew services stop postgresql@18
```

(PostgreSQL will NOT auto-start unless you start the service.)

---

## 4. Connect to PostgreSQL Default Database

Connect to the default `postgres` database:

```
psql postgres
```

---

## 5. Create Database and User

Create application database:

```
CREATE DATABASE ecomdb;
```

Create application user:

```
CREATE USER ecomuser WITH PASSWORD 'ecompassword';
```

Grant privileges:

```
GRANT ALL PRIVILEGES ON DATABASE ecomdb TO ecomuser;
```

Exit psql:

```
\q
```

---

## 6. Verify User & Database Access

Login using the newly created user:

```
psql -U ecomuser -d ecomdb
```

If this connects successfully, PostgreSQL is configured correctly.

---

## 7. Spring Boot Database Configuration Example

Example `application.yml`:

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecomdb
    username: ecomuser
    password: ecompassword
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    show-sql: true
    hibernate:
      ddl-auto: update
```

---

## Notes

* PostgreSQL is **not installed or managed by Spring Boot**
* Spring Boot only connects to an **already running database**
* H2 is auto-configured because it is **embedded**
* PostgreSQL, Oracle, MySQL must be installed separately
* Docker is optional but recommended for **team consistency**

---
# Docker Networks – Hands-on Explanation

## Prerequisites

* Docker Desktop installed and running
* Terminal access
* Basic Docker commands knowledge

---

## Running PostgreSQL Container

### Command

```bash
docker run -d --name db -e POSTGRES_PASSWORD=postgres postgres:14
```

### Explanation

* `docker run` → Run a container from an image
* `-d` → Detached mode (runs in background)
* `--name db` → Container name is `db`
* `-e POSTGRES_PASSWORD=postgres` → Sets DB password
* `postgres:14` → PostgreSQL image with version 14

If the image is not available locally, Docker pulls it from Docker Hub.

---

## Running PgAdmin Container

PgAdmin is a **web-based UI** for managing PostgreSQL.

### Command

```bash
docker run -d --name pgadmin \
  -e PGADMIN_DEFAULT_EMAIL=user@domain.com \
  -e PGADMIN_DEFAULT_PASSWORD=supersecret \
  dpage/pgadmin4
```

### Explanation

* Runs PgAdmin UI in a container
* Environment variables configure login credentials
* Image: `dpage/pgadmin4`

---

## Verifying Running Containers

```bash
docker ps
```

Shows all running containers.

---

## Testing Container-to-Container Communication (Without Network)

```bash
docker exec -it pgadmin ping db
```

### Result

* ❌ Fails with `bad address`
* Reason: Containers are isolated by default

---

## Why Docker Networks Are Needed

* Containers **cannot communicate** by default
* Docker networks allow:

  * Inter-container communication
  * Containers to resolve each other by **container name**
* Essential for:

  * Microservices
  * App + DB setups
  * Real production environments

---

## Creating a Docker Network

```bash
docker network create my-network
```

### Optional Cleanup

```bash
docker network prune
```

Removes unused networks.

---

## Removing Existing Containers

Containers must be recreated to use a network.

```bash
docker rm -f db pgadmin
```

---

## Running Containers on the Same Network

### PostgreSQL

```bash
docker run -d --name db --network my-network \
  -e POSTGRES_PASSWORD=postgres postgres:14
```

### PgAdmin

```bash
docker run -d --name pgadmin --network my-network \
  -e PGADMIN_DEFAULT_EMAIL=user@domain.com \
  -e PGADMIN_DEFAULT_PASSWORD=supersecret \
  dpage/pgadmin4
```

---

## Testing Connectivity Again

```bash
docker exec -it pgadmin ping db
```

### Result

* ✅ Success
* Containers can communicate using container names

Stop ping with:

```bash
Ctrl + C
```

---

## Key Takeaways

* Docker networks enable **container-to-container communication**
* Containers in the same network:

  * Can talk using **container names as hostnames**
* Required for:

  * Databases + applications
  * Microservices
  * Real-world Docker usage
* `docker exec` allows running commands inside containers

---

## Why This Matters

* This is how **Spring Boot + PostgreSQL + Docker** will work
* Explains why:

  * DB host becomes `db` (container name)
  * Not `localhost`
* Core concept for Docker Compose & Kubernetes later

---

# Why Separate Containers for DB, Application, etc.?

This is a very common and very important design question when learning Docker.

**Short answer:**
You *can* put everything in one container, but you *should not*.
Docker is designed around the idea of **one container = one responsibility**.

---

## What if we put everything in ONE container?

Example:
- Spring Boot application
- PostgreSQL database
- (Maybe Redis, Nginx, etc.)

All running inside a single container.

### Problems with this approach

---

## 1. Violates Docker’s core philosophy

Docker containers are meant to:
- Run **one main process**
- Be **lightweight**
- Be **replaceable**
- Be **loosely coupled**

Putting DB + app together:
- Multiple processes in one container
- Tight coupling
- Harder to manage lifecycle

---

## 2. Scaling becomes impossible

Imagine:
- Application needs more traffic handling
- Database is already fine

With one container:
- You must scale **everything together**
- Database gets duplicated unnecessarily

With separate containers:
- Scale app containers independently
- Keep a single database container

This is **mandatory** in production systems.

---

## 3. Updates become risky

If DB + app are in one container:
- Change application code → rebuild container
- Restart container → database restarts
- App crash → database goes down

With separate containers:
- App can restart safely
- Database remains stable

---

## 4. Data persistence problems

Containers are **ephemeral**:
- Can be stopped
- Can be deleted
- Can be recreated anytime

Databases need:
- Persistent storage
- Careful restarts
- Backups

If DB is inside app container:
- Deleting container can delete data
- Hard to manage volumes properly

Dedicated DB containers are designed to:
- Use volumes
- Preserve data across restarts

---

## 5. Different lifecycles

| Component | Change Frequency |
|---------|------------------|
| Application code | Very frequent |
| Database engine | Rare |
| Database data | Never |

Combining them mixes lifecycles → bad design.

---

## Docker’s recommended approach

**Single Responsibility Principle**

| Container | Responsibility |
|---------|----------------|
| app container | Run Spring Boot |
| db container | Run PostgreSQL |
| pgadmin container | DB admin UI |
| nginx container | Reverse proxy |

Each container does **one job only**.

---

## Real-world analogy

Think of a building:
- Electricity system
- Water system
- Gas system

They are separate because:
- Each has a different lifecycle
- Each can be repaired independently
- One failure should not break everything

Docker containers work the same way.

---

## Spring Boot’s role (important)

Spring Boot:
- **Does NOT install databases**
- **Does NOT create DB users automatically**
- **Does NOT manage DB lifecycle**

Spring Boot only:
- Connects to an already running database
- Uses credentials you provide

That’s why DB is separate.

---

## Why this matters in production

Modern platforms assume separation:
- Docker Compose
- Kubernetes
- AWS / Azure / GCP
- CI/CD pipelines

Databases are often:
- Managed services (RDS, Cloud SQL, Oracle DB)
- Outside Docker entirely

Your application should not depend on *how* DB runs.

---

## When is one container acceptable?

Only for:
- Learning
- Demos
- Experiments
- Throwaway projects

Never for:
- Production systems
- Scalable applications
- Real-world deployments

---

## Key takeaway

**Containers are NOT virtual machines**

They are:
- Small
- Focused
- Replaceable building blocks

**One container = one responsibility**

This gives:
- Independent scaling
- Safer deployments
- Cleaner architecture
- Production readiness

---
# Dockerized PostgreSQL + PgAdmin using Docker Network (Manual Commands)

This section explains how to run **PostgreSQL** and **PgAdmin** as separate Docker containers, connected via a **Docker network**, and why each flag in the commands exists.

---

## Step 1: Create a Docker Network

We create a dedicated Docker network so containers can communicate using **container names as hostnames**.

```bash
docker network create postgres
```

- Network name: `postgres`
- Both PostgreSQL and PgAdmin containers will join this network

---

## Step 2: Run PostgreSQL Container

```bash
docker run -d \
  --name postgres-container \
  -e POSTGRES_USER=ecomuser \
  -e POSTGRES_PASSWORD=ecompassword \
  -e PGDATA=/data/postgres \
  -v postgres:/data/postgres \
  -p 5432:5432 \
  --network postgres \
  --restart unless-stopped \
  postgres:18
```

### Explanation of each option

- `docker run`  
  Runs a container from an image

- `-d`  
  Detached mode (runs in background)

- `--name postgres-container`  
  Assigns a readable name to the container

- `-e POSTGRES_USER=ecomuser`  
  Sets PostgreSQL database username

- `-e POSTGRES_PASSWORD=ecompassword`  
  Sets PostgreSQL password

- `-e PGDATA=/data/postgres`  
  Custom directory where PostgreSQL stores data inside container

- `-v postgres:/data/postgres`  
  Mounts a Docker volume named `postgres`  
  → Ensures **data persistence** even if container is deleted

- `-p 5432:5432`  
  Maps container port `5432` to host port `5432`  
  → Allows access via `localhost:5432`

- `--network postgres`  
  Attaches container to `postgres` Docker network

- `--restart unless-stopped`  
  Automatically restarts container unless manually stopped

- `postgres:18`  
  Official PostgreSQL image, version 18

---

## Step 3: Run PgAdmin Container

```bash
docker run -d \
  --name pgadmin \
  -e PGADMIN_DEFAULT_EMAIL=user@domain.com \
  -e PGADMIN_DEFAULT_PASSWORD=admin \
  -e PGADMIN_CONFIG_SERVER_MODE=False \
  -v pgadmin:/var/lib/pgadmin \
  -p 5050:80 \
  --network postgres \
  --restart unless-stopped \
  dpage/pgadmin4
```

### Explanation of each option

- `--name pgadmin`  
  Container name

- `-e PGADMIN_DEFAULT_EMAIL=user@domain.com`  
  Login email for PgAdmin UI

- `-e PGADMIN_DEFAULT_PASSWORD=admin`  
  Login password for PgAdmin UI

- `-e PGADMIN_CONFIG_SERVER_MODE=False`  
  Disables server mode (simplifies local usage)

- `-v pgadmin:/var/lib/pgadmin`  
  Persists PgAdmin configuration and metadata

- `-p 5050:80`  
  Maps PgAdmin web UI  
  → Access via `http://localhost:5050`

- `--network postgres`  
  Connects PgAdmin to same Docker network as PostgreSQL

- `dpage/pgadmin4`  
  Official PgAdmin image

---

## Resulting Setup

- PostgreSQL container running on port `5432`
- PgAdmin UI accessible on `http://localhost:5050`
- Both containers:
  - Share the same Docker network
  - Can communicate using container names
  - Persist data using Docker volumes

---

## Why this works

- Docker network enables hostname-based communication:
  - PgAdmin can connect to DB using host: `postgres-container`
- Volumes ensure database and admin data is not lost
- Containers are independent, restartable, and isolated

---

## Note

This setup uses **manual Docker commands**.

A better and cleaner approach is:

- **Docker Compose**
- One YAML file
- One command to start everything
---
# Docker Compose – Managing Multi-Container Applications

## Why Docker Compose?

Running containers using individual `docker run` commands works initially, but it quickly becomes **hard to manage** when:

- The number of containers increases
- Environment variables grow
- Networks and volumes need coordination
- New developers join the project

**Docker Compose** solves this by letting you define **all containers, networks, and volumes in one YAML file** and manage them together.

---

## What is Docker Compose?

Docker Compose is a tool for defining and running **multi-container Docker applications**.

Using a single `docker-compose.yml` file, you can define:
- Services (containers)
- Networks
- Volumes
- Environment variables
- Ports
- Restart policies

Then start everything with **one command**.

---

## Key Concepts

### Services
- Each service = one container
- Each service runs exactly **one Docker image**
- Example services:
  - `postgres`
  - `pgadmin`

### Networks
- Containers in the same network can communicate using **container names**
- Defined once and reused by services

### Volumes
- Used to persist data (database files, pgAdmin configs)
- Prevent data loss when containers restart or are removed

---

## Example Docker Compose File Structure

```yaml
services:
  postgres:
    container_name: postgres-container
    image: postgres:18
    environment:
      POSTGRES_USER: ecomuser
      POSTGRES_PASSWORD: ecompassword
      PGDATA: /data/postgres
    volumes:
      - postgres:/data/postgres
    ports:
      - "5432:5432"
    networks:
      - postgres
    restart: unless-stopped

  pgadmin:
    container_name: pgadmin-container
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: user@domain.com
      PGADMIN_DEFAULT_PASSWORD: admin
      PGADMIN_CONFIG_SERVER_MODE: "False"
    volumes:
      - pgadmin:/var/lib/pgadmin
    ports:
      - "5050:80"
    networks:
      - postgres
    restart: unless-stopped

networks:
  postgres:
    driver: bridge

volumes:
  postgres:
  pgadmin:
```

---

## What Each Section Does

### `services`
Defines all containers that make up the application.

### `image`
Docker image used to create the container.

### `container_name`
Readable container name instead of auto-generated one.

### `environment`
Environment variables passed into the container.

### `ports`
Maps container ports to host ports.
- Example: `5050:80` → access pgAdmin via `localhost:5050`

### `volumes`
Persists data across container restarts.

### `networks`
Allows containers to communicate with each other.

### `restart: unless-stopped`
Automatically restarts containers unless manually stopped.

---

## Running Docker Compose

### Start all services
```bash
docker compose up
```

### Start in detached mode (recommended)
```bash
docker compose up -d
```

### Start a specific service only
```bash
docker compose up postgres
docker compose up pgadmin
```

---

## Viewing Running Containers

```bash
docker ps
```

---

## Viewing Logs

### Logs for all services
```bash
docker compose logs
```

### Logs for a specific container
```bash
docker logs <container-id>
```

---

## Stopping Everything

```bash
docker compose down
```

This will:
- Stop all containers
- Remove containers
- Remove network
- **Volumes remain intact** (data is safe)

---

## Why Docker Compose is Better Than Manual Commands

| Manual Docker Commands | Docker Compose |
|----------------------|----------------|
| Hard to manage | Single file |
| Error-prone | Declarative |
| Poor scalability | Scales easily |
| Not beginner-friendly | Team-friendly |
| Repetitive commands | One command |

---

## Key Takeaway

- **Manual Docker commands** help you understand fundamentals
- **Docker Compose** is the real-world, production-ready approach
- As applications grow, **Docker Compose becomes essential**

This approach keeps infrastructure:
- Clean
- Repeatable
- Shareable
- Easy to maintain

---

# Setting Up PostgreSQL Using pgAdmin (Docker Setup)

## Prerequisites

- Docker Desktop is installed and **running**
- PostgreSQL and pgAdmin containers are started (preferably using Docker Compose)
- pgAdmin is exposed on port **5050**

---

## Step 1: Start Containers

If containers are not running, start them in detached mode:

docker compose up -d

Verify containers are running:

docker ps

You should see:
- PostgreSQL container
- pgAdmin container

---

## Step 2: Access pgAdmin UI

Open a browser and navigate to:

http://localhost:5050

You will be redirected to `/browser`, which is pgAdmin’s web interface.

---

## Step 3: Set pgAdmin Master Password

On first login, pgAdmin asks for a **Master Password**.

- Set a password (example: admin)
- This password is used to secure stored DB credentials in pgAdmin
- This is **NOT** the PostgreSQL database password

---

## Step 4: Register a New Server in pgAdmin

pgAdmin does not automatically know about PostgreSQL.  
You must register the database server manually.

### 4.1 Create Server

- Click **Register → Server**
- In **General** tab:
  - Name: Postgres (any name is fine)

### 4.2 Configure Connection

Go to the **Connection** tab and enter:

- Host name / Address: postgres  
  (this is the **container name**, not localhost)
- Port: 5432
- Username: ecomuser  
  (must match POSTGRES_USER)
- Password: ecompassword  
  (must match POSTGRES_PASSWORD)
- Enable **Save Password**

Click **Save**

If credentials are correct, the connection will succeed.

---

## Step 5: Verify Connection

- Expand the server in the left panel
- You should see system databases like:
  - postgres
  - template1
  - template0

This confirms pgAdmin is connected to PostgreSQL successfully.

---

## Step 6: Create Application Database

Your Spring Boot app expects a database (example: ecomdb).

### Create Database

- Right-click **Databases**
- Click **Create → Database**
- Database name: ecomdb
- Owner: ecomuser
- Click **Save**

---

## Step 7: Match Spring Boot Configuration

Ensure your Spring Boot configuration matches:

- Database name: ecomdb
- Username: ecomuser
- Password: ecompassword
- Host:
  - postgres (if app runs in Docker)
  - localhost (if app runs locally)
- Port: 5432

---

## Key Notes / Common Confusions

- pgAdmin is only a UI, not the database
- PostgreSQL runs inside its own container
- Containers communicate using **container names**, not localhost
- pgAdmin connects to PostgreSQL via Docker network
- Database must exist before Spring Boot connects (unless auto-create is enabled)

---

## Quick Troubleshooting

- Connection fails?
  - Check username/password
  - Ensure containers are on the same Docker network
  - Verify container name is used as hostname
- pgAdmin not opening?
  - Check port mapping (5050:80)
  - Ensure pgAdmin container is running

---

## Summary

- PostgreSQL = database
- pgAdmin = web UI
- Docker network enables container-to-container communication
- Database setup is a one-time manual step
- After this, Spring Boot can connect seamlessly
---

